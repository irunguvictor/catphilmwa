<template>
  <section class="subscription-section">
    <div class="subscription-container">
      <div class="subscription-header">
        <h2>Stay Informed About Our Launch</h2>
        <p>Join our mailing list for updates, early access opportunities, and helpful business resources.</p>
      </div>
      
      <form @submit.prevent="handleSubmit" class="subscription-form">
        <div class="form-group">
          <div class="input-group">
            <label for="name">Full Name *</label>
            <input 
              type="text" 
              id="name"
              v-model="name" 
              placeholder="John Smith" 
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
              placeholder="john@company.com" 
              required
              :class="{ 'error': emailError }"
            >
            <div v-if="emailError" class="error-message">{{ emailError }}</div>
          </div>
        </div>
        
        <div class="input-group">
          <label for="company">Company (Optional)</label>
          <input 
            type="text" 
            id="company"
            v-model="company" 
            placeholder="Your company name"
          >
        </div>
        
        <div class="input-group">
          <label>What interests you most?</label>
          <div class="checkbox-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="interests" value="product-updates">
              <span>Product updates</span>
            </label>
            <label class="checkbox-label">
              <input type="checkbox" v-model="interests" value="case-studies">
              <span>Case studies</span>
            </label>
            <label class="checkbox-label">
              <input type="checkbox" v-model="interests" value="webinars">
              <span>Webinars & events</span>
            </label>
            <label class="checkbox-label">
              <input type="checkbox" v-model="interests" value="resources">
              <span>Business resources</span>
            </label>
          </div>
        </div>
        
        <div class="privacy-agreement">
          <label class="checkbox-label">
            <input type="checkbox" v-model="agreed" required>
            <span>
              I agree to receive emails from Catphilmwa Enterprises. I can unsubscribe at any time. 
              <a href="#">Privacy Policy</a>
            </span>
          </label>
        </div>
        
        <button type="submit" class="submit-button" :disabled="isSubmitting">
          <span v-if="!isSubmitting">
            <i class="fas fa-paper-plane"></i>
            Subscribe for Updates
          </span>
          <span v-else>
            <i class="fas fa-spinner fa-spin"></i>
            Processing...
          </span>
        </button>
        
        <div v-if="successMessage" class="success-message">
          <i class="fas fa-check-circle"></i>
          <div>
            <h4>Thank you for subscribing!</h4>
            <p>{{ successMessage }}</p>
          </div>
        </div>
        
        <div class="form-footer">
          <p><small>We respect your privacy and will never share your information.</small></p>
        </div>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const company = ref('')
const interests = ref([])
const agreed = ref(false)

const nameError = ref('')
const emailError = ref('')
const successMessage = ref('')
const isSubmitting = ref(false)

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
    emailError.value = 'Please agree to the privacy policy'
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
    successMessage.value = `Thank you ${name.value}! We've sent a confirmation email to ${email.value}.`
    
    // Store in localStorage
    const subscribers = JSON.parse(localStorage.getItem('professionalSubscribers') || '[]')
    subscribers.push({
      name: name.value,
      email: email.value,
      company: company.value,
      interests: interests.value,
      date: new Date().toISOString()
    })
    localStorage.setItem('professionalSubscribers', JSON.stringify(subscribers))
    
    // Reset form
    name.value = ''
    email.value = ''
    company.value = ''
    interests.value = []
    agreed.value = false
    
  } catch (error) {
    emailError.value = 'Unable to process your request. Please try again.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
.subscription-section {
  padding: 64px 0;
}

.subscription-container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  border-radius: var(--radius-lg);
  padding: 48px;
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
}

.subscription-header {
  text-align: center;
  margin-bottom: 40px;
}

.subscription-header h2 {
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 16px;
  color: var(--text-color);
}

.subscription-header p {
  font-size: 16px;
  color: var(--text-light);
  line-height: 1.6;
}

.subscription-form {
  width: 100%;
}

.form-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
}

@media (max-width: 640px) {
  .form-group {
    grid-template-columns: 1fr;
  }
}

.input-group {
  margin-bottom: 24px;
}

.input-group label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 8px;
  color: var(--text-color);
}

.input-group input[type="text"],
.input-group input[type="email"] {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius);
  background: white;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.input-group input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.input-group input.error {
  border-color: #dc2626;
}

.error-message {
  font-size: 14px;
  color: #dc2626;
  margin-top: 4px;
}

.checkbox-group {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin-top: 8px;
}

@media (max-width: 480px) {
  .checkbox-group {
    grid-template-columns: 1fr;
  }
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: var(--text-color);
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  width: 16px;
  height: 16px;
  accent-color: var(--primary-color);
}

.privacy-agreement {
  margin: 32px 0;
  padding: 20px;
  background: var(--background-light);
  border-radius: var(--radius);
  border: 1px solid var(--border-color);
}

.privacy-agreement .checkbox-label {
  font-size: 14px;
  line-height: 1.5;
}

.privacy-agreement a {
  color: var(--primary-color);
  text-decoration: none;
}

.privacy-agreement a:hover {
  text-decoration: underline;
}

.submit-button {
  width: 100%;
  padding: 16px 24px;
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--radius);
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.submit-button:hover:not(:disabled) {
  background: var(--primary-dark);
}

.submit-button:disabled {
  background: var(--text-light);
  cursor: not-allowed;
}

.success-message {
  margin-top: 24px;
  padding: 20px;
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-radius: var(--radius);
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.success-message i {
  color: #10b981;
  font-size: 20px;
  margin-top: 2px;
}

.success-message h4 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 4px;
  color: #065f46;
}

.success-message p {
  font-size: 14px;
  color: #047857;
  line-height: 1.5;
}

.form-footer {
  margin-top: 24px;
  text-align: center;
}

.form-footer small {
  font-size: 13px;
  color: var(--text-light);
}

@media (max-width: 768px) {
  .subscription-container {
    padding: 32px 24px;
  }
  
  .subscription-header h2 {
    font-size: 24px;
  }
}
</style>