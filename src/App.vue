<script setup>
import { ref } from 'vue'

const cartCount = ref(0)
const menu = [
  { id: 1, name: 'Espresso', price: 2.50, desc: 'Rich double shot of freshly roasted Arabica.' },
  { id: 2, name: 'Caramel Latte', price: 4.25, desc: 'Steamed milk, espresso, and house caramel.' },
  { id: 3, name: 'Iced Cold Brew', price: 3.75, desc: 'Slow-steeped 18 hours for a smooth finish.' },
  { id: 4, name: 'Butter Croissant', price: 3.25, desc: 'Flaky, golden French pastry baked daily.' }
]
</script>

<template>
  <div class="page">
    <!-- Navbar -->
    <header class="nav">
      <strong>☕ Roast &amp; Haven</strong>
      <nav>
        <a href="#menu">Menu</a>
        <a href="#visit">Visit</a>
        <span class="cart">Cart ({{ cartCount }})</span>
      </nav>
    </header>

    <!-- Hero -->
    <section class="hero">
      <p class="eyebrow">Small-batch roasted, thoughtfully brewed</p>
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
      <a href="#menu" class="btn">View Menu</a>
    </section>

    <!-- Menu -->
    <section id="menu" class="section">
      <h2>Popular Drinks &amp; Pastries</h2>
      <div class="grid">
        <div v-for="item in menu" :key="item.id" class="card">
          <div class="row">
            <strong>{{ item.name }}</strong>
            <span class="price">${{ item.price.toFixed(2) }}</span>
          </div>
          <p>{{ item.desc }}</p>
          <button @click="cartCount++">+ Add to Order</button>
        </div>
      </div>
    </section>

    <!-- Footer / Visit -->
    <footer id="visit" class="footer">
      <p><strong>Visit Us:</strong> 124 Artisan Way • Open Daily 7 AM – 7 PM</p>
    </footer>
  </div>
</template>

<style scoped>
.page { font-family: system-ui, sans-serif; color: #2c1e16; background: #faf6f0; min-height: 100vh; }
.nav { display: flex; justify-content: space-between; align-items: center; padding: 1rem 2rem; background: #fff; border-bottom: 1px solid #eadfce; }
.nav a { margin-right: 1.2rem; text-decoration: none; color: #2c1e16; font-weight: 500; }
.cart { background: #2c1e16; color: #fff; padding: 0.35rem 0.8rem; border-radius: 99px; font-size: 0.85rem; }

.hero { text-align: center; padding: 4.5rem 1.5rem; background: #2c1e16; color: #fff; }
.hero h1 { font-size: 2.2rem; margin-bottom: 0.5rem; }
.hero .eyebrow { color: #e4a77d; text-transform: uppercase; letter-spacing: 0.12em; font-size: 0.75rem; font-weight: 700; margin-bottom: 0.75rem; }
.hero .hero-copy { max-width: 600px; margin: 0 auto 1.25rem; color: #d6c8bc; }
.hero-highlights { display: flex; justify-content: center; flex-wrap: wrap; gap: 0.6rem; margin-bottom: 1.75rem; }
.hero-highlights span { border: 1px solid #6b5548; border-radius: 99px; padding: 0.35rem 0.75rem; color: #f0dfd2; font-size: 0.8rem; }
.btn { background: #c87d4b; color: #fff; padding: 0.7rem 1.5rem; border-radius: 6px; text-decoration: none; font-weight: 600; }

.section { max-width: 900px; margin: 0 auto; padding: 3rem 1.5rem; }
.section h2 { text-align: center; margin-bottom: 1.5rem; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.2rem; }
.card { background: #fff; padding: 1.25rem; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.06); display: flex; flex-direction: column; justify-content: space-between; }
.row { display: flex; justify-content: space-between; margin-bottom: 0.4rem; }
.price { color: #c87d4b; font-weight: 700; }
.card p { font-size: 0.9rem; color: #6b5b50; margin-bottom: 1rem; }
button { background: #faf6f0; border: 1px solid #d6c8bc; padding: 0.5rem; border-radius: 6px; cursor: pointer; font-weight: 600; }
button:hover { background: #2c1e16; color: #fff; }

.footer { text-align: center; padding: 1.5rem; background: #efe6d8; font-size: 0.9rem; }
</style>