<template>
  <div class="product-showcase">
    <div class="section-header">
      <h2><i class="fas fa-shopping-basket"></i> Our Products</h2>
      <p>Fresh from our layer chicken farm</p>
    </div>
    
    <div class="products-grid">
      <div class="product-card">
        <div class="product-icon egg-icon">
          <i class="fas fa-egg"></i>
        </div>
        <h3>Fresh Eggs</h3>
        <ul class="product-features">
          <li><i class="fas fa-check-circle"></i> Daily Collection</li>
          <li><i class="fas fa-check-circle"></i> Rich in Nutrients</li>
          <li><i class="fas fa-check-circle"></i> Farm Fresh</li>
          <li><i class="fas fa-check-circle"></i> Grade A Quality</li>
        </ul>
        <div class="product-price">
          <span class="price-label">Starting at</span>
          <span class="price">KES 450</span>
          <span class="price-unit">/ tray</span>
        </div>
      </div>
      
      <div class="product-card">
        <div class="product-icon chicken-icon">
          <i class="fas fa-kiwi-bird"></i>
        </div>
        <h3>Layer Chickens</h3>
        <ul class="product-features">
          <li><i class="fas fa-check-circle"></i> Healthy Birds</li>
          <li><i class="fas fa-check-circle"></i> Regular Vaccination</li>
          <li><i class="fas fa-check-circle"></i> High Production</li>
          <li><i class="fas fa-check-circle"></i> Quality Breeds</li>
        </ul>
        <div class="product-price">
          <span class="price-label">Starting at</span>
          <span class="price">KES 800</span>
          <span class="price-unit">/ bird</span>
        </div>
      </div>
      
      <div class="product-card">
        <div class="product-icon feed-icon">
          <i class="fas fa-seedling"></i>
        </div>
        <h3>Poultry Feed</h3>
        <ul class="product-features">
          <li><i class="fas fa-check-circle"></i> Balanced Nutrition</li>
          <li><i class="fas fa-check-circle"></i> Organic Options</li>
          <li><i class="fas fa-check-circle"></i> Bulk Supply</li>
          <li><i class="fas fa-check-circle"></i> Expert Advice</li>
        </ul>
        <div class="product-price">
          <span class="price-label">Starting at</span>
          <span class="price">KES 3,500</span>
          <span class="price-unit">/ bag</span>
        </div>
      </div>
    </div>
    
    <div class="quality-badges">
      <div class="badge">
        <i class="fas fa-certificate"></i>
        <span>KEPHIS Certified</span>
      </div>
      <div class="badge">
        <i class="fas fa-leaf"></i>
        <span>Natural Feeding</span>
      </div>
      <div class="badge">
        <i class="fas fa-truck"></i>
        <span>Free Delivery</span>
      </div>
      <div class="badge">
        <i class="fas fa-heart"></i>
        <span>Animal Welfare</span>
      </div>
    </div>
  </div>
</template>

<script setup>
// Component logic
</script>

<style scoped>
.product-showcase {
  background: var(--card-bg);
  backdrop-filter: blur(10px);
  border-radius: var(--border-radius);
  padding: 40px;
  box-shadow: var(--card-shadow);
}

.section-header {
  text-align: center;
  margin-bottom: 40px;
}

.section-header h2 {
  font-family: 'Roboto Slab', serif;
  font-size: 32px;
  color: var(--text-color);
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.section-header h2 i {
  color: var(--primary-color);
}

.section-header p {
  font-size: 18px;
  color: var(--text-light);
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.product-card {
  background: white;
  border-radius: var(--border-radius);
  padding: 30px;
  text-align: center;
  border: 2px solid rgba(46, 125, 50, 0.1);
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.product-card:hover {
  transform: translateY(-10px);
  border-color: var(--primary-color);
  box-shadow: 0 15px 40px rgba(46, 125, 50, 0.2);
}

.product-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--primary-color), var(--accent-color));
}

.product-icon {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  font-size: 32px;
}

.egg-icon {
  background: linear-gradient(135deg, #fff3e0, #ffcc80);
  color: #ff9800;
}

.chicken-icon {
  background: linear-gradient(135deg, #e8f5e9, #a5d6a7);
  color: #2e7d32;
}

.feed-icon {
  background: linear-gradient(135deg, #fffde7, #fff176);
  color: #f9a825;
}

.product-card h3 {
  font-size: 24px;
  color: var(--text-color);
  margin-bottom: 20px;
  font-family: 'Roboto Slab', serif;
}

.product-features {
  list-style: none;
  margin-bottom: 30px;
  text-align: left;
}

.product-features li {
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--text-light);
}

.product-features i {
  color: var(--primary-color);
  font-size: 14px;
}

.product-price {
  background: linear-gradient(135deg, rgba(46, 125, 50, 0.1), rgba(255, 152, 0, 0.1));
  padding: 15px;
  border-radius: 10px;
  border: 1px solid rgba(46, 125, 50, 0.2);
}

.price-label {
  display: block;
  font-size: 12px;
  color: var(--text-light);
  margin-bottom: 5px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.price {
  font-size: 32px;
  font-weight: 700;
  color: var(--primary-dark);
}

.price-unit {
  font-size: 14px;
  color: var(--text-light);
  margin-left: 5px;
}

.quality-badges {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
  padding-top: 40px;
  border-top: 1px solid rgba(0, 0, 0, 0.1);
}

.badge {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  background: white;
  border-radius: 50px;
  border: 1px solid rgba(46, 125, 50, 0.2);
  transition: var(--transition);
}

.badge:hover {
  transform: translateY(-3px);
  border-color: var(--primary-color);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.badge i {
  color: var(--primary-color);
}

.badge span {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-color);
}

@media (max-width: 1024px) {
  .products-grid {
    grid-template-columns: 1fr;
    max-width: 500px;
    margin-left: auto;
    margin-right: auto;
  }
}

@media (max-width: 768px) {
  .product-showcase {
    padding: 30px 20px;
  }
  
  .section-header h2 {
    font-size: 28px;
  }
  
  .quality-badges {
    flex-direction: column;
    align-items: center;
  }
  
  .badge {
    width: 100%;
    max-width: 250px;
    justify-content: center;
  }
}
</style>