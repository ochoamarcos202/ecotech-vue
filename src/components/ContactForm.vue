<script setup>
import { ref } from 'vue'

import Swal from 'sweetalert2'

const nombre = ref('')
const email = ref('')
const mensaje = ref('')

const enviarMensaje = (evento) => {
  evento.preventDefault()
  
  const soloLetras = /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/
  
  if (!soloLetras.test(nombre.value)) {
    
    Swal.fire({
      title: '¡Error!',
      text: 'El nombre solo debe contener letras.',
      icon: 'error',
      confirmButtonColor: '#16a34a'
    })
    return
  }

  
  Swal.fire({
    title: '¡Mensaje Enviado!',
    text: `Gracias ${nombre.value}, nos pondremos en contacto contigo pronto.`,
    icon: 'success',
    confirmButtonColor: '#16a34a',
    timer: 3000 
  })

  
  nombre.value = ''
  email.value = ''
  mensaje.value = ''
}
</script>

<template>
  <section class="contact" id="contacto">
    <h2>Solicita tu Cotización</h2>
    <p>Déjanos tus datos y un asesor se comunicará contigo.</p>
    
    <form @submit="enviarMensaje" class="form-container">
      <div class="input-group">
        <label for="nombre">Nombre completo</label>
        <input 
          v-model="nombre"
          type="text" 
          id="nombre" 
          placeholder="Ej. Juan Pérez" 
          pattern="^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$"
          title="El nombre solo debe contener letras"
          required 
        />
      </div>
      
      <div class="input-group">
        <label for="email">Correo electrónico</label>
        <input v-model="email" type="email" id="email" placeholder="tu@correo.com" required />
      </div>
      
      <div class="input-group">
        <label for="mensaje">¿En qué podemos ayudarte?</label>
        <textarea v-model="mensaje" id="mensaje" rows="4" placeholder="..." required></textarea>
      </div>
      
      <button type="submit" class="submit-btn">Enviar Mensaje</button>
    </form>
  </section>
</template>

<style scoped>
.contact {
  padding: 80px 10%;
  background-color: #f4f4f4; 
  text-align: center;
}

h2 {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 10px;
}

p {
  color: #666;
  margin-bottom: 40px;
  font-size: 1.1rem;
}

.form-container {
  max-width: 500px;
  margin: 0 auto;
  background: #ffffff;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  text-align: left;
}

.input-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: #333;
}

input, textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-family: inherit;
  font-size: 1rem;
}


input:focus, textarea:focus {
  outline: none;
  border-color: #16a34a;
  box-shadow: 0 0 0 2px rgba(22, 163, 74, 0.2);
}

.submit-btn {
  width: 100%;
  background-color: #16a34a;
  color: white;
  padding: 14px;
  border: none;
  border-radius: 6px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #15803d;
}
</style>