<script setup>
import { reactive, ref } from 'vue'

const emit = defineEmits(['register', 'navigate'])

const form = reactive({
  name: '',
  email: '',
  role: 'Staff',
  password: '',
  confirmPassword: '',
})

const error = ref('')
const success = ref('')

function handleSubmit() {
  error.value = ''
  success.value = ''

  if (!form.name.trim() || !form.email.trim()) {
    error.value = 'Full name and email are required.'
    return
  }
  if (form.password.length < 6) {
    error.value = 'Password must be at least 6 characters.'
    return
  }
  if (form.password !== form.confirmPassword) {
    error.value = 'Passwords do not match.'
    return
  }

  emit('register', {
    name: form.name.trim(),
    email: form.email.trim().toLowerCase(),
    role: form.role,
    password: form.password,
  })

  success.value = `Account created for ${form.name.trim()}. You can sign in now.`
  form.name = ''
  form.email = ''
  form.password = ''
  form.confirmPassword = ''
}
</script>

<template>
  <section class="auth-shell">
    <div class="panel">
      <p class="eyebrow">Member 2 • Registration</p>
      <h1 class="auth-title">Create an Account</h1>
      <p class="muted auth-subtitle">
        Register a new team member or customer profile for Roast &amp; Haven.
      </p>

      <form class="form-stack" @submit.prevent="handleSubmit">
        <div v-if="error" class="alert alert-error">{{ error }}</div>
        <div v-if="success" class="alert alert-success">
          {{ success }}
          <button type="button" class="link-btn" @click="emit('navigate', 'login')">
            Go to Login
          </button>
        </div>

        <div class="field">
          <label for="reg-name">Full Name</label>
          <input id="reg-name" v-model="form.name" type="text" placeholder="Sokha Chan" />
        </div>

        <div class="field">
          <label for="reg-email">Email Address</label>
          <input
            id="reg-email"
            v-model="form.email"
            type="email"
            placeholder="sokha@roasthaven.com"
          />
        </div>

        <div class="field">
          <label for="reg-role">Role</label>
          <select id="reg-role" v-model="form.role">
            <option value="Staff">Staff</option>
            <option value="Manager">Manager</option>
            <option value="Customer">Customer</option>
          </select>
        </div>

        <div class="field">
          <label for="reg-password">Password</label>
          <input
            id="reg-password"
            v-model="form.password"
            type="password"
            placeholder="Minimum 6 characters"
          />
        </div>

        <div class="field">
          <label for="reg-confirm">Confirm Password</label>
          <input
            id="reg-confirm"
            v-model="form.confirmPassword"
            type="password"
            placeholder="Repeat password"
          />
        </div>

        <button type="submit" class="btn-primary">Register Account</button>

        <p class="muted switch-copy">
          Already registered?
          <button type="button" class="link-btn" @click="emit('navigate', 'login')">
            Sign in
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

.switch-copy {
  text-align: center;
  margin-top: 0.25rem;
}

.link-btn {
  background: none;
  border: none;
  padding: 0 0 0 0.25rem;
  color: var(--accent-dark);
  font-weight: 600;
  cursor: pointer;
  text-decoration: underline;
}
</style>
