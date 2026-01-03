<template>
  <section class="hero-section">
    <div class="hero-content">
      <div class="launch-badge">
        <span class="badge-icon"><i class="fas fa-egg"></i></span>
        <span class="badge-text">Farm Fresh Coming Soon</span>
      </div>
      
      <h1 class="hero-title">
        Fresh from Our Farm<br>
        <span class="highlight">To Your Table</span>
      </h1>
      
      <p class="hero-description">
        Catphilmwa Poultry is launching our online platform to bring you the freshest 
        layer chicken products directly from our farm. Experience farm-fresh eggs and 
        quality poultry like never before.
      </p>
      
      <div class="hero-stats">
        <div class="stat">
          <div class="stat-value">5,000+</div>
          <div class="stat-label">Healthy Layers</div>
        </div>
        <div class="stat">
          <div class="stat-value">Daily</div>
          <div class="stat-label">Egg Collection</div>
        </div>
        <div class="stat">
          <div class="stat-value">100%</div>
          <div class="stat-label">Natural Feed</div>
        </div>
      </div>
    </div>
    
    <div class="hero-image">
      <div class="image-frame">
        <div class="placeholder-image">
          <i class="fas fa-egg"></i>
          <p>Fresh Farm Eggs</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// Component logic
</script>

<style scoped>
.hero-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
  padding: 40px 0;
  max-width: 1200px;
  margin: 0 auto;
}

.hero-content {
  text-align: left;
}

.launch-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: linear-gradient(135deg, var(--accent-color), var(--accent-light));
  color: white;
  padding: 10px 20px;
  border-radius: 50px;
  font-weight: 600;
  margin-bottom: 30px;
  box-shadow: 0 4px 15px rgba(255, 152, 0, 0.3);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.badge-icon i {
  font-size: 18px;
}

.hero-title {
  font-family: 'Roboto Slab', serif;
  font-size: 48px;
  font-weight: 600;
  line-height: 1.2;
  margin-bottom: 24px;
  color: var(--text-color);
}

.highlight {
  color: var(--primary-color);
  position: relative;
  display: inline-block;
}

.highlight::after {
  content: '';
  position: absolute;
  bottom: 5px;
  left: 0;
  width: 100%;
  height: 10px;
  background-color: rgba(255, 152, 0, 0.2);
  z-index: -1;
  border-radius: 5px;
}

.hero-description {
  font-size: 18px;
  color: var(--text-light);
  line-height: 1.7;
  margin-bottom: 40px;
  max-width: 500px;
}

.hero-stats {
  display: flex;
  gap: 40px;
  margin-top: 40px;
}

.stat {
  text-align: center;
  flex: 1;
}

.stat-value {
  font-size: 32px;
  font-weight: 700;
  color: var(--primary-color);
  margin-bottom: 8px;
}

.stat-label {
  font-size: 14px;
  color: var(--text-light);
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.hero-image {
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-frame {
  width: 400px;
  height: 400px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-light), var(--primary-dark));
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

.image-frame::before {
  content: '';
  position: absolute;
  top: 10px;
  left: 10px;
  right: 10px;
  bottom: 10px;
  border: 3px solid white;
  border-radius: 50%;
  z-index: 1;
}

.placeholder-image {
  text-align: center;
  color: white;
  z-index: 2;
  padding: 40px;
}

.placeholder-image i {
  font-size: 80px;
  margin-bottom: 20px;
  opacity: 0.9;
}

.placeholder-image p {
  font-size: 24px;
  font-weight: 500;
  font-family: 'Roboto Slab', serif;
}

@media (max-width: 1024px) {
  .hero-section {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 40px;
  }
  
  .hero-content {
    text-align: center;
  }
  
  .hero-description {
    margin-left: auto;
    margin-right: auto;
  }
  
  .hero-stats {
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 36px;
  }
  
  .image-frame {
    width: 300px;
    height: 300px;
  }
  
  .placeholder-image i {
    font-size: 60px;
  }
  
  .placeholder-image p {
    font-size: 20px;
  }
  
  .hero-stats {
    flex-direction: column;
    gap: 30px;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 28px;
  }
  
  .image-frame {
    width: 250px;
    height: 250px;
  }
  
  .hero-description {
    font-size: 16px;
  }
}
</style>