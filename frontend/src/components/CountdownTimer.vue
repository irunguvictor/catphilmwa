<template>
  <section class="countdown-section">
    <div class="countdown-container">
      <div class="countdown-header">
        <h2>Launch Timeline</h2>
        <p>We're on track to launch in:</p>
      </div>
      
      <div class="countdown-display">
        <div v-for="(unit, index) in timeUnits" :key="index" class="time-unit">
          <div class="time-value">{{ unit.value.toString().padStart(2, '0') }}</div>
          <div class="time-label">{{ unit.label }}</div>
        </div>
      </div>
      
      <div class="launch-details">
        <div class="detail-card">
          <i class="fas fa-calendar-check"></i>
          <div>
            <h4>Launch Date</h4>
            <p>{{ formattedLaunchDate }}</p>
          </div>
        </div>
        
        <div class="progress-section">
          <div class="progress-header">
            <span>Development Progress</span>
            <span>{{ developmentProgress }}%</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: developmentProgress + '%' }"></div>
          </div>
          <div class="progress-stages">
            <div class="stage" :class="{ active: developmentProgress >= 25 }">
              <div class="stage-dot"></div>
              <span class="stage-label">Planning</span>
            </div>
            <div class="stage" :class="{ active: developmentProgress >= 50 }">
              <div class="stage-dot"></div>
              <span class="stage-label">Development</span>
            </div>
            <div class="stage" :class="{ active: developmentProgress >= 75 }">
              <div class="stage-dot"></div>
              <span class="stage-label">Testing</span>
            </div>
            <div class="stage" :class="{ active: developmentProgress >= 100 }">
              <div class="stage-dot"></div>
              <span class="stage-label">Launch</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  targetDate: {
    type: Date,
    required: true
  }
})

const timeLeft = ref({
  days: 0,
  hours: 0,
  minutes: 0,
  seconds: 0
})

const developmentProgress = ref(75) // Realistic progress value

let countdownInterval = null

const calculateTimeLeft = () => {
  const now = new Date().getTime()
  const target = new Date(props.targetDate).getTime()
  const difference = target - now

  if (difference > 0) {
    timeLeft.value = {
      days: Math.floor(difference / (1000 * 60 * 60 * 24)),
      hours: Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)),
      minutes: Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60)),
      seconds: Math.floor((difference % (1000 * 60)) / 1000)
    }
    
    // Update progress based on time (optional logic)
    const totalDays = 90; // 3 months total
    const daysPassed = totalDays - timeLeft.value.days;
    if (daysPassed > 0) {
      developmentProgress.value = Math.min(100, Math.floor((daysPassed / totalDays) * 100));
    }
    
  } else {
    timeLeft.value = { days: 0, hours: 0, minutes: 0, seconds: 0 }
    developmentProgress.value = 100
    clearInterval(countdownInterval)
  }
}

const timeUnits = computed(() => [
  { label: 'Days', value: timeLeft.value.days },
  { label: 'Hours', value: timeLeft.value.hours },
  { label: 'Minutes', value: timeLeft.value.minutes },
  { label: 'Seconds', value: timeLeft.value.seconds }
])

const formattedLaunchDate = computed(() => {
  return props.targetDate.toLocaleDateString('en-US', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
})

onMounted(() => {
  calculateTimeLeft()
  countdownInterval = setInterval(calculateTimeLeft, 1000)
})

onUnmounted(() => {
  if (countdownInterval) {
    clearInterval(countdownInterval)
  }
})
</script>

<style scoped>
.countdown-section {
  padding: 64px 0;
}

.countdown-container {
  max-width: 800px;
  margin: 0 auto;
}

.countdown-header {
  text-align: center;
  margin-bottom: 48px;
}

.countdown-header h2 {
  font-size: 32px;
  font-weight: 600;
  margin-bottom: 12px;
  color: var(--text-color);
}

.countdown-header p {
  font-size: 18px;
  color: var(--text-light);
}

.countdown-display {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 48px;
  flex-wrap: wrap;
}

.time-unit {
  text-align: center;
  min-width: 100px;
  padding: 24px 16px;
  background: white;
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow);
}

.time-value {
  font-size: 36px;
  font-weight: 700;
  color: var(--primary-color);
  margin-bottom: 8px;
  font-feature-settings: "tnum";
  font-variant-numeric: tabular-nums;
}

.time-label {
  font-size: 14px;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 1px;
  font-weight: 500;
}

.launch-details {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 32px;
  background: white;
  padding: 32px;
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow);
}

@media (max-width: 768px) {
  .launch-details {
    grid-template-columns: 1fr;
  }
}

.detail-card {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 20px;
  background: var(--background-light);
  border-radius: var(--radius);
}

.detail-card i {
  font-size: 24px;
  color: var(--primary-color);
  margin-top: 4px;
}

.detail-card h4 {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-light);
  margin-bottom: 4px;
}

.detail-card p {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-color);
}

.progress-section {
  padding: 8px 0;
}

.progress-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-color);
}

.progress-bar {
  width: 100%;
  height: 8px;
  background: var(--border-color);
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 24px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--primary-color), var(--primary-light));
  border-radius: 4px;
  transition: width 1s ease;
}

.progress-stages {
  display: flex;
  justify-content: space-between;
  position: relative;
}

.progress-stages::before {
  content: '';
  position: absolute;
  top: 6px;
  left: 10%;
  right: 10%;
  height: 2px;
  background: var(--border-color);
  z-index: 1;
}

.stage {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  z-index: 2;
  flex: 1;
}

.stage-dot {
  width: 14px;
  height: 14px;
  background: var(--border-color);
  border-radius: 50%;
  margin-bottom: 8px;
  transition: all 0.3s ease;
}

.stage.active .stage-dot {
  background: var(--primary-color);
  transform: scale(1.2);
  box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.1);
}

.stage-label {
  font-size: 12px;
  font-weight: 500;
  color: var(--text-light);
  text-align: center;
}

.stage.active .stage-label {
  color: var(--primary-color);
  font-weight: 600;
}

@media (max-width: 640px) {
  .countdown-display {
    gap: 12px;
  }
  
  .time-unit {
    min-width: 80px;
    padding: 20px 12px;
  }
  
  .time-value {
    font-size: 28px;
  }
  
  .stage-label {
    font-size: 11px;
  }
}
</style>