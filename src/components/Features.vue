<script setup>
</script>

<template>
  <section class="features" id="beneficios">
    <h2>¿Por qué elegir EcoTech?</h2>
    
    <div class="grid">
      <div class="card">
        <div class="icon-container">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="icon-svg">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707m12.728 0l-.707-.707M6.343 6.343l-.707-.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
        </div>
        <h3>100% Renovable</h3>
        <p>Aprovecha la energía inagotable del sol y reduce tu huella de carbono.</p>
      </div>

      <div class="card">
        <div class="icon-container">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="icon-svg">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <h3>Ahorro Garantizado</h3>
        <p>Notarás la diferencia en tu factura de luz desde el primer mes.</p>
      </div>

      <div class="card">
        <div class="icon-container">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="icon-svg">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <h3>Instalación Rápida</h3>
        <p>Nuestro equipo de expertos deja todo funcionando en tiempo récord.</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.features {
  padding: 80px 10%;
  text-align: center;
  background-color: #ffffff;
}

h2 {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 50px;
}

.grid {
  display: flex;
  gap: 30px;
  justify-content: center;
  flex-wrap: wrap;
}

.card {
  background: #f9fafb;
  padding: 40px 30px;
  border-radius: 12px;
  width: 300px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-10px);
}

.icon-container {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.icon-svg {
  width: 55px;
  height: 55px;
  color: #16a34a; /* Verde corporativo */
}

h3 {
  color: #111827;
  font-size: 1.3rem;
  margin-bottom: 15px;
}

p {
  color: #555;
  line-height: 1.6;
}
</style>