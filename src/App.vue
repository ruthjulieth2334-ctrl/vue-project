<script setup>
import { ref } from 'vue'
import Encabezado from './components/Encabezado.vue'
import Biografia from './components/Biografia.vue'
import Metas from './components/Metas.vue'
import Redes from './components/Redes.vue'
const perfilSeleccionado = ref(null)
const seleccionarPerfil = (nombre) => {
  perfilSeleccionado.value = nombre
}
const volverInicio = () => {
  perfilSeleccionado.value = null
}
</script>

<template>
  <div class="app-container">
    <!-- Pantalla de selección inicial -->
    <div v-if="!perfilSeleccionado" class="seleccion-inicial">
      <h1 class="titulo-principal">Nuestro Portafolio</h1>
      <p class="subtitulo">Selecciona un perfil para ver más información</p>
      
      <div class="opciones-container">
        <button @click="seleccionarPerfil('Gissela')" class="boton-perfil">
          <div class="icono-usuario">👤</div>
          <h2>Gissela Camalle</h2>
          <p>Ver perfil →</p>
        </button>
        
        <button @click="seleccionarPerfil('Gabriela')" class="boton-perfil">
          <div class="icono-usuario">👤</div>
          <h2>Gabriela Suáres</h2>
          <p>Ver perfil →</p>
        </button>
      </div>
    </div>

    <!-- Mostrar el portafolio completo cuando se selecciona un perfil -->
    <div v-else class="portafolio-container">
      <button @click="volverInicio" class="boton-volver">
        ← Volver al inicio
      </button>
      
      <Encabezado :persona="perfilSeleccionado" />
      <Biografia :persona="perfilSeleccionado" />
      <Metas :persona="perfilSeleccionado" />
      <Redes :persona="perfilSeleccionado" />
    </div>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.seleccion-inicial {
  max-width: 900px;
  margin: 0 auto;
  padding: 60px 20px;
  text-align: center;
}

.titulo-principal {
  font-size: 3rem;
  color: white;
  margin-bottom: 10px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
}

.subtitulo {
  font-size: 1.2rem;
  color: rgba(255,255,255,0.9);
  margin-bottom: 50px;
}

.opciones-container {
  display: flex;
  gap: 30px;
  justify-content: center;
  flex-wrap: wrap;
}

.boton-perfil {
  background: white;
  border: none;
  border-radius: 20px;
  padding: 40px 50px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  min-width: 280px;
}

.boton-perfil:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(0,0,0,0.3);
}

.icono-usuario {
  font-size: 4rem;
  margin-bottom: 15px;
}

.boton-perfil h2 {
  font-size: 1.8rem;
  color: #667eea;
  margin-bottom: 10px;
}

.boton-perfil p {
  color: #666;
  font-size: 1rem;
}

.portafolio-container {
  max-width: 1200px;
  margin: 0 auto;
}

.boton-volver {
  background: white;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  color: #667eea;
  margin-bottom: 20px;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.boton-volver:hover {
  transform: translateX(-5px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.15);
}
</style>