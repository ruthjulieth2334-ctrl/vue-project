<script setup>
import { computed } from 'vue'

const props = defineProps({
  persona: String
})
const redesGissela = [
  {
    nombre: 'GitHub',
    icono: '💻',
    url: 'https://github.com/gissela', // Cambia tu usuario de GitHub
    usuario: '@gissela',
    color: '#333'
  },
  {
    nombre: 'LinkedIn',
    icono: '💼',
    url: 'https://linkedin.com/in/gissela', // Cambia tu usuario de LinkedIn
    usuario: 'Gissela Camalle',
    color: '#0077b5'
  },
  {
    nombre: 'Instagram',
    icono: '📸',
    url: 'https://instagram.com/gissela', // Cambia tu usuario de Instagram
    usuario: '@gissela',
    color: '#E4405F'
  },
  {
    nombre: 'Twitter',
    icono: '🐦',
    url: 'https://twitter.com/gissela', // Cambia tu usuario de Twitter
    usuario: '@gissela',
    color: '#1DA1F2'
  },
  {
    nombre: 'Email',
    icono: '✉️',
    url: 'mailto:gissela@ejemplo.com', // Cambia tu email
    usuario: 'gissela@ejemplo.com',
    color: '#EA4335'
  }
]

const redesGabriela = [
  {
    nombre: 'GitHub',
    icono: '💻',
    url: 'https://github.com/gabriela', // Cambia su usuario de GitHub
    usuario: '@gabriela',
    color: '#333'
  },
  {
    nombre: 'LinkedIn',
    icono: '💼',
    url: 'https://linkedin.com/in/gabriela', // Cambia su usuario de LinkedIn
    usuario: 'Gabriela Suáres',
    color: '#0077b5'
  },
  {
    nombre: 'Instagram',
    icono: '📸',
    url: 'https://instagram.com/gabriela', // Cambia su usuario de Instagram
    usuario: '@gabriela',
    color: '#E4405F'
  },
  {
    nombre: 'Behance',
    icono: '🎨',
    url: 'https://behance.net/gabriela', // Cambia su usuario de Behance
    usuario: 'Gabriela Suáres',
    color: '#1769ff'
  },
  {
    nombre: 'Email',
    icono: '✉️',
    url: 'mailto:gabriela@ejemplo.com', // Cambia su email
    usuario: 'gabriela@ejemplo.com',
    color: '#EA4335'
  }
  // Puedes agregar más redes sociales aquí
]

// Selecciona automáticamente las redes según la persona
const redes = computed(() => {
  return props.persona === 'Gissela' ? redesGissela : redesGabriela
})
</script>

<template>
  <section class="redes">
    <h2 class="titulo-seccion">Conecta Conmigo</h2>
    <p class="subtitulo-redes">Encuentra mis redes sociales y mantente en contacto</p>
    
    <div class="grid-redes">
      <a 
        v-for="(red, index) in redes" 
        :key="index" 
        :href="red.url"
        target="_blank"
        rel="noopener noreferrer"
        class="tarjeta-red"
        :style="{ '--color-red': red.color }"
      >
        <div class="icono-red">{{ red.icono }}</div>
        <h3 class="nombre-red">{{ red.nombre }}</h3>
        <p class="usuario-red">{{ red.usuario }}</p>
        <span class="flecha">→</span>
      </a>
    </div>
    
    <div class="mensaje-final">
      <p>¡No dudes en contactarme! Siempre estoy abierta a nuevas oportunidades y colaboraciones 🚀</p>
    </div>
  </section>
</template>

<style scoped>
.redes {
  background: white;
  border-radius: 25px;
  padding: 50px;
  margin-bottom: 30px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.1);
}

.titulo-seccion {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 15px;
  text-align: center;
  position: relative;
  padding-bottom: 15px;
}

.titulo-seccion::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 2px;
}

.subtitulo-redes {
  text-align: center;
  color: #666;
  font-size: 1.1rem;
  margin-bottom: 40px;
}

.grid-redes {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 30px;
  margin-bottom: 40px;
}

.tarjeta-red {
  background: white;
  border: 2px solid #e0e0e0;
  padding: 30px 20px;
  border-radius: 20px;
  text-align: center;
  text-decoration: none;
  color: inherit;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.tarjeta-red::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--color-red);
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: 0;
}

.tarjeta-red:hover::before {
  opacity: 0.1;
}

.tarjeta-red:hover {
  transform: translateY(-8px);
  border-color: var(--color-red);
  box-shadow: 0 15px 40px rgba(0,0,0,0.15);
}

.tarjeta-red > * {
  position: relative;
  z-index: 1;
}

.icono-red {
  font-size: 3rem;
  margin-bottom: 15px;
}

.nombre-red {
  font-size: 1.3rem;
  color: #333;
  margin-bottom: 8px;
  font-weight: 700;
}

.usuario-red {
  font-size: 0.95rem;
  color: #666;
  margin-bottom: 10px;
}

.flecha {
  display: inline-block;
  font-size: 1.5rem;
  color: var(--color-red);
  transform: translateX(0);
  transition: transform 0.3s ease;
}

.tarjeta-red:hover .flecha {
  transform: translateX(5px);
}

.mensaje-final {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 30px;
  border-radius: 20px;
  text-align: center;
  color: white;
  font-size: 1.1rem;
  line-height: 1.6;
  margin-top: 40px;
}

@media (max-width: 768px) {
  .redes {
    padding: 30px 20px;
  }
  
  .grid-redes {
    grid-template-columns: 1fr;
  }
}
</style>