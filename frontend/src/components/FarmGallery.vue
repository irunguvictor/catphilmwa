<template>
  <div class="farm-gallery">
    <div class="gallery-header">
      <h2><i class="fas fa-images"></i> Our Farm Glimpse</h2>
      <p>See where your food comes from</p>
    </div>
    
    <div class="gallery-grid">
      <div class="gallery-item" v-for="(item, index) in galleryItems" :key="index">
        <div class="image-placeholder" :class="item.class">
          <i :class="item.icon"></i>
          <p>{{ item.text }}</p>
        </div>
        <div class="image-caption">
          <h4>{{ item.title }}</h4>
          <p>{{ item.description }}</p>
        </div>
      </div>
    </div>
    
    <div class="farm-facts">
      <h3>Farm Facts</h3>
      <div class="facts-grid">
        <div class="fact">
          <div class="fact-icon"><i class="fas fa-ruler-combined"></i></div>
          <div class="fact-content">
            <h4>Farm Size</h4>
            <p>5 Acres of natural grazing</p>
          </div>
        </div>
        <div class="fact">
          <div class="fact-icon"><i class="fas fa-kiwi-bird"></i></div>
          <div class="fact-content">
            <h4>Chicken Capacity</h4>
            <p>5,000+ layer chickens</p>
          </div>
        </div>
        <div class="fact">
          <div class="fact-icon"><i class="fas fa-egg"></i></div>
          <div class="fact-content">
            <h4>Daily Production</h4>
            <p>4,000+ fresh eggs daily</p>
          </div>
        </div>
        <div class="fact">
          <div class="fact-icon"><i class="fas fa-users"></i></div>
          <div class="fact-content">
            <h4>Team</h4>
            <p>15 dedicated staff members</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const galleryItems = [
  {
    class: 'chicken-coop',
    icon: 'fas fa-home',
    text: 'Modern Coops',
    title: 'Modern Chicken Coops',
    description: 'Clean, spacious coops with proper ventilation'
  },
  {
    class: 'egg-collection',
    icon: 'fas fa-egg',
    text: 'Egg Collection',
    title: 'Daily Egg Collection',
    description: 'Fresh eggs collected and sorted daily'
  },
  {
    class: 'feeding',
    icon: 'fas fa-seedling',
    text: 'Natural Feeding',
    title: 'Natural Feeding Area',
    description: 'Chickens fed with balanced, nutritious feed'
  },
  {
    class: 'farm-view',
    icon: 'fas fa-mountain',
    text: 'Farm View',
    title: 'Scenic Farm Location',
    description: 'Located in Kitengela with clean air and space'
  }
]
</script>

<style scoped>
.farm-gallery {
  background: var(--card-bg);
  backdrop-filter: blur(10px);
  border-radius: var(--border-radius);
  padding: 40px;
  box-shadow: var(--card-shadow);
  margin-top: 40px;
}

.gallery-header {
  text-align: center;
  margin-bottom: 40px;
}

.gallery-header h2 {
  font-family: 'Roboto Slab', serif;
  font-size: 32px;
  color: var(--text-color);
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.gallery-header h2 i {
  color: var(--primary-color);
}

.gallery-header p {
  font-size: 18px;
  color: var(--text-light);
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.gallery-item {
  background: white;
  border-radius: var(--border-radius);
  overflow: hidden;
  border: 1px solid rgba(0, 0, 0, 0.1);
  transition: var(--transition);
}

.gallery-item:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
}

.image-placeholder {
  height: 200px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  position: relative;
  overflow: hidden;
}

.image-placeholder::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.1));
  z-index: 1;
}

.image-placeholder i {
  font-size: 48px;
  margin-bottom: 15px;
  position: relative;
  z-index: 2;
}

.image-placeholder p {
  font-size: 18px;
  font-weight: 600;
  position: relative;
  z-index: 2;
}

.chicken-coop {
  background: linear-gradient(135deg, #5d4037, #8d6e63);
}

.egg-collection {
  background: linear-gradient(135deg, #ffb300, #ffca28);
}

.feeding {
  background: linear-gradient(135deg, #558b2f, #7cb342);
}

.farm-view {
  background: linear-gradient(135deg, #0288d1, #29b6f6);
}

.image-caption {
  padding: 20px;
  text-align: center;
}

.image-caption h4 {
  font-size: 18px;
  color: var(--text-color);
  margin-bottom: 10px;
  font-family: 'Roboto Slab', serif;
}

.image-caption p {
  font-size: 14px;
  color: var(--text-light);
  line-height: 1.5;
}

.farm-facts {
  padding-top: 40px;
  border-top: 1px solid rgba(0, 0, 0, 0.1);
}

.farm-facts h3 {
  font-family: 'Roboto Slab', serif;
  font-size: 28px;
  color: var(--text-color);
  margin-bottom: 30px;
  text-align: center;
}

.facts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
}

.fact {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 25px;
  background: white;
  border-radius: var(--border-radius);
  border: 1px solid rgba(0, 0, 0, 0.1);
  transition: var(--transition);
}

.fact:hover {
  transform: translateY(-5px);
  border-color: var(--primary-color);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.fact-icon {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.fact-icon i {
  font-size: 24px;
  color: white;
}

.fact-content h4 {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-color);
  margin-bottom: 5px;
}

.fact-content p {
  font-size: 14px;
  color: var(--text-light);
}

@media (max-width: 768px) {
  .farm-gallery {
    padding: 30px 20px;
  }
  
  .gallery-header h2 {
    font-size: 28px;
  }
  
  .facts-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .gallery-grid {
    grid-template-columns: 1fr;
  }
  
  .facts-grid {
    grid-template-columns: 1fr;
  }
  
  .fact {
    flex-direction: column;
    text-align: center;
  }
}
</style>