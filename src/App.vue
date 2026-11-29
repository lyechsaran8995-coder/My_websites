<script setup>
import { ref } from 'vue'
import About from './About.vue'
import LoginView from './views/LoginView.vue'
import RegisterView from './views/RegisterView.vue'
import ProductView from './views/ProductView.vue'
import CustomerView from './views/CustomerView.vue'
import DashboardView from './views/DashboardView.vue'

const activeView = ref('home')
const cartCount = ref(0)
const currentUser = ref(null)

const users = ref([
  {
    id: 1,
    name: 'Team Lead',
    email: 'demo@roasthaven.com',
    role: 'Manager',
    password: '123456',
  },
])

const products = ref([
  {
    id: 1,
    name: 'Espresso',
    category: 'Coffee',
    price: 2.5,
    stock: 24,
    desc: 'Rich double shot of freshly roasted Arabica.',
  },
  {
    id: 2,
    name: 'Caramel Latte',
    category: 'Coffee',
    price: 4.25,
    stock: 18,
    desc: 'Steamed milk, espresso, and house caramel.',
  },
  {
    id: 3,
    name: 'Iced Cold Brew',
    category: 'Coffee',
    price: 3.75,
    stock: 15,
    desc: 'Slow-steeped 18 hours for a smooth finish.',
  },
  {
    id: 4,
    name: 'Butter Croissant',
    category: 'Pastry',
    price: 3.25,
    stock: 5,
    desc: 'Flaky, golden French pastry baked daily.',
  },
  {
    id: 5,
    name: 'Single-Origin Beans (250g)',
    category: 'Beans',
    price: 12.0,
    stock: 11,
    desc: 'Medium-roast whole beans with cocoa and citrus notes.',
  },
])

const customers = ref([
  {
    id: 1,
    name: 'Sokha Chan',
    phone: '012 345 678',
    email: 'sokha@example.com',
    tier: 'VIP',
    visits: 18,
  },
  {
    id: 2,
    name: 'Dara Pich',
    phone: '098 221 410',
    email: 'dara@example.com',
    tier: 'Regular',
    visits: 7,
  },
  {
    id: 3,
    name: 'Malis Keo',
    phone: '077 889 102',
    email: 'malis@example.com',
    tier: 'New',
    visits: 1,
  },
])

const navItems = [
  { id: 'home', label: 'Home' },
  { id: 'about', label: 'About' },
  { id: 'product', label: 'Product' },
  { id: 'customer', label: 'Customer' },
  { id: 'dashboard', label: 'Dashboard' },
  { id: 'login', label: 'Login' },
  { id: 'register', label: 'Register' },
]

function nextId(list) {
  return list.reduce((max, item) => Math.max(max, item.id), 0) + 1
}

function handleLogin(user) {
  currentUser.value = user
  activeView.value = 'dashboard'
}

function handleLogout() {
  currentUser.value = null
}

function handleRegister(payload) {
  users.value.push({ id: nextId(users.value), ...payload })
}

function handleAddProduct(payload) {
  products.value.push({ id: nextId(products.value), ...payload })
}

function handleDeleteProduct(id) {
  products.value = products.value.filter((item) => item.id !== id)
}

function handleAddToCart(item) {
  cartCount.value++
  if (item && item.stock > 0) {
    item.stock--
  }
}

function handleAddCustomer(payload) {
  customers.value.push({ id: nextId(customers.value), visits: 1, ...payload })
}

function handleDeleteCustomer(id) {
  customers.value = customers.value.filter((c) => c.id !== id)
}
</script>

<template>
  <div class="page">
    <header class="nav">
      <button type="button" class="brand" @click="activeView = 'home'">
        ☕ Roast &amp; Haven
      </button>

      <nav class="nav-links" aria-label="Main navigation">
        <button
          v-for="item in navItems"
          :key="item.id"
          type="button"
          :class="['nav-btn', { active: activeView === item.id }]"
          @click="activeView = item.id"
        >
          {{ item.label }}
        </button>
      </nav>

      <div class="nav-meta">
        <span v-if="currentUser" class="badge">{{ currentUser.name }}</span>
        <span class="cart">Cart ({{ cartCount }})</span>
      </div>
    </header>

    <main class="main-content">
      <template v-if="activeView === 'home'">
        <section class="hero">
          <p class="hero-eyebrow">Small-batch roasted, thoughtfully brewed</p>
          <h1>Freshly Roasted Coffee, Every Morning</h1>
          <p class="hero-copy">
            Discover carefully sourced, single-origin beans roasted in small batches
            for a smooth, memorable cup — brewed fresh for you every day.
          </p>
          <div class="hero-highlights" aria-label="Our coffee promise">
            <span>Ethically sourced beans</span>
            <span>Roasted fresh weekly</span>
            <span>Made with care</span>
          </div>
          <div class="hero-actions">
            <button type="button" class="btn-primary" @click="activeView = 'product'">
              Manage Products
            </button>
            <button type="button" class="hero-ghost" @click="activeView = 'dashboard'">
              Open Dashboard
            </button>
          </div>
        </section>

        <section id="menu" class="section">
          <h2>Popular Drinks &amp; Pastries</h2>
          <div class="grid">
            <div v-for="item in products.slice(0, 4)" :key="item.id" class="card">
              <div class="row">
                <strong>{{ item.name }}</strong>
                <span class="price">${{ item.price.toFixed(2) }}</span>
              </div>
              <p>{{ item.desc }}</p>
              <button type="button" class="btn-secondary" @click="handleAddToCart(item)">
                + Add to Order
              </button>
            </div>
          </div>
        </section>
      </template>

      <About v-else-if="activeView === 'about'" />

      <LoginView
        v-else-if="activeView === 'login'"
        :users="users"
        :current-user="currentUser"
        @login="handleLogin"
        @logout="handleLogout"
        @navigate="activeView = $event"
      />

      <RegisterView
        v-else-if="activeView === 'register'"
        @register="handleRegister"
        @navigate="activeView = $event"
      />

      <ProductView
        v-else-if="activeView === 'product'"
        :products="products"
        @add-product="handleAddProduct"
        @delete-product="handleDeleteProduct"
        @add-to-cart="handleAddToCart"
      />

      <CustomerView
        v-else-if="activeView === 'customer'"
        :customers="customers"
        @add-customer="handleAddCustomer"
        @delete-customer="handleDeleteCustomer"
      />

      <DashboardView
        v-else-if="activeView === 'dashboard'"
        :products="products"
        :customers="customers"
        :cart-count="cartCount"
        :current-user="currentUser"
        @navigate="activeView = $event"
      />
    </main>

    <footer id="visit" class="footer">
      <p><strong>Visit Us:</strong> 124 Artisan Way • Open Daily 7 AM – 7 PM</p>
    </footer>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg);
  color: var(--ink);
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.75rem;
  padding: 0.85rem 1.75rem;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
}

.brand {
  background: none;
  border: none;
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--ink);
  cursor: pointer;
  padding: 0;
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.nav-btn {
  background: transparent;
  border: 1px solid transparent;
  border-radius: 8px;
  padding: 0.4rem 0.75rem;
  color: var(--ink);
  font-weight: 500;
  font-size: 0.92rem;
  cursor: pointer;
}

.nav-btn:hover {
  background: var(--bg);
}

.nav-btn.active {
  background: var(--surface-alt);
  border-color: var(--input-border);
  font-weight: 700;
}

.nav-meta {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.cart {
  background: var(--ink);
  color: #fff;
  padding: 0.35rem 0.85rem;
  border-radius: 99px;
  font-size: 0.85rem;
  font-weight: 600;
}

.main-content {
  flex: 1;
}

.hero {
  text-align: center;
  padding: 4.25rem 1.5rem;
  background: var(--ink);
  color: #fff;
}

.hero h1 {
  font-size: 2.2rem;
  margin-bottom: 0.65rem;
}

.hero-eyebrow {
  color: #e4a77d;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  font-size: 0.75rem;
  font-weight: 700;
  margin-bottom: 0.75rem;
}

.hero-copy {
  max-width: 600px;
  margin: 0 auto 1.25rem;
  color: #d6c8bc;
}

.hero-highlights {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-bottom: 1.75rem;
}

.hero-highlights span {
  border: 1px solid #6b5548;
  border-radius: 99px;
  padding: 0.35rem 0.75rem;
  color: #f0dfd2;
  font-size: 0.8rem;
}

.hero-actions {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.hero-ghost {
  background: transparent;
  color: #fff;
  border: 1px solid #8a7060;
  border-radius: 8px;
  padding: 0.65rem 1.15rem;
  font-weight: 600;
  cursor: pointer;
}

.hero-ghost:hover {
  background: rgba(255, 255, 255, 0.1);
}

.section {
  max-width: 960px;
  margin: 0 auto;
  padding: 3rem 1.5rem;
}

.section h2 {
  text-align: center;
  margin-bottom: 1.5rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 1.2rem;
}

.card {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 1.25rem;
  border-radius: 10px;
  box-shadow: var(--shadow);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 0.85rem;
}

.row {
  display: flex;
  justify-content: space-between;
  gap: 0.5rem;
}

.price {
  color: var(--accent-dark);
  font-weight: 700;
}

.card p {
  font-size: 0.9rem;
  color: var(--muted);
}

.footer {
  text-align: center;
  padding: 1.35rem;
  background: var(--surface-alt);
  font-size: 0.9rem;
}
</style>
