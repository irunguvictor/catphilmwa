<template>
  <div class="container">
    <h1>Site Nearly Ready</h1>
    <p>We are working hard. Stay tuned.</p>

    <div class="progress">
      <div class="progress-bar" :style="{ width: progress + '%' }">
        {{ progress }}%
      </div>
    </div>

    <form @submit.prevent="subscribe">
      <input
        type="email"
        v-model="email"
        placeholder="Enter your email"
        required
      />
      <button type="submit">Notify Me</button>
    </form>

    <p class="message" v-if="message">{{ message }}</p>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'ComingSoon',
  data() {
    return {
      email: '',
      progress: 85,
      message: ''
    }
  },
  methods: {
    async subscribe() {
      try {
        const res = await axios.post('http://localhost:8000/api/subscribe', {
          email: this.email
        })
        this.message = res.data.message
        this.email = ''
      } catch (err) {
        this.message = err.response?.data?.message || 'Error occurred'
      }
    }
  }
}
</script>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: #111;
  color: white;
  text-align: center;
}

.progress {
  width: 300px;
  background: #333;
  border-radius: 20px;
  margin: 20px 0;
}

.progress-bar {
  background: #00c2ff;
  padding: 6px;
  border-radius: 20px;
  transition: width 1s ease;
}

input {
  padding: 10px;
  width: 250px;
  border-radius: 6px;
  border: none;
  margin-bottom: 10px;
}

button {
  padding: 10px 20px;
  border: none;
  background: #00c2ff;
  color: white;
  cursor: pointer;
  border-radius: 6px;
}

.message {
  margin-top: 15px;
}
</style>
