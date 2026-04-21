<template>
  <div class="restocking-page">

    <!-- Budget Card -->
    <div class="card budget-card">
      <div class="budget-header">
        <div>
          <div class="card-title">Available Budget</div>
          <div class="budget-sub">Drag the slider to set how much you want to spend on restocking</div>
        </div>
        <div class="budget-amount">{{ formatCurrency(budget) }}</div>
      </div>
      <div class="slider-wrap">
        <input
          type="range"
          v-model.number="budget"
          min="0"
          max="100000"
          step="1000"
          class="budget-slider"
        />
        <div class="slider-labels">
          <span>$0</span>
          <span>$25k</span>
          <span>$50k</span>
          <span>$75k</span>
          <span>$100k</span>
        </div>
      </div>
      <div class="budget-stats">
        <div class="bstat">
          <span class="bstat-label">Selected spend</span>
          <span class="bstat-value" :class="{ 'over-budget': isOverBudget }">{{ formatCurrency(totalCost) }}</span>
        </div>
        <div class="bstat">
          <span class="bstat-label">Remaining</span>
          <span class="bstat-value" :class="{ 'over-budget': isOverBudget }">{{ formatCurrency(Math.max(budget - totalCost, 0)) }}</span>
        </div>
        <div class="bstat">
          <span class="bstat-label">Items selected</span>
          <span class="bstat-value">{{ selectedCount }}</span>
        </div>
      </div>
    </div>

    <!-- Recommendations Card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Recommended Items</h3>
        <span class="rec-meta">Sorted by unit cost &mdash; best value first</span>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="recommendations.length === 0" class="loading">No demand forecast data available.</div>

      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th class="col-check"></th>
              <th>Item</th>
              <th>SKU</th>
              <th class="col-num">Unit Cost</th>
              <th class="col-num">On Hand</th>
              <th class="col-num">Restock Qty</th>
              <th class="col-num">Total Cost</th>
              <th>Trend</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="item in recommendations"
              :key="item.item_sku"
              :class="{ 'row-selected': checkedItems.has(item.item_sku) }"
              @click="toggleItem(item.item_sku)"
            >
              <td class="col-check" @click.stop>
                <input
                  type="checkbox"
                  :checked="checkedItems.has(item.item_sku)"
                  @change="toggleItem(item.item_sku)"
                />
              </td>
              <td class="item-name">{{ item.item_name }}</td>
              <td><code class="sku">{{ item.item_sku }}</code></td>
              <td class="col-num">{{ formatCurrency(item.unitCost) }}</td>
              <td class="col-num">{{ item.onHand.toLocaleString() }}</td>
              <td class="col-num">{{ item.recommendedQty.toLocaleString() }}</td>
              <td class="col-num cost-cell">{{ formatCurrency(item.totalCost) }}</td>
              <td><span :class="['badge', item.trend]">{{ item.trend }}</span></td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Footer -->
      <div class="order-footer">
        <div v-if="isOverBudget" class="over-budget-warning">
          Selection exceeds budget by {{ formatCurrency(totalCost - budget) }}
        </div>
        <div class="footer-spacer"></div>
        <button
          class="place-order-btn"
          :disabled="selectedCount === 0"
          @click="showModal = true"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/>
            <path d="M1 1h4l2.68 13.39a2 2 0 002 1.61h9.72a2 2 0 001.97-1.67l1.63-9.33H6"/>
          </svg>
          Place Order ({{ selectedCount }} items)
        </button>
      </div>
    </div>

    <!-- Place Order Modal -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal">
        <div class="modal-header">
          <h3>Confirm Restocking Order</h3>
          <button class="modal-close" @click="showModal = false">&times;</button>
        </div>

        <div class="modal-summary">
          <div class="modal-stat">
            <span class="modal-stat-label">Items</span>
            <span class="modal-stat-val">{{ selectedCount }}</span>
          </div>
          <div class="modal-stat">
            <span class="modal-stat-label">Total Cost</span>
            <span class="modal-stat-val">{{ formatCurrency(totalCost) }}</span>
          </div>
        </div>

        <div class="modal-items-list">
          <div v-for="item in selectedItemsList" :key="item.item_sku" class="modal-item">
            <div class="modal-item-name">{{ item.item_name }}</div>
            <div class="modal-item-detail">
              {{ item.recommendedQty.toLocaleString() }} units &times; {{ formatCurrency(item.unitCost) }}
              = <strong>{{ formatCurrency(item.totalCost) }}</strong>
            </div>
          </div>
        </div>

        <div class="modal-field">
          <label for="delivery-date">Expected Delivery Date</label>
          <input
            id="delivery-date"
            type="date"
            v-model="deliveryDate"
            :min="minDeliveryDate"
            class="date-input"
          />
        </div>

        <div class="modal-actions">
          <button class="btn-cancel" @click="showModal = false">Cancel</button>
          <button
            class="btn-confirm"
            :disabled="!deliveryDate || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Success Banner -->
    <div v-if="successMessage" class="success-banner">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20,6 9,17 4,12"/>
      </svg>
      {{ successMessage }}
    </div>

  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading     = ref(true)
    const demandData  = ref([])
    const inventory   = ref([])
    const budget      = ref(50000)
    const checkedItems = ref(new Set())
    const showModal   = ref(false)
    const deliveryDate = ref('')
    const submitting  = ref(false)
    const successMessage = ref('')

    const minDeliveryDate = computed(() => {
      const d = new Date()
      d.setDate(d.getDate() + 1)
      return d.toISOString().split('T')[0]
    })

    const formatCurrency = (val) =>
      val.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

    // Enrich demand forecasts with inventory data and sort by unit cost
    const recommendations = computed(() => {
      return demandData.value.map(forecast => {
        const inv = inventory.value.find(i => i.sku === forecast.item_sku)
        const unitCost = inv?.unit_cost ?? 25.0
        const onHand   = inv?.quantity_on_hand ?? 0
        const recommendedQty = Math.max(forecast.forecasted_demand - onHand, 10)
        return {
          ...forecast,
          unitCost,
          onHand,
          recommendedQty,
          totalCost: recommendedQty * unitCost,
        }
      }).sort((a, b) => a.unitCost - b.unitCost)
    })

    // Auto-select items greedily within budget when budget or data changes
    watch([budget, recommendations], () => {
      const next = new Set()
      let remaining = budget.value
      for (const item of recommendations.value) {
        if (item.totalCost <= remaining) {
          next.add(item.item_sku)
          remaining -= item.totalCost
        }
      }
      checkedItems.value = next
    }, { immediate: true })

    const toggleItem = (sku) => {
      const s = new Set(checkedItems.value)
      s.has(sku) ? s.delete(sku) : s.add(sku)
      checkedItems.value = s
    }

    const selectedItemsList = computed(() =>
      recommendations.value.filter(i => checkedItems.value.has(i.item_sku))
    )

    const selectedCount = computed(() => selectedItemsList.value.length)

    const totalCost = computed(() =>
      selectedItemsList.value.reduce((sum, i) => sum + i.totalCost, 0)
    )

    const isOverBudget = computed(() => totalCost.value > budget.value)

    const placeOrder = async () => {
      if (!deliveryDate.value || submitting.value) return
      submitting.value = true
      try {
        await api.createRestockingOrder({
          items: selectedItemsList.value.map(i => ({
            sku:        i.item_sku,
            name:       i.item_name,
            quantity:   i.recommendedQty,
            unit_price: i.unitCost,
          })),
          expected_delivery_date: deliveryDate.value,
          total_value: totalCost.value,
        })
        showModal.value = false
        deliveryDate.value = ''
        successMessage.value = `Restocking order placed for ${selectedCount.value} items (${formatCurrency(totalCost.value)}). It will appear in the Orders tab.`
        setTimeout(() => { successMessage.value = '' }, 6000)
      } catch (err) {
        console.error('Failed to place restocking order:', err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(async () => {
      try {
        const [demand, inv] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory(),
        ])
        demandData.value = demand
        inventory.value  = inv
      } catch (err) {
        console.error('Failed to load restocking data:', err)
      } finally {
        loading.value = false
      }
    })

    return {
      loading, budget, recommendations, checkedItems,
      toggleItem, selectedItemsList, selectedCount,
      totalCost, isOverBudget, formatCurrency,
      showModal, deliveryDate, minDeliveryDate,
      submitting, placeOrder, successMessage,
    }
  }
}
</script>

<style scoped>
.restocking-page { display: flex; flex-direction: column; gap: 1.25rem; }

/* ── Budget card ── */
.budget-card { padding: 1.5rem; }

.budget-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.25rem;
}

.budget-sub { font-size: 0.82rem; color: #64748b; margin-top: 0.2rem; }

.budget-amount {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.03em;
}

.slider-wrap { margin-bottom: 0.75rem; }

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 999px;
  outline: none;
  cursor: pointer;
  accent-color: #3b82f6;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  border: 3px solid #fff;
  box-shadow: 0 0 0 2px #3b82f6, 0 2px 8px rgba(59,130,246,0.3);
  cursor: pointer;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.4rem;
  font-size: 0.72rem;
  color: #94a3b8;
}

.budget-stats {
  display: flex;
  gap: 2rem;
  padding-top: 1rem;
  border-top: 1px solid #f1f5f9;
}

.bstat { display: flex; flex-direction: column; gap: 0.2rem; }
.bstat-label { font-size: 0.72rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; color: #94a3b8; }
.bstat-value { font-size: 1.1rem; font-weight: 700; color: #0f172a; }
.bstat-value.over-budget { color: #dc2626; }

/* ── Table ── */
.rec-meta { font-size: 0.8rem; color: #94a3b8; }

.col-check { width: 40px; }
.col-num   { text-align: right; }

.item-name { font-weight: 500; color: #0f172a; }

.sku {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  border-radius: 4px;
  padding: 0.1em 0.4em;
  font-size: 0.78rem;
  color: #475569;
}

.cost-cell { font-weight: 600; color: #0f172a; }

tbody tr { cursor: pointer; }
.row-selected { background: #eff6ff !important; }
.row-selected td { color: #1e40af; }
.row-selected .item-name { color: #1d4ed8; }
.row-selected .cost-cell { color: #1d4ed8; }

/* ── Footer ── */
.order-footer {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 0 0;
  border-top: 1px solid #e2e8f0;
  margin-top: 0.5rem;
}

.over-budget-warning {
  font-size: 0.82rem;
  color: #dc2626;
  font-weight: 500;
  background: #fef2f2;
  border: 1px solid #fecaca;
  padding: 0.35rem 0.75rem;
  border-radius: 6px;
}

.footer-spacer { flex: 1; }

.place-order-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.25rem;
  background: #0f172a;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 150ms;
}

.place-order-btn svg { width: 16px; height: 16px; }
.place-order-btn:hover:not(:disabled) { background: #1e293b; }
.place-order-btn:disabled { opacity: 0.4; cursor: not-allowed; }

/* ── Modal ── */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: #fff;
  border-radius: 12px;
  width: 480px;
  max-width: 95vw;
  max-height: 85vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 20px 60px rgba(0,0,0,0.2);
  overflow: hidden;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.modal-header h3 { font-size: 1rem; font-weight: 700; color: #0f172a; }

.modal-close {
  background: none;
  border: none;
  font-size: 1.4rem;
  color: #94a3b8;
  cursor: pointer;
  line-height: 1;
  padding: 0;
}
.modal-close:hover { color: #0f172a; }

.modal-summary {
  display: flex;
  gap: 2rem;
  padding: 1rem 1.5rem;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
}

.modal-stat { display: flex; flex-direction: column; gap: 0.15rem; }
.modal-stat-label { font-size: 0.72rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; color: #94a3b8; }
.modal-stat-val { font-size: 1.1rem; font-weight: 700; color: #0f172a; }

.modal-items-list {
  flex: 1;
  overflow-y: auto;
  padding: 0.75rem 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.modal-item {
  padding: 0.6rem 0.875rem;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
}

.modal-item-name { font-size: 0.85rem; font-weight: 600; color: #0f172a; margin-bottom: 0.2rem; }
.modal-item-detail { font-size: 0.78rem; color: #64748b; }

.modal-field {
  padding: 1rem 1.5rem;
  border-top: 1px solid #e2e8f0;
}

.modal-field label {
  display: block;
  font-size: 0.78rem;
  font-weight: 600;
  color: #475569;
  margin-bottom: 0.4rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.date-input {
  width: 100%;
  padding: 0.55rem 0.875rem;
  border: 1px solid #cbd5e1;
  border-radius: 7px;
  font-size: 0.875rem;
  color: #0f172a;
  background: #fff;
  outline: none;
  transition: border-color 150ms;
}
.date-input:focus { border-color: #3b82f6; box-shadow: 0 0 0 3px rgba(59,130,246,0.1); }

.modal-actions {
  display: flex;
  gap: 0.75rem;
  padding: 1rem 1.5rem;
  border-top: 1px solid #e2e8f0;
  justify-content: flex-end;
}

.btn-cancel {
  padding: 0.6rem 1.1rem;
  background: #fff;
  border: 1px solid #e2e8f0;
  border-radius: 7px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #475569;
  cursor: pointer;
  transition: background 150ms;
}
.btn-cancel:hover { background: #f8fafc; }

.btn-confirm {
  padding: 0.6rem 1.25rem;
  background: #0f172a;
  border: none;
  border-radius: 7px;
  font-size: 0.875rem;
  font-weight: 600;
  color: #fff;
  cursor: pointer;
  transition: background 150ms;
}
.btn-confirm:hover:not(:disabled) { background: #1e293b; }
.btn-confirm:disabled { opacity: 0.4; cursor: not-allowed; }

/* ── Success banner ── */
.success-banner {
  position: fixed;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  gap: 0.6rem;
  background: #0f172a;
  color: #f1f5f9;
  padding: 0.875rem 1.5rem;
  border-radius: 10px;
  font-size: 0.875rem;
  font-weight: 500;
  box-shadow: 0 8px 32px rgba(0,0,0,0.25);
  z-index: 2000;
  max-width: 600px;
  text-align: center;
}

.success-banner svg { width: 18px; height: 18px; flex-shrink: 0; color: #4ade80; }
</style>
