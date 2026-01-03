<template>
  <section class="trust-section">
    <div class="section-header">
      <h2>Trusted & Transparent</h2>
      <p>We believe in building relationships based on trust and clear communication</p>
    </div>
    
    <div class="trust-grid">
      <div class="trust-card">
        <div class="trust-icon">
          <i class="fas fa-shield-alt"></i>
        </div>
        <h3>Data Security</h3>
        <p>Enterprise-grade encryption and security protocols to protect your information.</p>
      </div>
      
      <div class="trust-card">
        <div class="trust-icon">
          <i class="fas fa-file-contract"></i>
        </div>
        <h3>Clear Contracts</h3>
        <p>Transparent pricing and straightforward agreements with no hidden fees.</p>
      </div>
      
      <div class="trust-card">
        <div class="trust-icon">
          <i class="fas fa-headset"></i>
        </div>
        <h3>Dedicated Support</h3>
        <p>Responsive customer service and technical support when you need it.</p>
      </div>
      
      <div class="trust-card">
        <div class="trust-icon">
          <i class="fas fa-balance-scale"></i>
        </div>
        <h3>Ethical Practices</h3>
        <p>Committed to fair business practices and corporate responsibility.</p>
      </div>
    </div>
    
    <div class="compliance-badges">
      <div class="badge-item">
        <div class="badge-icon">
          <i class="fas fa-check-circle"></i>
        </div>
        <span>Kenya Business Registry</span>
      </div>
      <div class="badge-item">
        <div class="badge-icon">
          <i class="fas fa-lock"></i>
        </div>
        <span>GDPR Compliant</span>
      </div>
      <div class="badge-item">
        <div class="badge-icon">
          <i class="fas fa-leaf"></i>
        </div>
        <span>Sustainability Focus</span>
      </div>
    </div>
  </section>
</template>

<script setup>
// Component logic
</script>

<style scoped>
.trust-section {
  padding: 64px 0;
  background: white;
  border-radius: var(--radius-lg);
  margin: 32px 0;
  box-shadow: var(--shadow);
}

.section-header {
  text-align: center;
  max-width: 600px;
  margin: 0 auto 48px;
}

.section-header h2 {
  font-size: 32px;
  font-weight: 600;
  margin-bottom: 16px;
  color: var(--text-color);
}

.section-header p {
  font-size: 18px;
  color: var(--text-light);
  line-height: 1.6;
}

.trust-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 32px;
  margin-bottom: 48px;
  padding: 0 32px;
}

.trust-card {
  text-align: center;
  padding: 32px 24px;
}

.trust-icon {
  width: 64px;
  height: 64px;
  background: linear-gradient(135deg, #f0f9ff, #e0f2fe);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 24px;
}

.trust-icon i {
  font-size: 24px;
  color: var(--primary-color);
}

.trust-card h3 {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 16px;
  color: var(--text-color);
}

.trust-card p {
  font-size: 15px;
  color: var(--text-light);
  line-height: 1.6;
}

.compliance-badges {
  display: flex;
  justify-content: center;
  gap: 32px;
  flex-wrap: wrap;
  padding-top: 32px;
  border-top: 1px solid var(--border-color);
}

.badge-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 20px;
  background: var(--background-light);
  border-radius: var(--radius);
  border: 1px solid var(--border-color);
}

.badge-icon i {
  color: var(--success-color);
  font-size: 18px;
}

.badge-item span {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-color);
}

@media (max-width: 768px) {
  .trust-grid {
    grid-template-columns: 1fr;
    padding: 0 20px;
  }
  
  .compliance-badges {
    flex-direction: column;
    align-items: center;
    gap: 16px;
  }
}
</style>