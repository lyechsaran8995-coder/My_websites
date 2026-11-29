<script setup>
import { computed, reactive, ref } from 'vue'

const props = defineProps({
  products: {
    type: Array,
    default: () => [],
  },
})

const emit = defineEmits(['add-product', 'delete-product', 'add-to-cart'])

const search = ref('')
const selectedCategory = ref('All')
const showAddForm = ref(false)
const formError = ref('')

const newProduct = reactive({
  name: '',
  category: 'Coffee',
  price: '',
  stock: 20,
  desc: '',
})

const categories = ['All', 'Coffee', 'Pastry', 'Beans']

const filteredProducts = computed(() => {
  const query = search.value.trim().toLowerCase()
  return props.products.filter((item) => {
    const matchesCategory =
      selectedCategory.value === 'All' || item.category === selectedCategory.value
    const matchesQuery =
      !query ||
      item.name.toLowerCase().includes(query) ||
      item.desc.toLowerCase().includes(query)
    return matchesCategory && matchesQuery
  })
})

function submitProduct() {
  formError.value = ''
  const priceNum = Number(newProduct.price)
  const stockNum = Number(newProduct.stock)

  if (!newProduct.name.trim() || !Number.isFinite(priceNum) || priceNum <= 0) {
    formError.value = 'Please enter a valid product name and positive price.'
    return
  }

  emit('add-product', {
    name: newProduct.name.trim(),
    category: newProduct.category,
    price: priceNum,
    stock: Number.isFinite(stockNum) && stockNum >= 0 ? stockNum : 0,
    desc: newProduct.desc.trim() || 'Freshly prepared daily at Roast & Haven.',
  })

  newProduct.name = ''
  newProduct.price = ''
  newProduct.stock = 20
  newProduct.desc = ''
  showAddForm.value = false
}
</script>

<template>
  <section class="view-shell">
    <div class="view-header">
      <div>
        <p class="eyebrow">Member 3 • Product Catalog</p>
        <h1>Products &amp; Inventory</h1>
        <p class="muted">Browse drinks, pastries, and beans or add new menu items.</p>
      </div>
      <button type="button" class="btn-primary" @click="showAddForm = !showAddForm">
        {{ showAddForm ? 'Close Form' : '+ New Product' }}
      </button>
    </div>

    <div v-if="showAddForm" class="panel add-panel">
      <h2 class="sub-heading">Add Product</h2>
      <form class="form-grid" @submit.prevent="submitProduct">
        <div v-if="formError" class="alert alert-error full-span">{{ formError }}</div>

        <div class="field">
          <label for="prod-name">Product Name</label>
          <input id="prod-name" v-model="newProduct.name" type="text" placeholder="Matcha Latte" />
        </div>

        <div class="field">
          <label for="prod-cat">Category</label>
          <select id="prod-cat" v-model="newProduct.category">
            <option value="Coffee">Coffee</option>
            <option value="Pastry">Pastry</option>
            <option value="Beans">Beans</option>
          </select>
        </div>

        <div class="field">
          <label for="prod-price">Price ($)</label>
          <input
            id="prod-price"
            v-model="newProduct.price"
            type="number"
            step="0.25"
            min="0.25"
            placeholder="4.50"
          />
        </div>

        <div class="field">
          <label for="prod-stock">Stock</label>
          <input id="prod-stock" v-model="newProduct.stock" type="number" min="0" />
        </div>

        <div class="field full-span">
          <label for="prod-desc">Description</label>
          <input
            id="prod-desc"
            v-model="newProduct.desc"
            type="text"
            placeholder="Ceremonial grade matcha whisked with steamed milk."
          />
        </div>

        <div class="full-span">
          <button type="submit" class="btn-primary">Save Product</button>
        </div>
      </form>
    </div>

    <div class="toolbar">
      <input
        v-model="search"
        type="search"
        class="search-input"
        placeholder="Search products..."
        aria-label="Search products"
      />
      <div class="chips">
        <button
          v-for="cat in categories"
          :key="cat"
          type="button"
          :class="['chip', { active: selectedCategory === cat }]"
          @click="selectedCategory = cat"
        >
          {{ cat }}
        </button>
      </div>
    </div>

    <div v-if="filteredProducts.length === 0" class="panel muted empty-state">
      No products match your filter.
    </div>

    <div v-else class="product-grid">
      <article v-for="item in filteredProducts" :key="item.id" class="panel product-card">
        <div>
          <div class="card-top">
            <span class="badge">{{ item.category }}</span>
            <span class="price">${{ item.price.toFixed(2) }}</span>
          </div>
          <h3 class="prod-name">{{ item.name }}</h3>
          <p class="muted prod-desc">{{ item.desc }}</p>
        </div>

        <div class="card-footer">
          <span :class="['stock', { low: item.stock <= 5 }]">
            Stock: {{ item.stock }}
          </span>
          <div class="card-actions">
            <button type="button" class="btn-secondary" @click="emit('add-to-cart', item)">
              + Order
            </button>
            <button type="button" class="btn-danger" @click="emit('delete-product', item.id)">
              Remove
            </button>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.add-panel {
  margin-bottom: 1.5rem;
}

.sub-heading {
  font-size: 1.1rem;
  margin-bottom: 1rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
}

.full-span {
  grid-column: 1 / -1;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 1.25rem;
}

.search-input {
  flex: 1 1 220px;
  max-width: 320px;
  padding: 0.55rem 0.8rem;
  border: 1px solid var(--input-border);
  border-radius: 8px;
  background: #fff;
}

.chips {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.chip {
  border: 1px solid var(--input-border);
  background: #fff;
  color: var(--ink);
  border-radius: 99px;
  padding: 0.35rem 0.9rem;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 600;
}

.chip.active {
  background: var(--ink);
  color: #fff;
  border-color: var(--ink);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.15rem;
}

.product-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 1rem;
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.65rem;
}

.price {
  color: var(--accent-dark);
  font-weight: 700;
  font-size: 1.05rem;
}

.prod-name {
  font-size: 1.05rem;
  margin-bottom: 0.35rem;
}

.prod-desc {
  font-size: 0.88rem;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--border);
}

.stock {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--muted);
}

.stock.low {
  color: var(--danger-ink);
}

.card-actions {
  display: flex;
  gap: 0.45rem;
}

.empty-state {
  text-align: center;
}
</style>
