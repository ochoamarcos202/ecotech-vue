<template>
  <section class="hero">
    <div class="overlay"></div>
    
    <div class="content">
      <h1>Energía Limpia y Renovable para tu Hogar</h1>
      <p>Reduce tu factura eléctrica y cuida el planeta con nuestros paneles solares de última generación.</p>
      <button class="cta-btn">Descubre cómo ahorrar</button>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  height: 90vh; 
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  
  
  background-image: url('/Panel-solar.avif'); 
  background-size: cover;
  background-position: center;
  background-attachment: fixed; 
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  
  background: linear-gradient(rgba(16, 185, 129, 0.6), rgba(6, 78, 59, 0.8));
  z-index: 1;
}

.content {
  position: relative;
  z-index: 2;
  max-width: 900px;
  padding: 0 20px;
}

h1 {
  font-size: 3.8rem;
  font-weight: 800;
  margin-bottom: 20px;
  line-height: 1.1;
  
  text-shadow: 0px 4px 10px rgba(0, 0, 0, 0.3);
}

p {
  font-size: 1.4rem;
  margin-bottom: 40px;
  opacity: 0.9;
}

.cta-btn {
  background-color: #10b981; 
  color: white;
  padding: 18px 35px;
  border: none;
  border-radius: 50px;
  font-size: 1.2rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(16, 185, 129, 0.4);
}

.cta-btn:hover {
  transform: translateY(-3px);
  background-color: #059669;
  box-shadow: 0 6px 20px rgba(16, 185, 129, 0.6);
}
</style>