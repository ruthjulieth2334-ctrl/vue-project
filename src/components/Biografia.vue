<script setup>
import { computed } from 'vue'

const props = defineProps({
  persona: String
})
const biografiaGissela = {
  titulo: 'Sobre Mí',
  parrafos: [
    'Soy Gissela, estudiante de Segundo Informática. Tengo 16 años, me gusta salir de paseo y comer con mis amigas en los recesos.',
    'Actualmente estoy aprendiendo Vue.js y Astro, trabajando con mi amiga Gabriela Suárez. Disfruto trabajar en equipo y aprender cosas nuevas cada día.',
    'En mi tiempo libre me gusta ver y grabar tiktoks, a veces escuchar música o simplemente pasar el rato en mi teléfono.' 
  ],
  datos: [
    { etiqueta: 'Edad', valor: '16 años' },
    { etiqueta: 'Ubicación', valor: 'Ecuador' }, 
    { etiqueta: 'Estudios', valor: 'Programadora en proceso' },
    { etiqueta: 'Email', valor: 'gisselacamalle01@gmail.com' }, 
  ]
}
const biografiaGabriela = {
  titulo: 'Sobre Mí',
  parrafos: [
    'Hola, Soy Gabriela, estudiante de Segundo Informática con pasión por la teconología y el Desarrollo Web.',
    'Tengo 16 años y me gusta leer, ver anime o escuchar música en mis tiempos libres. (Viva BTS).',
    'Me encanta trabajar en proyectos creativos que desafíen mis habilidades. Me gusta emprender este nuevo camino con mi amiga Gissela'
  ],
  datos: [
    { etiqueta: 'Edad', valor: '16 años' },
    { etiqueta: 'Ubicación', valor: 'Ecuador' },
    { etiqueta: 'Estudios', valor: 'Programadora en proceso' },
    { etiqueta: 'Email', valor: 'gabriela0s4@gmail.com' }
  ]
}

const biografia = computed(() => {
  return props.persona === 'Gissela' ? biografiaGissela : biografiaGabriela
})
</script>

<template>
  <section class="biografia">
    <h2 class="titulo-seccion">{{ biografia.titulo }}</h2>
    
    <div class="contenido-biografia">
      <div class="texto-biografia">
        <p v-for="(parrafo, index) in biografia.parrafos" :key="index" class="parrafo">
          {{ parrafo }}
        </p>
      </div>
      
      <div class="datos-personales">
        <h3 class="subtitulo">Datos Personales</h3>
        <div class="lista-datos">
          <div v-for="dato in biografia.datos" :key="dato.etiqueta" class="dato-item">
            <span class="dato-etiqueta">{{ dato.etiqueta }}:</span>
            <span class="dato-valor">{{ dato.valor }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.biografia {
  background: white;
  border-radius: 25px;
  padding: 50px;
  margin-bottom: 30px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.1);
}

.titulo-seccion {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 30px;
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

.contenido-biografia {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  margin-top: 40px;
}

.texto-biografia {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.parrafo {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #555;
  text-align: justify;
}

.datos-personales {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 30px;
  border-radius: 20px;
  color: white;
}

.subtitulo {
  font-size: 1.5rem;
  margin-bottom: 20px;
  font-weight: 600;
}

.lista-datos {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.dato-item {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-bottom: 1px solid rgba(255,255,255,0.2);
}

.dato-item:last-child {
  border-bottom: none;
}

.dato-etiqueta {
  font-weight: 600;
  opacity: 0.9;
}

.dato-valor {
  font-weight: 400;
}

@media (max-width: 768px) {
  .contenido-biografia {
    grid-template-columns: 1fr;
  }
  
  .biografia {
    padding: 30px 20px;
  }
}
</style>