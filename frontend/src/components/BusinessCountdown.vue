<template>
  <div class="business-countdown">
    <div class="countdown-header">
      <h2><i class="fas fa-calendar-alt"></i> Website Launch Countdown</h2>
      <p>We're building our online presence to serve you better</p>
    </div>
    
    <div class="countdown-display">
      <div class="time-unit">
        <div class="time-value">{{ days }}</div>
        <div class="time-label">Days</div>
      </div>
      <div class="separator">:</div>
      <div class="time-unit">
        <div class="time-value">{{ hours }}</div>
        <div class="time-label">Hours</div>
      </div>
      <div class="separator">:</div>
      <div class="time-unit">
        <div class="time-value">{{ minutes }}</div>
        <div class="time-label">Minutes</div>
      </div>
      <div class="separator">:</div>
      <div class="time-unit">
        <div class="time-value">{{ seconds }}</div>
        <div class="time-label">Seconds</div>
      </div>
    </div>
    
    <div class="launch-progress">
      <div class="progress-header">
        <span>Website Development Progress</span>
        <span>{{ progress }}%</span>
      </div>
      <div class="progress-bar">
        <div class="progress-fill" :style="{ width: progress + '%' }"></div>
      </div>
      <div class="progress-stages">
        <div class="stage" :class="{ active: progress >= 25 }">
          <div class="stage-icon"><i class="fas fa-pen-nib"></i></div>
          <span>Design</span>
        </div>
        <div class="stage" :class="{ active: progress >= 50 }">
          <div class="stage-icon"><i class="fas fa-code"></i></div>
          <span>Development</span>
        </div>
        <div class="stage" :class="{ active: progress >= 75 }">
          <div class="stage-icon"><i class="fas fa-vial"></i></div>
          <span>Testing</span>
        </div>
        <div class="stage" :class="{ active: progress >= 100 }">
          <div class="stage-icon"><i class="fas fa-rocket"></i></div>
          <span>Launch</span>
        </div>
      </div>
    </div>
    
    <div class="launch-features">
      <h3>What to Expect:</h3>
      <div class="features-grid">
        <div class="feature">
          <i class="fas fa-shopping-cart"></i>
          <h4>Online Ordering</h4>
          <p>Order fresh eggs and poultry products online</p>
        </div>
        <div class="feature">
          <i class="fas fa-calendar-check"></i>
          <h4>Farm Tours</h4>
          <p>Book visits to see our operations</p>
        </div>
        <div class="feature">
          <i class="fas fa-book"></i>
          <h4>Resources</h4>
          <p>Poultry farming guides and tips</p>
        </div>
        <div class="feature">
          <i class="fas fa-headset"></i>
          <h4>Support</h4>
          <p>Expert advice and consultation</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const launchDate = new Date()
launchDate.setDate(launchDate.getDate() + 45) // Launch in 45 days

const days = ref('00')
const hours = ref('00')
const minutes = ref('00')
const seconds = ref('00')
const progress = ref(65) // Development progress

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
    return
  }
  
  days.value = Math.floor(distance / (1000 * 60 * 60 * 24)).toString().padStart(2, '0')
  hours.value = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)).toString().padStart(2, '0')
  minutes.value = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60)).toString().padStart(2, '0')
  seconds.value = Math.floor((distance % (1000 * 60)) / 1000).toString().padStart(2, '0')
  
  // Update progress based on time elapsed
  const totalDays = 45
  const daysElapsed = totalDays - parseInt(days.value)
  if (daysElapsed > 0) {
    progress.value = Math.min(100, 65 + Math.floor((daysElapsed / totalDays) * 35))
  }
}

onMounted(() => {
  updateCountdown()
  timer = setInterval(updateCountdown, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<style scoped>
.business-countdown {
  background: var(--card-bg);
  backdrop-filter: blur(10px);
  border-radius: var(--border-radius);
  padding: 40px;
  box-shadow: var(--card-shadow);
  border: 2px solid rgba(46, 125, 50, 0.1);
}

.countdown-header {
  text-align: center;
  margin-bottom: 40px;
}

.countdown-header h2 {
  font-family: 'Roboto Slab', serif;
  font-size: 28px;
  color: var(--text-color);
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.countdown-header h2 i {
  color: var(--primary-color);
}

.countdown-header p {
  font-size: 16px;
  color: var(--text-light);
}

.countdown-display {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.time-unit {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  padding: 25px 15px;
  border-radius: var(--border-radius);
  text-align: center;
  min-width: 100px;
  box-shadow: 0 10px 20px rgba(46, 125, 50, 0.3);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.time-value {
  font-size: 42px;
  font-weight: 700;
  font-family: 'Roboto Slab', monospace;
  margin-bottom: 5px;
}

.time-label {
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 2px;
  opacity: 0.9;
}

.separator {
  font-size: 36px;
  font-weight: 700;
  color: var(--primary-color);
  margin: 0 5px;
}

.launch-progress {
  background: white;
  padding: 30px;
  border-radius: var(--border-radius);
  margin-bottom: 40px;
  border: 1px solid rgba(0, 0, 0, 0.1);
}

.progress-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
  font-weight: 600;
  color: var(--text-color);
}

.progress-bar {
  width: 100%;
  height: 10px;
  background: #e0e0e0;
  border-radius: 5px;
  overflow: hidden;
  margin-bottom: 30px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--primary-color), var(--accent-color));
  border-radius: 5px;
  transition: width 1s ease;
  position: relative;
}

.progress-fill::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, 
    transparent, 
    rgba(255, 255, 255, 0.4), 
    transparent);
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

.progress-stages {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.stage {
  text-align: center;
  opacity: 0.5;
  transition: var(--transition);
}

.stage.active {
  opacity: 1;
}

.stage.active .stage-icon {
  background: var(--primary-color);
  color: white;
  transform: scale(1.1);
}

.stage-icon {
  width: 50px;
  height: 50px;
  background: #f5f5f5;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 10px;
  transition: var(--transition);
}

.stage-icon i {
  font-size: 20px;
  color: var(--text-light);
}

.stage.active .stage-icon i {
  color: white;
}

.stage span {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.stage.active span {
  color: var(--primary-color);
}

.launch-features {
  padding-top: 30px;
  border-top: 1px solid rgba(0, 0, 0, 0.1);
}

.launch-features h3 {
  font-family: 'Roboto Slab', serif;
  font-size: 24px;
  color: var(--text-color);
  margin-bottom: 30px;
  text-align: center;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 25px;
}

.feature {
  text-align: center;
  padding: 25px;
  background: white;
  border-radius: 12px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  transition: var(--transition);
}

.feature:hover {
  transform: translateY(-5px);
  border-color: var(--primary-color);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.feature i {
  font-size: 32px;
  color: var(--primary-color);
  margin-bottom: 15px;
}

.feature h4 {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-color);
  margin-bottom: 10px;
}

.feature p {
  font-size: 13px;
  color: var(--text-light);
  line-height: 1.5;
}

@media (max-width: 768px) {
  .countdown-display {
    gap: 10px;
  }
  
  .time-unit {
    min-width: 80px;
    padding: 20px 10px;
  }
  
  .time-value {
    font-size: 32px;
  }
  
  .progress-stages {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .features-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .business-countdown {
    padding: 30px 20px;
  }
  
  .countdown-header h2 {
    font-size: 24px;
  }
  
  .time-unit {
    min-width: 70px;
  }
  
  .time-value {
    font-size: 28px;
  }
  
  .features-grid {
    grid-template-columns: 1fr;
  }
}
</style>