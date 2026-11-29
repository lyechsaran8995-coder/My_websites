<script setup>
import { computed } from 'vue'

const props = defineProps({
  products: {
    type: Array,
    default: () => [],
  },
  customers: {
    type: Array,
    default: () => [],
  },
  cartCount: {
    type: Number,
    default: 0,
  },
  currentUser: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['navigate'])

const lowStockCount = computed(
  () => props.products.filter((item) => item.stock <= 5).length,
)

const vipCount = computed(
  () => props.customers.filter((c) => c.tier === 'VIP').length,
)

const inventoryValue = computed(() =>
  props.products.reduce((sum, item) => sum + item.price * item.stock, 0),
)

const categoryBreakdown = computed(() => {
  const counts = new Map()
  for (const item of props.products) {
    counts.set(item.category, (counts.get(item.category) || 0) + 1)
  }
  const total = props.products.length || 1
  return Array.from(counts.entries()).map(([category, count]) => ({
    category,
    count,
    percent: Math.round((count / total) * 100),
  }))
})

const teamModules = [
  { branch: 'main', owner: 'Team Lead', module: 'Project Integration & Layout', view: 'home' },
  { branch: 'member-1', owner: 'Member 1', module: 'Login', view: 'login' },
  { branch: 'member-2', owner: 'Member 2', module: 'Register', view: 'register' },
  { branch: 'member-3', owner: 'Member 3', module: 'Product', view: 'product' },
  { branch: 'member-4', owner: 'Member 4', module: 'Customer', view: 'customer' },
  { branch: 'member-5', owner: 'Member 5', module: 'Dashboard', view: 'dashboard' },
]
</script>

<template>
  <section class="view-shell">
    <div class="view-header">
      <div>
        <p class="eyebrow">Member 5 • Overview Dashboard</p>
        <h1>Store Dashboard</h1>
        <p class="muted">
          {{
            currentUser
              ? `Welcome back, ${currentUser.name} (${currentUser.role}).`
              : 'Live summary across products, customers, and active orders.'
          }}
        </p>
      </div>
      <div class="quick-actions">
        <button type="button" class="btn-secondary" @click="emit('navigate', 'product')">
          Manage Products
        </button>
        <button type="button" class="btn-primary" @click="emit('navigate', 'customer')">
          View Customers
        </button>
      </div>
    </div>

    <div class="kpi-grid">
      <div class="panel kpi-card">
        <span class="muted kpi-label">Total Products</span>
        <strong class="kpi-value">{{ products.length }}</strong>
        <span class="muted kpi-note">{{ lowStockCount }} low stock item(s)</span>
      </div>

      <div class="panel kpi-card">
        <span class="muted kpi-label">Customers</span>
        <strong class="kpi-value">{{ customers.length }}</strong>
        <span class="muted kpi-note">{{ vipCount }} VIP member(s)</span>
      </div>

      <div class="panel kpi-card">
        <span class="muted kpi-label">Active Cart Orders</span>
        <strong class="kpi-value">{{ cartCount }}</strong>
        <span class="muted kpi-note">Items queued today</span>
      </div>

      <div class="panel kpi-card">
        <span class="muted kpi-label">Stock Value</span>
        <strong class="kpi-value">${{ inventoryValue.toFixed(2) }}</strong>
        <span class="muted kpi-note">Estimated on-hand value</span>
      </div>
    </div>

    <div class="dash-grid">
      <div class="panel">
        <h2 class="sub-heading">Catalog by Category</h2>
        <div class="bars">
          <div v-for="row in categoryBreakdown" :key="row.category" class="bar-row">
            <div class="bar-labels">
              <strong>{{ row.category }}</strong>
              <span class="muted">{{ row.count }} items ({{ row.percent }}%)</span>
            </div>
            <div class="bar-track">
              <div class="bar-fill" :style="{ width: row.percent + '%' }" />
            </div>
          </div>
        </div>
      </div>

      <div class="panel">
        <h2 class="sub-heading">Team Branch Ownership</h2>
        <div class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th>Branch</th>
                <th>Owner</th>
                <th>Module</th>
                <th>Open</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="entry in teamModules" :key="entry.branch">
                <td><code>{{ entry.branch }}</code></td>
                <td>{{ entry.owner }}</td>
                <td>{{ entry.module }}</td>
                <td>
                  <button
                    type="button"
                    class="btn-secondary open-btn"
                    @click="emit('navigate', entry.view)"
                  >
                    Open
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.quick-actions {
  display: flex;
  gap: 0.65rem;
  flex-wrap: wrap;
}

.kpi-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.kpi-card {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.kpi-label {
  font-size: 0.85rem;
  font-weight: 600;
}

.kpi-value {
  font-size: 1.9rem;
  line-height: 1.15;
  color: var(--ink);
}

.kpi-note {
  font-size: 0.8rem;
}

.dash-grid {
  display: grid;
  grid-template-columns: minmax(240px, 1fr) 1.5fr;
  gap: 1.25rem;
  align-items: start;
}

@media (max-width: 820px) {
  .dash-grid {
    grid-template-columns: 1fr;
  }
}

.sub-heading {
  font-size: 1.1rem;
  margin-bottom: 1rem;
}

.bars {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.bar-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  margin-bottom: 0.35rem;
}

.bar-track {
  height: 10px;
  background: var(--surface-alt);
  border-radius: 99px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  background: var(--accent);
  border-radius: 99px;
}

.open-btn {
  padding: 0.3rem 0.7rem;
  font-size: 0.82rem;
}
</style>
