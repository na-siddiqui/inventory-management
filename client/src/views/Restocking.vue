<template>
  <div class="restocking">
    <!-- Page header -->
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your budget and review AI-recommended items to restock based on demand forecasts.</p>
    </div>

    <!-- Loading / error states -->
    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget card -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
          <span class="budget-display">${{ budget.toLocaleString() }}</span>
        </div>
        <div class="budget-slider-wrap">
          <span class="slider-label">$1,000</span>
          <input type="range" class="budget-slider" min="1000" max="500000" step="1000" v-model.number="budget" />
          <span class="slider-label">$500,000</span>
        </div>
        <!-- Budget utilization bar -->
        <div class="utilization-wrap">
          <div class="utilization-labels">
            <span>Budget used: ${{ totalCost.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</span>
            <span :class="overBudget ? 'over-budget' : 'under-budget'">
              {{ overBudget
                ? 'Over budget by $' + Math.abs(budgetRemaining).toLocaleString(undefined, { maximumFractionDigits: 0 })
                : 'Remaining: $' + budgetRemaining.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}
            </span>
          </div>
          <div class="utilization-bar-bg">
            <div
              class="utilization-bar-fill"
              :class="overBudget ? 'over' : utilizationPct >= 90 ? 'warning' : 'ok'"
              :style="{ width: Math.min(utilizationPct, 100) + '%' }"
            ></div>
          </div>
        </div>
      </div>

      <!-- Recommendations table card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span class="card-subtitle">Sorted by demand trend priority. Edit quantities as needed.</span>
        </div>
        <div class="table-container">
          <table class="restock-table">
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Unit Cost</th>
                <th>Qty to Restock</th>
                <th>Line Total</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.item_sku"
                :class="{ 'row-over': rowOverBudget(item) }"
              >
                <td><code class="sku-code">{{ item.item_sku }}</code></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', trendClass(item.trend)]">{{ item.trend }}</span>
                </td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td>
                  <input
                    type="number"
                    class="qty-input"
                    min="0"
                    v-model.number="editedQuantities[item.item_sku]"
                  />
                </td>
                <td :class="rowOverBudget(item) ? 'over-budget' : ''">
                  ${{ lineTotal(item).toLocaleString(undefined, { maximumFractionDigits: 0 }) }}
                </td>
                <td>
                  <span v-if="(editedQuantities[item.item_sku] ?? 0) === 0" class="status-none">—</span>
                  <span v-else-if="rowOverBudget(item)" class="badge danger">Over budget</span>
                  <span v-else class="badge success">Included</span>
                </td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="total-row">
                <td colspan="5"><strong>Total Order Cost</strong></td>
                <td :class="overBudget ? 'over-budget' : 'total-ok'">
                  <strong>${{ totalCost.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</strong>
                </td>
                <td></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Success banner -->
      <div v-if="successMessage" class="success-banner">
        {{ successMessage }}
      </div>

      <!-- Actions -->
      <div class="actions-bar">
        <button class="btn btn-secondary" @click="resetQuantities">Reset to Recommended</button>
        <button class="btn btn-primary" :disabled="!hasItems || submitting" @click="placeOrder">
          {{ submitting ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const forecasts = ref([])
    const loading = ref(true)
    const error = ref(null)
    const budget = ref(50000)
    const editedQuantities = ref({})
    const submitting = ref(false)
    const successMessage = ref(null)

    // Trend sort priority: increasing items are highest priority
    const trendPriority = { increasing: 0, stable: 1, decreasing: 2 }

    // Greedy algorithm: sort by trend priority, fill budget greedily
    const recommendations = computed(() => {
      const sorted = [...forecasts.value].sort(
        (a, b) => (trendPriority[a.trend] ?? 1) - (trendPriority[b.trend] ?? 1)
      )
      let remaining = budget.value
      return sorted.map(f => {
        const fullCost = f.forecasted_demand * f.unit_cost
        let recommendedQty
        if (remaining >= fullCost) {
          recommendedQty = f.forecasted_demand
          remaining -= fullCost
        } else if (remaining >= f.unit_cost) {
          recommendedQty = Math.floor(remaining / f.unit_cost)
          remaining -= recommendedQty * f.unit_cost
        } else {
          recommendedQty = 0
        }
        return { ...f, recommendedQty }
      })
    })

    // When budget slider changes, reset edited quantities to match new recommendations
    watch(budget, () => {
      const qty = {}
      recommendations.value.forEach(r => {
        qty[r.item_sku] = r.recommendedQty
      })
      editedQuantities.value = qty
    })

    // Initialize quantities on first load (when editedQuantities is still empty)
    watch(
      recommendations,
      recs => {
        if (Object.keys(editedQuantities.value).length === 0) {
          const qty = {}
          recs.forEach(r => {
            qty[r.item_sku] = r.recommendedQty
          })
          editedQuantities.value = qty
        }
      },
      { immediate: true }
    )

    const lineTotal = (item) => (editedQuantities.value[item.item_sku] ?? 0) * item.unit_cost

    const totalCost = computed(() =>
      recommendations.value.reduce((sum, r) => sum + lineTotal(r), 0)
    )

    const budgetRemaining = computed(() => budget.value - totalCost.value)

    const overBudget = computed(() => totalCost.value > budget.value)

    const utilizationPct = computed(() => (totalCost.value / budget.value) * 100)

    // Highlight a row when total is over budget and this row has a non-zero quantity
    const rowOverBudget = (item) => {
      return overBudget.value && (editedQuantities.value[item.item_sku] ?? 0) > 0
    }

    const hasItems = computed(() =>
      recommendations.value.some(r => (editedQuantities.value[r.item_sku] ?? 0) > 0)
    )

    const trendClass = (trend) => {
      return { increasing: 'success', stable: 'info', decreasing: 'danger' }[trend] ?? 'info'
    }

    const resetQuantities = () => {
      const qty = {}
      recommendations.value.forEach(r => {
        qty[r.item_sku] = r.recommendedQty
      })
      editedQuantities.value = qty
    }

    const placeOrder = async () => {
      submitting.value = true
      successMessage.value = null
      try {
        const items = recommendations.value
          .filter(r => (editedQuantities.value[r.item_sku] ?? 0) > 0)
          .map(r => ({
            sku: r.item_sku,
            name: r.item_name,
            quantity: editedQuantities.value[r.item_sku],
            unit_price: r.unit_cost
          }))
        const result = await api.submitRestockingOrder({ items, budget: budget.value })
        successMessage.value = `Order ${result.order_number} submitted successfully. Check the Orders tab to track delivery.`
        // Reset quantities after successful order
        resetQuantities()
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(async () => {
      try {
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load forecasts: ' + err.message
      } finally {
        loading.value = false
      }
    })

    return {
      loading,
      error,
      budget,
      editedQuantities,
      submitting,
      successMessage,
      recommendations,
      totalCost,
      budgetRemaining,
      overBudget,
      utilizationPct,
      hasItems,
      lineTotal,
      trendClass,
      rowOverBudget,
      resetQuantities,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  width: 100%;
}

/* Budget display value in card header */
.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

/* Slider row */
.budget-slider-wrap {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-top: 0.25rem;
}

.slider-label {
  font-size: 0.8125rem;
  color: #64748b;
  white-space: nowrap;
  flex-shrink: 0;
}

.budget-slider {
  flex: 1;
  height: 6px;
  cursor: pointer;
  accent-color: #2563eb;
  border-radius: 4px;
}

/* Utilization bar */
.utilization-wrap {
  margin-top: 1rem;
}

.utilization-labels {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.8125rem;
  color: #64748b;
  margin-bottom: 6px;
}

.over-budget {
  color: #dc2626;
  font-weight: 600;
}

.under-budget {
  color: #059669;
  font-weight: 600;
}

.total-ok {
  color: #059669;
}

.utilization-bar-bg {
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
}

.utilization-bar-fill {
  height: 100%;
  border-radius: 4px;
  transition: width 0.3s ease, background-color 0.3s ease;
}

.utilization-bar-fill.ok {
  background: #10b981;
}

.utilization-bar-fill.warning {
  background: #f59e0b;
}

.utilization-bar-fill.over {
  background: #ef4444;
}

/* Table */
.restock-table {
  width: 100%;
  table-layout: fixed;
}

.restock-table th:nth-child(1) { width: 10%; }
.restock-table th:nth-child(2) { width: 25%; }
.restock-table th:nth-child(3) { width: 10%; }
.restock-table th:nth-child(4) { width: 10%; }
.restock-table th:nth-child(5) { width: 13%; }
.restock-table th:nth-child(6) { width: 13%; }
.restock-table th:nth-child(7) { width: 13%; }

/* Quantity input */
.qty-input {
  width: 80px;
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  color: #0f172a;
  border-radius: 6px;
  padding: 4px 8px;
  font-size: 0.875rem;
  font-family: inherit;
  transition: border-color 0.15s ease;
}

.qty-input:focus {
  outline: none;
  border-color: #2563eb;
  background: #ffffff;
}

/* SKU monospace pill */
.sku-code {
  font-family: 'Menlo', 'Monaco', 'Consolas', monospace;
  font-size: 0.75rem;
  background: #f1f5f9;
  padding: 2px 6px;
  border-radius: 4px;
  color: #475569;
  border: 1px solid #e2e8f0;
}

/* Over-budget row highlight */
.row-over {
  background: rgba(220, 38, 38, 0.04) !important;
}

/* Dash for zero-qty status */
.status-none {
  color: #94a3b8;
  font-size: 1rem;
  line-height: 1;
}

/* Table footer total row */
.total-row td {
  padding-top: 12px;
  border-top: 2px solid #e2e8f0;
  font-size: 0.9rem;
  color: #334155;
}

/* Success banner */
.success-banner {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  color: #166534;
  padding: 12px 20px;
  border-radius: 8px;
  margin-top: 16px;
  font-size: 0.875rem;
  font-weight: 500;
}

/* Actions row */
.actions-bar {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}

/* Card subtitle in header */
.card-subtitle {
  font-size: 0.8rem;
  color: #64748b;
}

/* Globally-defined btn classes are used as-is from App.vue */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.625rem 1.25rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.875rem;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: inherit;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: #2563eb;
  color: white;
}

.btn-primary:not(:disabled):hover {
  background: #1d4ed8;
}

.btn-secondary {
  background: #f1f5f9;
  color: #475569;
  border: 1px solid #e2e8f0;
}

.btn-secondary:hover {
  background: #e2e8f0;
  color: #334155;
}
</style>
