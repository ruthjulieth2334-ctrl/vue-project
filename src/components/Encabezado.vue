<script setup>
import { computed } from 'vue'

const props = defineProps({
  persona: String
})

const datosGissela = {
  nombre: 'Gissela Camalle',
  profesion: 'Estudiante de Informática',
  foto: '/public/1.jpeg',
  descripcion: ''
}
const datosGabriela = {
  nombre: 'Gabriela Suáres',
  profesion: 'Estudiante de Informática',
  foto: '/public/image.png',
  descripcion: 'Creando experiencias digitales únicas'
}
const datosPersona = computed(() => {
  return props.persona === 'Gissela' ? datosGissela : datosGabriela
})
</script>

<template>
  <header class="encabezado">
    <div class="contenido-encabezado">
      <div class="foto-container">
        <!-- La foto de perfil -->
        <img :src="datosPersona.foto" :alt="datosPersona.nombre" class="foto-perfil">
        <div class="decoracion-foto"></div>
      </div>
      
      <div class="info-principal">
        <h1 class="nombre">{{ datosPersona.nombre }}</h1>
        <p class="profesion">{{ datosPersona.profesion }}</p>
        <p class="descripcion">{{ datosPersona.descripcion }}</p>
      </div>
    </div>
  </header>
</template>

<style scoped>
.encabezado {
  background: white;
  border-radius: 25px;
  padding: 50px;
  margin-bottom: 30px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.1);
}

.contenido-encabezado {
  display: flex;
  align-items: center;
  gap: 40px;
  flex-wrap: wrap;
  justify-content: center;
}

.foto-container {
  position: relative;
}

.foto-perfil {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  object-fit: cover;
  border: 5px solid #667eea;
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
  position: relative;
  z-index: 2;
}

.decoracion-foto {
  position: absolute;
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea, #764ba2);
  top: 10px;
  left: 10px;
  z-index: 1;
}

.info-principal {
  text-align: left;
}

.nombre {
  font-size: 3rem;
  color: #333;
  margin-bottom: 10px;
  font-weight: 700;
}

.profesion {
  font-size: 1.5rem;
  color: #667eea;
  margin-bottom: 15px;
  font-weight: 600;
}

.descripcion {
  font-size: 1.1rem;
  color: #666;
  font-style: italic;
}

@media (max-width: 768px) {
  .contenido-encabezado {
    flex-direction: column;
    text-align: center;
  }
  
  .info-principal {
    text-align: center;
  }
  
  .nombre {
    font-size: 2rem;
  }
}
</style>