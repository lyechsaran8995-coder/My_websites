<script setup>
import { ref } from 'vue'

const props = defineProps({
  users: {
    type: Array,
    default: () => [],
  },
  currentUser: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['login', 'logout', 'navigate'])

const email = ref('')
const password = ref('')
const error = ref('')

function handleSubmit() {
  error.value = ''
  const trimmedEmail = email.value.trim().toLowerCase()
  if (!trimmedEmail || !password.value) {
    error.value = 'Please enter both email and password.'
    return
  }

  const matched = props.users.find(
    (u) => u.email.toLowerCase() === trimmedEmail && u.password === password.value,
  )

  if (!matched) {
    error.value = 'Invalid email or password. Try demo@roasthaven.com / 123456 or register first.'
    return
  }

  emit('login', matched)
  password.value = ''
}
</script>

<template>
  <section class="auth-shell">
    <div class="panel">
      <p class="eyebrow">Member 1 • Authentication</p>
      <h1 class="auth-title">Sign in to Roast &amp; Haven</h1>
      <p class="muted auth-subtitle">
        Access your coffee shop workspace, manage orders, and view the dashboard.
      </p>

      <div v-if="currentUser" class="form-stack">
        <div class="alert alert-success">
          Signed in as <strong>{{ currentUser.name }}</strong> ({{ currentUser.role }})
        </div>
        <div class="actions-row">
          <button type="button" class="btn-primary" @click="emit('navigate', 'dashboard')">
            Go to Dashboard
          </button>
          <button type="button" class="btn-secondary" @click="emit('logout')">
            Sign Out
          </button>
        </div>
      </div>

      <form v-else class="form-stack" @submit.prevent="handleSubmit">
        <div v-if="error" class="alert alert-error">{{ error }}</div>

        <div class="field">
          <label for="login-email">Email Address</label>
          <input
            id="login-email"
            v-model="email"
            type="email"
            placeholder="demo@roasthaven.com"
            autocomplete="email"
          />
        </div>

        <div class="field">
          <label for="login-password">Password</label>
          <input
            id="login-password"
            v-model="password"
            type="password"
            placeholder="Enter password"
            autocomplete="current-password"
          />
        </div>

        <button type="submit" class="btn-primary">Sign In</button>

        <p class="muted switch-copy">
          Need an account?
          <button type="button" class="link-btn" @click="emit('navigate', 'register')">
            Create one here
          </button>
        </p>
      </form>
    </div>
  </section>
</template>

<style scoped>
.auth-title {
  font-size: 1.55rem;
  margin-bottom: 0.35rem;
}

.auth-subtitle {
  margin-bottom: 1.25rem;
}

.actions-row {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.switch-copy {
  text-align: center;
  margin-top: 0.25rem;
}

.link-btn {
  background: none;
  border: none;
  padding: 0;
  color: var(--accent-dark);
  font-weight: 600;
  cursor: pointer;
  text-decoration: underline;
}
</style>
