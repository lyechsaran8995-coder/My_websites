<script setup>
import { computed, reactive, ref } from 'vue'

const props = defineProps({
  customers: {
    type: Array,
    default: () => [],
  },
})

const emit = defineEmits(['add-customer', 'delete-customer'])

const search = ref('')
const tierFilter = ref('All')
const formError = ref('')

const form = reactive({
  name: '',
  phone: '',
  email: '',
  tier: 'Regular',
})

const filteredCustomers = computed(() => {
  const query = search.value.trim().toLowerCase()
  return props.customers.filter((c) => {
    const matchesTier = tierFilter.value === 'All' || c.tier === tierFilter.value
    const matchesQuery =
      !query ||
      c.name.toLowerCase().includes(query) ||
      c.phone.toLowerCase().includes(query) ||
      c.email.toLowerCase().includes(query)
    return matchesTier && matchesQuery
  })
})

function handleAddCustomer() {
  formError.value = ''
  if (!form.name.trim() || !form.phone.trim()) {
    formError.value = 'Customer name and phone number are required.'
    return
  }

  emit('add-customer', {
    name: form.name.trim(),
    phone: form.phone.trim(),
    email: form.email.trim().toLowerCase() || '—',
    tier: form.tier,
  })

  form.name = ''
  form.phone = ''
  form.email = ''
  form.tier = 'Regular'
}
</script>

<template>
  <section class="view-shell">
    <div class="view-header">
      <div>
        <p class="eyebrow">Member 4 • Customer Directory</p>
        <h1>Customer Management</h1>
        <p class="muted">Track regular guests, VIP loyalty tiers, and contact details.</p>
      </div>
      <span class="badge">{{ customers.length }} Total Customers</span>
    </div>

    <div class="customer-layout">
      <div class="panel">
        <h2 class="sub-heading">Add Customer</h2>
        <form class="form-stack" @submit.prevent="handleAddCustomer">
          <div v-if="formError" class="alert alert-error">{{ formError }}</div>

          <div class="field">
            <label for="cust-name">Full Name</label>
            <input id="cust-name" v-model="form.name" type="text" placeholder="Dara Pich" />
          </div>

          <div class="field">
            <label for="cust-phone">Phone Number</label>
            <input id="cust-phone" v-model="form.phone" type="tel" placeholder="012 345 678" />
          </div>

          <div class="field">
            <label for="cust-email">Email (Optional)</label>
            <input
              id="cust-email"
              v-model="form.email"
              type="email"
              placeholder="dara@example.com"
            />
          </div>

          <div class="field">
            <label for="cust-tier">Membership Tier</label>
            <select id="cust-tier" v-model="form.tier">
              <option value="New">New</option>
              <option value="Regular">Regular</option>
              <option value="VIP">VIP</option>
            </select>
          </div>

          <button type="submit" class="btn-primary">Add Customer</button>
        </form>
      </div>

      <div class="panel">
        <div class="list-toolbar">
          <input
            v-model="search"
            type="search"
            class="search-input"
            placeholder="Search name, phone, or email..."
            aria-label="Search customers"
          />
          <select v-model="tierFilter" class="tier-select" aria-label="Filter by tier">
            <option value="All">All Tiers</option>
            <option value="VIP">VIP</option>
            <option value="Regular">Regular</option>
            <option value="New">New</option>
          </select>
        </div>

        <div class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th>Name</th>
                <th>Phone</th>
                <th>Tier</th>
                <th>Visits</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="filteredCustomers.length === 0">
                <td colspan="5" class="muted empty-cell">No customers found.</td>
              </tr>
              <tr v-for="cust in filteredCustomers" :key="cust.id">
                <td>
                  <strong>{{ cust.name }}</strong>
                  <div class="muted email-line">{{ cust.email }}</div>
                </td>
                <td>{{ cust.phone }}</td>
                <td>
                  <span :class="['badge', { vip: cust.tier === 'VIP' }]">{{ cust.tier }}</span>
                </td>
                <td>{{ cust.visits }}</td>
                <td>
                  <button
                    type="button"
                    class="btn-danger"
                    @click="emit('delete-customer', cust.id)"
                  >
                    Delete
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
.customer-layout {
  display: grid;
  grid-template-columns: minmax(260px, 320px) 1fr;
  gap: 1.25rem;
  align-items: start;
}

@media (max-width: 780px) {
  .customer-layout {
    grid-template-columns: 1fr;
  }
}

.sub-heading {
  font-size: 1.1rem;
  margin-bottom: 1rem;
}

.list-toolbar {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  margin-bottom: 1rem;
}

.search-input {
  flex: 1 1 180px;
  padding: 0.55rem 0.75rem;
  border: 1px solid var(--input-border);
  border-radius: 8px;
}

.tier-select {
  padding: 0.55rem 0.75rem;
  border: 1px solid var(--input-border);
  border-radius: 8px;
  background: #fff;
}

.email-line {
  font-size: 0.8rem;
}

.vip {
  background: #f6dfc7;
  color: #7c3f14;
}

.empty-cell {
  text-align: center;
  padding: 1.5rem;
}
</style>
