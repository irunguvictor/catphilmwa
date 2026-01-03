<template>
  <div id="app" class="coming-soon-container">
    <!-- Moving background image -->
    <div class="moving-background"></div>
    
    <!-- Dark overlay -->
    <div class="background-overlay"></div>
    
    <!-- Main content -->
    <div class="main-content">
      <!-- Logo & Branding -->
      <header class="brand-header">
        <div class="logo-container">
          <div class="logo-image">
            <!-- Better chicken icon - Clear chicken shape -->
            <div class="chicken-logo">
              <div class="chicken-body"></div>
              <div class="chicken-head"></div>
              <div class="chicken-comb"></div>
              <div class="chicken-beak"></div>
              <div class="chicken-tail"></div>
              <div class="chicken-leg leg-1"></div>
              <div class="chicken-leg leg-2"></div>
            </div>
          </div>
          <div class="brand-text">
            <h1 class="brand-name">CATPHILMWA ENTERPRISES</h1>
            <div class="brand-details">
              <p class="brand-establishment">EST. 2006</p>
              <p class="brand-tagline">A Family Enterprise</p>
            </div>
          </div>
        </div>
        
        <div class="header-contact">
          <div class="contact-item">
            <svg viewBox="0 0 24 24" width="16" height="16" class="contact-icon">
              <path fill="currentColor" d="M12,11.5A2.5,2.5 0 0,1 9.5,9A2.5,2.5 0 0,1 12,6.5A2.5,2.5 0 0,1 14.5,9A2.5,2.5 0 0,1 12,11.5M12,2A7,7 0 0,0 5,9C5,14.25 12,22 12,22C12,22 19,14.25 19,9A7,7 0 0,0 12,2Z" />
            </svg>
            <span>Nairobi, Utawala</span>
          </div>
          <div class="contact-item">
            <svg viewBox="0 0 24 24" width="16" height="16" class="contact-icon">
              <path fill="currentColor" d="M6.62,10.79C8.06,13.62 10.38,15.94 13.21,17.38L15.41,15.18C15.69,14.9 16.08,14.82 16.43,14.93C17.55,15.3 18.75,15.5 20,15.5A1,1 0 0,1 21,16.5V20A1,1 0 0,1 20,21A17,17 0 0,1 3,4A1,1 0 0,1 4,3H7.5A1,1 0 0,1 8.5,4C8.5,5.25 8.7,6.45 9.07,7.57C9.18,7.92 9.1,8.31 8.82,8.59L6.62,10.79Z" />
            </svg>
            <span>0736 854 822</span>
          </div>
          <div class="contact-item">
            <svg viewBox="0 0 24 24" width="16" height="16" class="contact-icon">
              <path fill="currentColor" d="M20,8L12,13L4,8V6L12,11L20,6M20,4H4C2.89,4 2,4.89 2,6V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V6C22,4.89 21.1,4 20,4Z" />
            </svg>
            <span>catphilmwaenterprise@gmail.com</span>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="hero-section">
        <div class="coming-soon-badge">
          <div class="badge-pulse"></div>
          <span class="badge-text">COMING SOON</span>
          <div class="badge-pulse"></div>
        </div>
        
        <h1 class="hero-title">
          Something Exceptional<br>
          <span class="title-highlight">Is On Its Way</span>
        </h1>
        
        <p class="hero-subtitle">
          We're crafting a remarkable new digital experience that reflects<br>
          our years of commitment to excellence and quality service.
        </p>
        
        <div class="launch-section">
          <div class="launch-header">
            <h2>Launching In</h2>
            <p class="launch-date">{{ launchDateFormatted }}</p>
          </div>
          
          <div class="countdown-display">
            <div class="time-block">
              <div class="time-number">{{ days }}</div>
              <div class="time-label">DAYS</div>
            </div>
            <div class="time-colon">:</div>
            <div class="time-block">
              <div class="time-number">{{ hours }}</div>
              <div class="time-label">HOURS</div>
            </div>
            <div class="time-colon">:</div>
            <div class="time-block">
              <div class="time-number">{{ minutes }}</div>
              <div class="time-label">MINUTES</div>
            </div>
            <div class="time-colon">:</div>
            <div class="time-block">
              <div class="time-number">{{ seconds }}</div>
              <div class="time-label">SECONDS</div>
            </div>
          </div>
          
          <div class="development-status">
            <div class="status-header">
              <span>Website Development</span>
              <span class="status-percent">{{ progress }}%</span>
            </div>
            <div class="progress-container">
              <div class="progress-bar" :style="{ width: progress + '%' }"></div>
            </div>
            <div class="status-info">
              <div class="status-phase" :class="{ active: progress >= 20 }">
                <div class="phase-dot"></div>
                <span>Planning</span>
              </div>
              <div class="status-phase" :class="{ active: progress >= 40 }">
                <div class="phase-dot"></div>
                <span>Design</span>
              </div>
              <div class="status-phase" :class="{ active: progress >= 60 }">
                <div class="phase-dot"></div>
                <span>Development</span>
              </div>
              <div class="status-phase" :class="{ active: progress >= 80 }">
                <div class="phase-dot"></div>
                <span>Testing</span>
              </div>
              <div class="status-phase" :class="{ active: progress >= 100 }">
                <div class="phase-dot"></div>
                <span>Launch</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Subscription Section -->
      <section class="subscription-section">
        <div class="subscription-wrapper">
          <div class="subscription-content">
            <div class="subscription-header">
              <h3>Get Early Access</h3>
              <p>Be the first to know when we launch</p>
            </div>
            
            <form @submit.prevent="handleSubscribe" class="subscription-form">
              <div class="form-inputs">
                <div class="input-field">
                  <div class="input-icon">
                    <svg viewBox="0 0 24 24" width="20" height="20">
                      <path fill="currentColor" d="M12,4A4,4 0 0,1 16,8A4,4 0 0,1 12,12A4,4 0 0,1 8,8A4,4 0 0,1 12,4M12,14C16.42,14 20,15.79 20,18V20H4V18C4,15.79 7.58,14 12,14Z" />
                    </svg>
                  </div>
                  <input 
                    type="text" 
                    v-model="name" 
                    placeholder="Your Name"
                    required
                  >
                </div>
                
                <div class="input-field">
                  <div class="input-icon">
                    <svg viewBox="0 0 24 24" width="20" height="20">
                      <path fill="currentColor" d="M20,8L12,13L4,8V6L12,11L20,6M20,4H4C2.89,4 2,4.89 2,6V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V6C22,4.89 21.1,4 20,4Z" />
                    </svg>
                  </div>
                  <input 
                    type="email" 
                    v-model="email" 
                    placeholder="Email Address"
                    required
                  >
                </div>
                
                <button type="submit" class="subscribe-button" :disabled="submitting">
                  <span v-if="!submitting">
                    <svg viewBox="0 0 24 24" width="20" height="20">
                      <path fill="currentColor" d="M2,21L23,12L2,3V10L17,12L2,14V21Z" />
                    </svg>
                    Notify Me
                  </span>
                  <span v-else class="submitting-state">
                    <div class="loading-spinner"></div>
                    Processing...
                  </span>
                </button>
              </div>
              
              <div class="form-notice">
                <label class="notice-label">
                  <input type="checkbox" v-model="agreed" required>
                  <span>
                    I agree to receive updates about our launch. 
                    <a href="#" class="notice-link">Privacy Policy</a>
                  </span>
                </label>
              </div>
            </form>
            
            <div v-if="successMessage" class="success-notification">
              <div class="success-icon">
                <svg viewBox="0 0 24 24" width="24" height="24">
                  <path fill="currentColor" d="M9,20.42L2.79,14.21L5.62,11.38L9,14.77L18.88,4.88L21.71,7.71L9,20.42Z" />
                </svg>
              </div>
              <div class="success-details">
                <h4>Thank you {{ name }}!</h4>
                <p>{{ successMessage }}</p>
              </div>
            </div>
            
            <div class="subscription-stats">
              <div class="stats-icon">
                <svg viewBox="0 0 24 24" width="18" height="18">
                  <path fill="currentColor" d="M16,13C15.71,13 15.38,13 15.03,13.05C16.19,13.89 17,15 17,16.5V19H23V16.5C23,14.17 18.33,13 16,13M8,13C5.67,13 1,14.17 1,16.5V19H15V16.5C15,14.17 10.33,13 8,13M8,11A3,3 0 0,0 11,8A3,3 0 0,0 8,5A3,3 0 0,0 5,8A3,3 0 0,0 8,11M16,11A3,3 0 0,0 19,8A3,3 0 0,0 16,5A3,3 0 0,0 13,8A3,3 0 0,0 16,11Z" />
                </svg>
              </div>
              <span class="stats-text">{{ subscriberCount.toLocaleString() }} people are waiting</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="site-footer">
        <div class="footer-wrapper">
          <div class="footer-brand">
            <div class="footer-logo">
              <div class="mini-chicken"></div>
            </div>
            <div class="footer-info">
              <h4>CATPHILMWA ENTERPRISES</h4>
              <p>Building Excellence Since 2006</p>
            </div>
          </div>
          
          <div class="footer-contact">
            <div class="contact-details">
              <p class="contact-email">catphilmwaenterprise@gmail.com</p>
              <p class="contact-phone">0736 854 822</p>
              <p class="contact-location">Nairobi, Utawala</p>
            </div>
            <div class="footer-social">
              <a href="#" class="social-button">
                <svg viewBox="0 0 24 24" width="20" height="20">
                  <path fill="currentColor" d="M12 2.04C6.5 2.04 2 6.53 2 12.06C2 17.06 5.66 21.21 10.44 21.96V14.96H7.9V12.06H10.44V9.85C10.44 7.34 11.93 5.96 14.22 5.96C15.31 5.96 16.45 6.15 16.45 6.15V8.62H15.19C13.95 8.62 13.56 9.39 13.56 10.18V12.06H16.34L15.89 14.96H13.56V21.96A10 10 0 0,0 22 12.06C22 6.53 17.5 2.04 12 2.04Z" />
                </svg>
              </a>
              <a href="#" class="social-button">
                <svg viewBox="0 0 24 24" width="20" height="20">
                  <path fill="currentColor" d="M22.46,6C21.69,6.35 20.86,6.58 20,6.69C20.88,6.16 21.56,5.32 21.88,4.31C21.05,4.81 20.13,5.16 19.16,5.36C18.37,4.5 17.26,4 16,4C13.65,4 11.73,5.92 11.73,8.29C11.73,8.63 11.77,8.96 11.84,9.27C8.28,9.09 5.11,7.38 3,4.79C2.63,5.42 2.42,6.16 2.42,6.94C2.42,8.43 3.17,9.75 4.33,10.5C3.62,10.5 2.96,10.3 2.38,10C2.38,10 2.38,10 2.38,10.03C2.38,12.11 3.86,13.85 5.82,14.24C5.46,14.34 5.08,14.39 4.69,14.39C4.42,14.39 4.15,14.36 3.89,14.31C4.43,16 6,17.26 7.89,17.29C6.43,18.45 4.58,19.13 2.56,19.13C2.22,19.13 1.88,19.11 1.54,19.07C3.44,20.29 5.7,21 8.12,21C16,21 20.33,14.46 20.33,8.79C20.33,8.6 20.33,8.42 20.32,8.23C21.16,7.63 21.88,6.87 22.46,6Z" />
                </svg>
              </a>
              <a href="#" class="social-button">
                <svg viewBox="0 0 24 24" width="20" height="20">
                  <path fill="currentColor" d="M7.8,2H16.2C19.4,2 22,4.6 22,7.8V16.2A5.8,5.8 0 0,1 16.2,22H7.8C4.6,22 2,19.4 2,16.2V7.8A5.8,5.8 0 0,1 7.8,2M7.6,4A3.6,3.6 0 0,0 4,7.6V16.4C4,18.39 5.61,20 7.6,20H16.4A3.6,3.6 0 0,0 20,16.4V7.6C20,5.61 18.39,4 16.4,4H7.6M17.25,5.5A1.25,1.25 0 0,1 18.5,6.75A1.25,1.25 0 0,1 17.25,8A1.25,1.25 0 0,1 16,6.75A1.25,1.25 0 0,1 17.25,5.5M12,7A5,5 0 0,1 17,12A5,5 0 0,1 12,17A5,5 0 0,1 7,12A5,5 0 0,1 12,7M12,9A3,3 0 0,0 9,12A3,3 0 0,0 12,15A3,3 0 0,0 15,12A3,3 0 0,0 12,9Z" />
                </svg>
              </a>
            </div>
          </div>
        </div>
        
        <div class="footer-bottom">
          <p class="copyright">© {{ currentYear }} Catphilmwa Enterprises. All rights reserved.</p>
          <div class="footer-links">
            <a href="#" class="footer-link">Terms</a>
            <span class="link-divider">•</span>
            <a href="#" class="footer-link">Privacy</a>
            <span class="link-divider">•</span>
            <a href="#" class="footer-link">Contact</a>
          </div>
        </div>
      </footer>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Current year for footer
const currentYear = computed(() => new Date().getFullYear())

// Countdown timer - 90 days from now
const launchDate = new Date()
launchDate.setDate(launchDate.getDate() + 90) // 90 days from today

const launchDateFormatted = computed(() => {
  return launchDate.toLocaleDateString('en-US', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
})

const days = ref('00')
const hours = ref('00')
const minutes = ref('00')
const seconds = ref('00')
const progress = ref(35) // Development progress at 35%

let timer = null

const updateCountdown = () => {
  const now = new Date()
  const distance = launchDate - now
  
  if (distance < 0) {
    days.value = '00'
    hours.value = '00'
    minutes.value = '00'
    seconds.value = '00'
    progress.value = 100
    clearInterval(timer)
    return
  }
  
  days.value = Math.floor(distance / (1000 * 60 * 60 * 24)).toString().padStart(2, '0')
  hours.value = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)).toString().padStart(2, '0')
  minutes.value = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60)).toString().padStart(2, '0')
  seconds.value = Math.floor((distance % (1000 * 60)) / 1000).toString().padStart(2, '0')
  
  // Update progress based on time elapsed (35% starting point)
  const totalDays = 90
  const daysElapsed = totalDays - parseInt(days.value)
  if (daysElapsed > 0) {
    progress.value = Math.min(100, 35 + Math.floor((daysElapsed / totalDays) * 65))
  }
}

// Subscription form
const name = ref('')
const email = ref('')
const agreed = ref(false)
const submitting = ref(false)
const successMessage = ref('')
const subscriberCount = ref(1247)

const handleSubscribe = async () => {
  if (!name.value.trim() || !email.value.trim() || !agreed.value) {
    return
  }
  
  submitting.value = true
  
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1500))
    
    subscriberCount.value++
    successMessage.value = `Thank you! We'll notify you at ${email.value} when we launch.`
    
    // Store in localStorage
    const subscribers = JSON.parse(localStorage.getItem('catphilmwaSubscribers') || '[]')
    subscribers.push({
      name: name.value,
      email: email.value,
      date: new Date().toISOString()
    })
    localStorage.setItem('catphilmwaSubscribers', JSON.stringify(subscribers))
    
    // Reset form
    name.value = ''
    email.value = ''
    agreed.value = false
    
  } catch (error) {
    successMessage.value = 'Something went wrong. Please try again.'
  } finally {
    submitting.value = false
  }
}

onMounted(() => {
  // Load subscriber count
  const subscribers = JSON.parse(localStorage.getItem('catphilmwaSubscribers') || '[]')
  subscriberCount.value = 1247 + subscribers.length
  
  updateCountdown()
  timer = setInterval(updateCountdown, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&family=Poppins:wght@400;500;600;700&family=Inter:wght@300;400;500;600&display=swap');

:root {
  --primary-dark: #0a1929;
  --primary-color: #1a365d;
  --accent-color: #d4af37;
  --accent-light: #e6c158;
  --text-color: #ffffff;
  --text-light: rgba(255, 255, 255, 0.85);
  --text-lighter: rgba(255, 255, 255, 0.6);
  --card-bg: rgba(255, 255, 255, 0.08);
  --card-border: rgba(255, 255, 255, 0.15);
  --shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
  --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: var(--text-color);
  overflow-x: hidden;
  background: #000000;
}

.coming-soon-container {
  min-height: 100vh;
  position: relative;
  overflow: hidden;
}

/* Moving Background Image - Professional Business/Modern Office */
.moving-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1920&q=80');
  background-size: cover;
  background-position: center;
  animation: backgroundMove 30s ease-in-out infinite;
  z-index: 1;
}

@keyframes backgroundMove {
  0% {
    transform: scale(1) translate(0, 0);
    filter: brightness(0.8);
  }
  25% {
    transform: scale(1.05) translate(-1%, 1%);
    filter: brightness(0.85);
  }
  50% {
    transform: scale(1.1) translate(0, 0);
    filter: brightness(0.9);
  }
  75% {
    transform: scale(1.05) translate(1%, -1%);
    filter: brightness(0.85);
  }
  100% {
    transform: scale(1) translate(0, 0);
    filter: brightness(0.8);
  }
}

/* Dark Overlay for readability */
.background-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    135deg,
    rgba(10, 25, 41, 0.85) 0%,
    rgba(26, 54, 93, 0.8) 50%,
    rgba(10, 25, 41, 0.85) 100%
  );
  z-index: 2;
}

.main-content {
  position: relative;
  z-index: 3;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding: 50px 40px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

/* Brand Header */
.brand-header {
  margin-bottom: 80px;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 30px;
  margin-bottom: 30px;
}

.logo-image {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, var(--accent-color), var(--accent-light));
  border-radius: 25px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  box-shadow: 0 10px 30px rgba(212, 175, 55, 0.4);
  animation: floatLogo 6s ease-in-out infinite;
  overflow: hidden;
  position: relative;
}

@keyframes floatLogo {
  0%, 100% { 
    transform: translateY(0) rotate(0deg); 
    box-shadow: 0 10px 30px rgba(212, 175, 55, 0.4);
  }
  50% { 
    transform: translateY(-15px) rotate(3deg); 
    box-shadow: 0 20px 40px rgba(212, 175, 55, 0.6);
  }
}

/* Custom CSS Chicken Logo - Clear chicken shape */
.chicken-logo {
  position: relative;
  width: 60px;
  height: 60px;
  animation: chickenMove 4s ease-in-out infinite;
}

@keyframes chickenMove {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-5px) rotate(2deg); }
}

.chicken-body {
  position: absolute;
  width: 50px;
  height: 35px;
  background: white;
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.chicken-head {
  position: absolute;
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  top: 10px;
  right: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.chicken-comb {
  position: absolute;
  width: 15px;
  height: 8px;
  background: #ff4757;
  border-radius: 50% 50% 0 0;
  top: 5px;
  right: 12px;
  clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 50% 70%, 0% 100%);
}

.chicken-beak {
  position: absolute;
  width: 8px;
  height: 5px;
  background: #ffa502;
  border-radius: 0 4px 4px 0;
  top: 18px;
  right: 5px;
  clip-path: polygon(0% 0%, 100% 50%, 0% 100%);
}

.chicken-tail {
  position: absolute;
  width: 20px;
  height: 15px;
  background: white;
  border-radius: 50% 0 0 50%;
  left: 5px;
  top: 22px;
  transform: rotate(-20deg);
  box-shadow: -2px 0 4px rgba(0, 0, 0, 0.2);
}

.chicken-leg {
  position: absolute;
  width: 4px;
  height: 15px;
  background: #ffa502;
  border-radius: 2px;
  bottom: 5px;
}

.leg-1 {
  left: 20px;
}

.leg-2 {
  right: 20px;
}

.logo-image:hover .chicken-logo {
  animation: chickenJump 0.5s ease;
}

@keyframes chickenJump {
  0% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
  100% { transform: translateY(0); }
}

.brand-text {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.brand-name {
  font-family: 'Poppins', sans-serif;
  font-size: 56px;
  font-weight: 700;
  letter-spacing: 3px;
  color: var(--text-color);
  text-transform: uppercase;
  margin: 0;
  line-height: 1;
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.5);
  position: relative;
  display: inline-block;
}

.brand-name::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  width: 100%;
  height: 4px;
  background: linear-gradient(90deg, var(--accent-color), transparent 70%);
  border-radius: 2px;
}

.brand-details {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-top: 10px;
}

.brand-establishment {
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: var(--accent-light);
  letter-spacing: 2px;
  text-transform: uppercase;
  background: rgba(212, 175, 55, 0.15);
  padding: 6px 12px;
  border-radius: 20px;
  border: 1px solid rgba(212, 175, 55, 0.3);
}

.brand-tagline {
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-light);
  letter-spacing: 1px;
}

.header-contact {
  display: flex;
  gap: 40px;
  flex-wrap: wrap;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 15px;
  color: var(--text-light);
  font-weight: 500;
  background: rgba(255, 255, 255, 0.05);
  padding: 10px 20px;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: var(--transition);
}

.contact-item:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: var(--accent-color);
  transform: translateY(-2px);
}

.contact-icon {
  color: var(--accent-color);
  flex-shrink: 0;
}

/* Hero Section */
.hero-section {
  text-align: center;
  margin-bottom: 80px;
}

.coming-soon-badge {
  display: inline-flex;
  align-items: center;
  gap: 20px;
  background: var(--card-bg);
  backdrop-filter: blur(20px);
  padding: 18px 40px;
  border-radius: 50px;
  border: 1px solid var(--card-border);
  margin-bottom: 60px;
  position: relative;
  overflow: hidden;
  animation: badgeGlow 3s ease-in-out infinite;
}

@keyframes badgeGlow {
  0%, 100% {
    box-shadow: 0 0 20px rgba(212, 175, 55, 0.2);
  }
  50% {
    box-shadow: 0 0 30px rgba(212, 175, 55, 0.4);
  }
}

.coming-soon-badge::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  animation: shine 3s infinite;
}

@keyframes shine {
  0% { left: -100%; }
  100% { left: 100%; }
}

.badge-pulse {
  width: 10px;
  height: 10px;
  background: var(--accent-color);
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.2); }
}

.badge-text {
  font-family: 'Montserrat', sans-serif;
  font-size: 16px;
  font-weight: 700;
  color: var(--accent-light);
  letter-spacing: 4px;
  text-transform: uppercase;
}

.hero-title {
  font-family: 'Montserrat', sans-serif;
  font-size: 68px;
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 30px;
  letter-spacing: -0.5px;
  text-shadow: 3px 3px 10px rgba(0, 0, 0, 0.5);
}

.title-highlight {
  color: var(--accent-light);
  position: relative;
  display: inline-block;
}

.title-highlight::after {
  content: '';
  position: absolute;
  bottom: 5px;
  left: 0;
  width: 100%;
  height: 8px;
  background: rgba(212, 175, 55, 0.25);
  z-index: -1;
  border-radius: 4px;
}

.hero-subtitle {
  font-size: 20px;
  line-height: 1.6;
  color: var(--text-light);
  max-width: 700px;
  margin: 0 auto 60px;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
}

.launch-section {
  max-width: 800px;
  margin: 0 auto;
}

.launch-header {
  margin-bottom: 40px;
}

.launch-header h2 {
  font-family: 'Montserrat', sans-serif;
  font-size: 36px;
  font-weight: 600;
  margin-bottom: 12px;
  color: var(--text-color);
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
}

.launch-date {
  font-size: 18px;
  color: var(--text-light);
  font-weight: 500;
}

.countdown-display {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-bottom: 50px;
  flex-wrap: wrap;
}

.time-block {
  background: var(--card-bg);
  backdrop-filter: blur(20px);
  padding: 30px 25px;
  border-radius: 20px;
  border: 1px solid var(--card-border);
  min-width: 130px;
  text-align: center;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.time-block::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-light));
}

.time-block:hover {
  transform: translateY(-10px);
  border-color: var(--accent-color);
  box-shadow: var(--shadow);
}

.time-number {
  font-family: 'Montserrat', sans-serif;
  font-size: 60px;
  font-weight: 700;
  color: var(--text-color);
  margin-bottom: 10px;
  line-height: 1;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
}

.time-label {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 2px;
}

.time-colon {
  font-size: 48px;
  font-weight: 300;
  color: var(--accent-color);
  margin-bottom: 30px;
  text-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
}

.development-status {
  background: var(--card-bg);
  backdrop-filter: blur(20px);
  padding: 40px;
  border-radius: 24px;
  border: 1px solid var(--card-border);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.status-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 25px;
  font-size: 16px;
  font-weight: 600;
  color: var(--text-color);
}

.status-percent {
  color: var(--accent-light);
  font-family: 'Montserrat', sans-serif;
  font-size: 18px;
}

.progress-container {
  width: 100%;
  height: 8px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  margin-bottom: 40px;
  overflow: hidden;
  position: relative;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, var(--accent-color), var(--accent-light));
  border-radius: 4px;
  transition: width 1.5s ease;
  position: relative;
}

.progress-bar::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  animation: progressShine 2s infinite;
}

@keyframes progressShine {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

.status-info {
  display: flex;
  justify-content: space-between;
  position: relative;
}

.status-info::before {
  content: '';
  position: absolute;
  top: -25px;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, 
    var(--accent-color) 0%, 
    var(--accent-color) 20%,
    rgba(255, 255, 255, 0.1) 20%,
    rgba(255, 255, 255, 0.1) 40%,
    rgba(255, 255, 255, 0.1) 40%,
    rgba(255, 255, 255, 0.1) 60%,
    rgba(255, 255, 255, 0.1) 60%,
    rgba(255, 255, 255, 0.1) 80%,
    rgba(255, 255, 255, 0.1) 80%,
    rgba(255, 255, 255, 0.1) 100%
  );
}

.status-phase {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  position: relative;
  padding-top: 25px;
  transition: var(--transition);
}

.status-phase.active {
  color: var(--accent-light);
}

.status-phase.active .phase-dot {
  background: var(--accent-color);
  box-shadow: 0 0 15px rgba(212, 175, 55, 0.5);
  transform: scale(1.2);
}

.phase-dot {
  width: 12px;
  height: 12px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  transition: var(--transition);
  position: absolute;
  top: -6px;
}

.status-phase span {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 1px;
  transition: var(--transition);
}

.status-phase.active span {
  color: var(--accent-light);
}

/* Subscription Section */
.subscription-section {
  max-width: 700px;
  margin: 0 auto 80px;
}

.subscription-wrapper {
  background: var(--card-bg);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  border: 1px solid var(--card-border);
  overflow: hidden;
  box-shadow: var(--shadow);
}

.subscription-content {
  padding: 50px;
}

.subscription-header {
  text-align: center;
  margin-bottom: 40px;
}

.subscription-header h3 {
  font-family: 'Montserrat', sans-serif;
  font-size: 32px;
  font-weight: 600;
  margin-bottom: 12px;
  color: var(--text-color);
}

.subscription-header p {
  font-size: 16px;
  color: var(--text-light);
}

.subscription-form {
  margin-bottom: 30px;
}

.form-inputs {
  display: grid;
  grid-template-columns: 1fr 1fr auto;
  gap: 15px;
  margin-bottom: 25px;
}

@media (max-width: 768px) {
  .form-inputs {
    grid-template-columns: 1fr;
  }
}

.input-field {
  position: relative;
}

.input-icon {
  position: absolute;
  left: 18px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-light);
  display: flex;
  align-items: center;
  justify-content: center;
}

.input-field input {
  width: 100%;
  padding: 18px 18px 18px 50px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--card-border);
  border-radius: 12px;
  color: var(--text-color);
  font-size: 16px;
  font-family: 'Inter', sans-serif;
  transition: var(--transition);
}

.input-field input:focus {
  outline: none;
  border-color: var(--accent-color);
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.1);
}

.input-field input::placeholder {
  color: var(--text-lighter);
}

.subscribe-button {
  padding: 0 36px;
  background: linear-gradient(135deg, var(--accent-color), var(--accent-light));
  color: var(--primary-dark);
  border: none;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 600;
  font-family: 'Inter', sans-serif;
  cursor: pointer;
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  white-space: nowrap;
  min-height: 56px;
}

.subscribe-button:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(212, 175, 55, 0.4);
}

.subscribe-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.submitting-state {
  display: flex;
  align-items: center;
  gap: 12px;
}

.loading-spinner {
  width: 20px;
  height: 20px;
  border: 2px solid var(--primary-dark);
  border-top-color: transparent;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.form-notice {
  text-align: center;
}

.notice-label {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  font-size: 14px;
  color: var(--text-light);
  line-height: 1.5;
}

.notice-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  accent-color: var(--accent-color);
  flex-shrink: 0;
}

.notice-link {
  color: var(--accent-light);
  text-decoration: none;
  font-weight: 500;
}

.notice-link:hover {
  text-decoration: underline;
}

.success-notification {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 25px;
  background: rgba(46, 204, 113, 0.1);
  border: 1px solid rgba(46, 204, 113, 0.3);
  border-radius: 16px;
  margin-bottom: 25px;
  animation: slideIn 0.4s ease;
}

@keyframes slideIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.success-icon {
  color: #2ecc71;
  flex-shrink: 0;
}

.success-details h4 {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-color);
  margin-bottom: 5px;
}

.success-details p {
  font-size: 14px;
  color: var(--text-light);
}

.subscription-stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  border: 1px solid var(--card-border);
}

.stats-icon {
  color: var(--accent-color);
  display: flex;
  align-items: center;
  justify-content: center;
}

.stats-text {
  font-size: 14px;
  color: var(--text-light);
  font-weight: 500;
}

/* Footer */
.site-footer {
  margin-top: auto;
}

.footer-wrapper {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
  flex-wrap: wrap;
  gap: 40px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 20px;
}

.footer-logo {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, var(--accent-color), var(--accent-light));
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.mini-chicken {
  position: relative;
  width: 30px;
  height: 30px;
}

.mini-chicken::before {
  content: '';
  position: absolute;
  width: 20px;
  height: 15px;
  background: white;
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.mini-chicken::after {
  content: '';
  position: absolute;
  width: 8px;
  height: 8px;
  background: white;
  border-radius: 50%;
  top: 5px;
  right: 5px;
}

.footer-info h4 {
  font-family: 'Poppins', sans-serif;
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 6px;
  color: var(--text-color);
}

.footer-info p {
  font-size: 14px;
  color: var(--text-light);
}

.footer-contact {
  text-align: right;
}

.contact-details p {
  font-size: 14px;
  color: var(--text-light);
  margin-bottom: 6px;
  font-weight: 500;
}

.contact-email {
  color: var(--accent-light);
  font-weight: 600;
}

.footer-social {
  display: flex;
  gap: 15px;
  margin-top: 20px;
  justify-content: flex-end;
}

.social-button {
  width: 44px;
  height: 44px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-light);
  text-decoration: none;
  transition: var(--transition);
}

.social-button:hover {
  background: var(--accent-color);
  color: var(--primary-dark);
  transform: translateY(-3px);
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.copyright {
  font-size: 14px;
  color: var(--text-light);
}

.footer-links {
  display: flex;
  align-items: center;
  gap: 15px;
}

.footer-link {
  font-size: 14px;
  color: var(--text-light);
  text-decoration: none;
  transition: var(--transition);
}

.footer-link:hover {
  color: var(--accent-light);
}

.link-divider {
  color: var(--text-lighter);
  font-size: 12px;
}

/* Responsive Design */
@media (max-width: 1100px) {
  .hero-title {
    font-size: 56px;
  }
  
  .time-block {
    min-width: 110px;
    padding: 25px 20px;
  }
  
  .time-number {
    font-size: 48px;
  }
}

@media (max-width: 900px) {
  .main-content {
    padding: 40px 30px;
  }
  
  .brand-name {
    font-size: 44px;
  }
  
  .hero-title {
    font-size: 48px;
  }
  
  .hero-subtitle {
    font-size: 18px;
  }
  
  .countdown-display {
    gap: 15px;
  }
  
  .time-block {
    min-width: 100px;
    padding: 20px 15px;
  }
  
  .time-number {
    font-size: 40px;
  }
  
  .time-colon {
    font-size: 36px;
  }
  
  .subscription-content {
    padding: 40px 30px;
  }
}

@media (max-width: 768px) {
  .logo-container {
    flex-direction: column;
    text-align: center;
    gap: 25px;
  }
  
  .brand-text {
    align-items: center;
    text-align: center;
  }
  
  .brand-details {
    flex-direction: column;
    gap: 10px;
  }
  
  .brand-name {
    font-size: 36px;
  }
  
  .header-contact {
    justify-content: center;
  }
  
  .hero-title {
    font-size: 36px;
  }
  
  .hero-subtitle {
    font-size: 16px;
    margin-bottom: 40px;
  }
  
  .coming-soon-badge {
    padding: 15px 30px;
    margin-bottom: 40px;
  }
  
  .launch-header h2 {
    font-size: 28px;
  }
  
  .time-colon {
    display: none;
  }
  
  .countdown-display {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
  }
  
  .time-block {
    min-width: auto;
  }
  
  .status-info {
    flex-wrap: wrap;
    justify-content: center;
    gap: 25px;
  }
  
  .status-phase {
    min-width: 80px;
  }
  
  .footer-wrapper {
    flex-direction: column;
    text-align: center;
  }
  
  .footer-brand, .footer-contact {
    width: 100%;
    justify-content: center;
    text-align: center;
  }
  
  .footer-social {
    justify-content: center;
  }
  
  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}

@media (max-width: 480px) {
  .main-content {
    padding: 30px 20px;
  }
  
  .brand-name {
    font-size: 32px;
    letter-spacing: 2px;
  }
  
  .hero-title {
    font-size: 32px;
  }
  
  .time-number {
    font-size: 36px;
  }
  
  .subscription-content {
    padding: 30px 20px;
  }
  
  .subscription-header h3 {
    font-size: 28px;
  }
}
</style>