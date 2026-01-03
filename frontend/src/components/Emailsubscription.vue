<template>
  <div class="email-subscription">
    <div class="subscription-header">
      <h2><i class="fas fa-envelope-open-text"></i> Get Early Access</h2>
      <p>Be the first to know when we launch our online platform</p>
    </div>
    
    <div class="subscription-benefits">
      <div class="benefit">
        <i class="fas fa-percentage"></i>
        <span>Launch Discount</span>
      </div>
      <div class="benefit">
        <i class="fas fa-gift"></i>
        <span>Free Delivery Offer</span>
      </div>
      <div class="benefit">
        <i class="fas fa-star"></i>
        <span>Priority Ordering</span>
      </div>
    </div>
    
    <form @submit.prevent="handleSubmit" class="subscription-form">
      <div class="form-group">
        <div class="input-group">
          <label for="name">Full Name *</label>
          <input 
            type="text" 
            id="name"
            v-model="name" 
            placeholder="Your name"
            required
            :class="{ 'error': nameError }"
          >
          <div v-if="nameError" class="error-message">{{ nameError }}</div>
        </div>
        
        <div class="input-group">
          <label for="email">Email Address *</label>
          <input 
            type="email" 
            id="email"
            v-model="email" 
            placeholder="your@email.com"
            required
            :class="{ 'error': emailError }"
          >
          <div v-if="emailError" class="error-message">{{ emailError }}</div>
        </div>
      </div>
      
      <div class="input-group">
        <label>I'm interested in:</label>
        <div class="interest-options">
          <label class="option-label">
            <input type="checkbox" v-model="interests" value="eggs">
            <span>Fresh Eggs</span>
          </label>
          <label class="option-label">
            <input type="checkbox" v-model="interests" value="chickens">
            <span>Layer Chickens</span>
          </label>
          <label class="option-label">
            <input type="checkbox" v-model="interests" value="feed">
            <span>Poultry Feed</span>
          </label>
          <label class="option-label">
            <input type="checkbox" v-model="interests" value="consultation">
            <span>Farm Consultation</span>
          </label>
        </div>
      </div>
      
      <div class="privacy-agreement">
        <label class="checkbox-label">
          <input type="checkbox" v-model="agreed" required>
          <span>
            I agree to receive updates from Catphilmwa Poultry. 
            <a href="#">Privacy Policy</a>
          </span>
        </label>
      </div>
      
      <button type="submit" class="submit-button" :disabled="isSubmitting">
        <span v-if="!isSubmitting">
          <i class="fas fa-paper-plane"></i>
          Join Waitlist
        </span>
        <span v-else>
          <i class="fas fa-spinner fa-spin"></i>
          Processing...
        </span>
      </button>
      
      <div v-if="successMessage" class="success-message">
        <i class="fas fa-check-circle"></i>
        <div>
          <h4>Welcome to the Flock!</h4>
          <p>{{ successMessage }}</p>
          <small>You're subscriber #{{ subscriberCount }}</small>
        </div>
      </div>
      
      <div class="subscriber-count">
        <i class="fas fa-users"></i>
        <span>{{ totalSubscribers.toLocaleString() }} poultry enthusiasts already joined</span>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const name = ref('')
const email = ref('')
const interests = ref([])
const agreed = ref(false)

const nameError = ref('')
const emailError = ref('')
const successMessage = ref('')
const isSubmitting = ref(false)
const subscriberCount = ref(0)
const totalSubscribers = ref(1247)

const validateForm = () => {
  nameError.value = ''
  emailError.value = ''
  
  if (!name.value.trim()) {
    nameError.value = 'Please enter your name'
    return false
  }
  
  if (!email.value) {
    emailError.value = 'Please enter your email address'
    return false
  }
  
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email.value)) {
    emailError.value = 'Please enter a valid email address'
    return false
  }
  
  if (!agreed.value) {
    emailError.value = 'Please agree to receive updates'
    return false
  }
  
  return true
}

const handleSubmit = async () => {
  if (!validateForm()) return
  
  isSubmitting.value = true
  
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1500))
    
    // Success
    subscriberCount.value = totalSubscribers.value + 1
    successMessage.value = `Thank you ${name.value}! We'll notify you about our launch and special offers.`
    totalSubscribers.value += 1
    
    // Store in localStorage
    const subscribers = JSON.parse(localStorage.getItem('poultrySubscribers') || '[]')
    subscribers.push({
      name: name.value,
      email: email.value,
      interests: interests.value,
      date: new Date().toISOString()
    })
    localStorage.setItem('poultrySubscribers', JSON.stringify(subscribers))
    
    // Reset form
    name.value = ''
    email.value = ''
    interests.value = []
    agreed.value = false
    
  } catch (error) {
    emailError.value = 'Unable to process your request. Please try again.'
  } finally {
    isSubmitting.value = false
  }
}

onMounted(() => {
  // Load subscriber count from localStorage
  const subscribers = JSON.parse(localStorage.getItem('poultrySubscribers') || '[]')
  totalSubscribers.value = 1247 + subscribers.length
})
</script>

<style scoped>
.email-subscription {
  background: var(--card-bg);
  backdrop-filter: blur(10px);
  border-radius: var(--border-radius);
  padding: 40px;
  box-shadow: var(--card-shadow);
  border: 2px solid rgba(46, 125, 50, 0.1);
}

.subscription-header {
  text-align: center;
  margin-bottom: 30px;
}

.subscription-header h2 {
  font-family: 'Roboto Slab', serif;
  font-size: 28px;
  color: var(--text-color);
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.subscription-header h2 i {
  color: var(--primary-color);
}

.subscription-header p {
  font-size: 16px;
  color: var(--text-light);
}

.subscription-benefits {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.benefit {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  background: linear-gradient(135deg, rgba(46, 125, 50, 0.1), rgba(255, 152, 0, 0.1));
  border-radius: 50px;
  border: 1px solid rgba(46, 125, 50, 0.2);
}

.benefit i {
  color: var(--primary-color);
  font-size: 16px;
}

.benefit span {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-color);
}

.subscription-form {
  max-width: 600px;
  margin: 0 auto;
}

.form-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 25px;
}

@media (max-width: 768px) {
  .form-group {
    grid-template-columns: 1fr;
  }
}

.input-group {
  margin-bottom: 20px;
}

.input-group label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-color);
  margin-bottom: 8px;
}

.input-group input[type="text"],
.input-group input[type="email"] {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  background: white;
  transition: var(--transition);
}

.input-group input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.1);
}

.input-group input.error {
  border-color: #dc2626;
}

.error-message {
  font-size: 13px;
  color: #dc2626;
  margin-top: 5px;
}

.interest-options {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin-top: 10px;
}

.option-label {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 15px;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
}

.option-label:hover {
  border-color: var(--primary-color);
}

.option-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  accent-color: var(--primary-color);
}

.option-label span {
  font-size: 14px;
  color: var(--text-color);
  font-weight: 500;
}

.privacy-agreement {
  margin: 25px 0;
  padding: 20px;
  background: rgba(255, 255, 255, 0.5);
  border-radius: 8px;
  border: 1px solid rgba(0, 0, 0, 0.1);
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  margin-top: 3px;
  width: 18px;
  height: 18px;
  accent-color: var(--primary-color);
  flex-shrink: 0;
}

.checkbox-label span {
  font-size: 14px;
  color: var(--text-light);
  line-height: 1.5;
}

.checkbox-label a {
  color: var(--primary-color);
  text-decoration: none;
  font-weight: 500;
}

.checkbox-label a:hover {
  text-decoration: underline;
}

.submit-button {
  width: 100%;
  padding: 16px;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(46, 125, 50, 0.3);
}

.submit-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.success-message {
  margin-top: 20px;
  padding: 20px;
  background: linear-gradient(135deg, rgba(46, 125, 50, 0.1), rgba(255, 152, 0, 0.1));
  border-radius: 8px;
  border: 2px solid var(--primary-color);
  display: flex;
  align-items: flex-start;
  gap: 15px;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.success-message i {
  color: var(--primary-color);
  font-size: 24px;
  margin-top: 2px;
}

.success-message h4 {
  font-size: 16px;
  font-weight: 600;
  color: var(--primary-dark);
  margin-bottom: 5px;
}

.success-message p {
  font-size: 14px;
  color: var(--text-color);
  margin-bottom: 5px;
}

.success-message small {
  font-size: 12px;
  color: var(--text-light);
}

.subscriber-count {
  margin-top: 20px;
  padding: 15px;
  background: white;
  border-radius: 8px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: var(--text-light);
  font-size: 14px;
}

.subscriber-count i {
  color: var(--primary-color);
}

@media (max-width: 768px) {
  .email-subscription {
    padding: 30px 20px;
  }
  
  .subscription-header h2 {
    font-size: 24px;
  }
  
  .interest-options {
    grid-template-columns: 1fr;
  }
}
</style>