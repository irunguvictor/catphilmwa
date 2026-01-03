<template>
  <div class="analog-clock-container">
    <div class="clock-header">
      <i class="fas fa-clock"></i>
      <h2>Farm Operations Clock</h2>
      <p>Current Local Time</p>
    </div>
    
    <div class="clock-wrapper">
      <div class="clock-face" :style="{ transform: `rotate(${rotateClock}deg)` }">
        <!-- Clock face -->
        <div class="clock-center"></div>
        
        <!-- Hour marks -->
        <div v-for="n in 12" :key="n" class="hour-mark" :style="{ transform: `rotate(${n * 30}deg)` }">
          <span class="hour-number" :style="{ transform: `rotate(${-n * 30}deg)` }">{{ n }}</span>
        </div>
        
        <!-- Minute marks -->
        <div v-for="n in 60" :key="'minute-' + n" 
             class="minute-mark" 
             :style="{ transform: `rotate(${n * 6}deg)` }">
        </div>
        
        <!-- Clock hands -->
        <div class="hand hour-hand" :style="{ transform: `rotate(${hourAngle}deg)` }"></div>
        <div class="hand minute-hand" :style="{ transform: `rotate(${minuteAngle}deg)` }"></div>
        <div class="hand second-hand" :style="{ transform: `rotate(${secondAngle}deg)` }"></div>
        
        <!-- Farm icons on clock -->
        <div class="clock-icon egg-icon" :style="{ transform: `rotate(${eggRotation}deg)` }">
          <i class="fas fa-egg"></i>
        </div>
        <div class="clock-icon chicken-icon" :style="{ transform: `rotate(${chickenRotation}deg)` }">
          <i class="fas fa-kiwi-bird"></i>
        </div>
      </div>
      
      <!-- Digital time display -->
      <div class="digital-time">
        <div class="time-display">
          <span class="time-part hours">{{ formattedHours }}</span>
          <span class="time-separator">:</span>
          <span class="time-part minutes">{{ formattedMinutes }}</span>
          <span class="time-separator">:</span>
          <span class="time-part seconds">{{ formattedSeconds }}</span>
        </div>
        <div class="date-display">
          {{ currentDate }}
        </div>
        <div class="farm-schedule">
          <div class="schedule-item">
            <i class="fas fa-sun"></i>
            <span>Feeding Time: 6:00 AM</span>
          </div>
          <div class="schedule-item">
            <i class="fas fa-egg"></i>
            <span>Egg Collection: 9:00 AM</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const currentTime = ref(new Date())
const rotateClock = ref(0)
const eggRotation = ref(0)
const chickenRotation = ref(180)

let timer = null

const updateTime = () => {
  currentTime.value = new Date()
  rotateClock.value = (rotateClock.value + 0.1) % 360
  eggRotation.value = (eggRotation.value + 0.5) % 360
  chickenRotation.value = (chickenRotation.value + 0.3) % 360
}

const hours = computed(() => currentTime.value.getHours() % 12)
const minutes = computed(() => currentTime.value.getMinutes())
const seconds = computed(() => currentTime.value.getSeconds())

const formattedHours = computed(() => hours.value.toString().padStart(2, '0'))
const formattedMinutes = computed(() => minutes.value.toString().padStart(2, '0'))
const formattedSeconds = computed(() => seconds.value.toString().padStart(2, '0'))

const hourAngle = computed(() => {
  return (hours.value * 30) + (minutes.value * 0.5)
})

const minuteAngle = computed(() => {
  return (minutes.value * 6) + (seconds.value * 0.1)
})

const secondAngle = computed(() => {
  return seconds.value * 6
})

const currentDate = computed(() => {
  return currentTime.value.toLocaleDateString('en-US', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
})

onMounted(() => {
  timer = setInterval(updateTime, 1000)
  updateTime()
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<style scoped>
.analog-clock-container {
  background: var(--card-bg);
  backdrop-filter: blur(10px);
  border-radius: var(--border-radius);
  padding: 40px;
  box-shadow: var(--card-shadow);
  border: 2px solid rgba(46, 125, 50, 0.1);
}

.clock-header {
  text-align: center;
  margin-bottom: 40px;
}

.clock-header i {
  font-size: 32px;
  color: var(--primary-color);
  margin-bottom: 15px;
}

.clock-header h2 {
  font-family: 'Roboto Slab', serif;
  font-size: 28px;
  color: var(--text-color);
  margin-bottom: 8px;
}

.clock-header p {
  color: var(--text-light);
  font-size: 16px;
}

.clock-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 40px;
}

.clock-face {
  position: relative;
  width: 300px;
  height: 300px;
  border: 8px solid var(--primary-color);
  border-radius: 50%;
  background: linear-gradient(135deg, #f9f9f9, #ffffff);
  box-shadow: 
    inset 0 0 20px rgba(0, 0, 0, 0.1),
    0 10px 30px rgba(0, 0, 0, 0.2);
  transition: transform 0.3s ease;
}

.clock-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 20px;
  background: var(--accent-color);
  border-radius: 50%;
  z-index: 10;
  border: 3px solid white;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
}

.hour-mark {
  position: absolute;
  top: 0;
  left: 50%;
  width: 4px;
  height: 20px;
  background: var(--primary-dark);
  transform-origin: bottom center;
}

.hour-number {
  position: absolute;
  top: 30px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 20px;
  font-weight: 600;
  color: var(--primary-dark);
  font-family: 'Roboto Slab', serif;
}

.minute-mark {
  position: absolute;
  top: 0;
  left: 50%;
  width: 2px;
  height: 10px;
  background: var(--text-light);
  opacity: 0.3;
  transform-origin: bottom center;
}

.hand {
  position: absolute;
  bottom: 50%;
  left: 50%;
  transform-origin: bottom center;
  border-radius: 10px;
  transform: translateX(-50%);
}

.hour-hand {
  width: 8px;
  height: 80px;
  background: var(--primary-dark);
  z-index: 3;
}

.minute-hand {
  width: 6px;
  height: 110px;
  background: var(--primary-color);
  z-index: 2;
}

.second-hand {
  width: 2px;
  height: 130px;
  background: var(--accent-color);
  z-index: 1;
}

.clock-icon {
  position: absolute;
  top: -20px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 40px;
  background: var(--accent-light);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  color: white;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

.chicken-icon {
  top: auto;
  bottom: -20px;
  background: var(--primary-light);
}

.digital-time {
  text-align: center;
  background: rgba(255, 255, 255, 0.9);
  padding: 30px;
  border-radius: var(--border-radius);
  border: 2px solid rgba(46, 125, 50, 0.2);
  width: 100%;
  max-width: 400px;
}

.time-display {
  font-family: 'Roboto Slab', monospace;
  font-size: 48px;
  font-weight: 700;
  color: var(--primary-dark);
  margin-bottom: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 5px;
}

.time-part {
  padding: 0 5px;
  min-width: 60px;
  text-align: center;
}

.time-separator {
  color: var(--accent-color);
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.date-display {
  font-size: 18px;
  color: var(--text-light);
  margin-bottom: 30px;
  font-weight: 500;
}

.farm-schedule {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 20px;
}

.schedule-item {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  padding: 12px 20px;
  background: linear-gradient(135deg, rgba(46, 125, 50, 0.1), rgba(255, 152, 0, 0.1));
  border-radius: 10px;
  border-left: 4px solid var(--accent-color);
}

.schedule-item i {
  color: var(--primary-color);
  font-size: 18px;
}

.schedule-item span {
  color: var(--text-color);
  font-weight: 500;
}

@media (max-width: 768px) {
  .clock-face {
    width: 250px;
    height: 250px;
  }
  
  .time-display {
    font-size: 36px;
  }
  
  .hour-hand {
    height: 60px;
  }
  
  .minute-hand {
    height: 85px;
  }
  
  .second-hand {
    height: 100px;
  }
}

@media (max-width: 480px) {
  .analog-clock-container {
    padding: 30px 20px;
  }
  
  .clock-face {
    width: 200px;
    height: 200px;
  }
  
  .time-display {
    font-size: 28px;
  }
  
  .date-display {
    font-size: 16px;
  }
}
</style>