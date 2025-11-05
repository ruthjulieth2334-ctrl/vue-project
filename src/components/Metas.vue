<script setup>
import { computed } from 'vue'

const props = defineProps({
  persona: String
})

const metasGissela = [
  {
    titulo: 'Terminar mi formación en la Unidad Edcactiva Alessandro Volta',
    descripcion: 'Me gustaría graduarme y adquirir conocimientos sólidos en desarrollo web.',
    plazo: 'Corto plazo'
  },
  {
    titulo: 'Trabajar en una empresa tecnológica',
    descripcion: 'Me gustaría aportar a la industria tecnológica y crecer profesionalmente.',
    plazo: 'Mediano plazo'
  },
  {

    titulo: 'Adquirir un título universitario de Ingeniería en Sistemas',
    descripcion: 'Me gustaría especializarme y profundizar mis conocimientos en el área.',
    plazo: 'Largo plazo'
  },
  {
    titulo: 'Conocer gente nueva e interesante',
    descripcion: 'Me gustaría ampliar vida social y profesional en el ámbito tecnológico.',
    plazo: 'Continuo'
  }
]
const metasGabriela = [
  {
    titulo: 'Conseguir amistades agradables',
    descripcion: 'Formar relaciones positivas con personas que compartan mis intereses.',
    plazo: 'Corto plazo'
  },
  {
    titulo: 'Terminar mis estudios en el colegio',
    descripcion: 'Graduarme con buenos resultados académicos y personales.',
    plazo: 'Mediano plazo'
  },
  {
    titulo: 'Estudiar algo en lo que me apasione',
    descripcion: 'Buscar una carrera universitaria que me motive y me permita crecer profesionalmente.',
    plazo: 'Largo plazo'
  },
  {
    titulo: 'Adquirir mi título',
    descripcion: 'Convertirme en una profesional en el área que elija y contribuir positivamente a la sociedad.',
    plazo: 'Continuo'
  }
]
const metas = computed(() => {
  return props.persona === 'Gissela' ? metasGissela : metasGabriela
})
</script>

<template>
  <section class="metas">
    <h2 class="titulo-seccion">Mis Metas</h2>
    <p class="subtitulo-metas">Estos son los objetivos que me impulsan a seguir creciendo</p>
    
    <div class="grid-metas">
      <div v-for="(meta, index) in metas" :key="index" class="tarjeta-meta">
        <div class="icono-meta">{{ meta.icono }}</div>
        <span class="etiqueta-plazo">{{ meta.plazo }}</span>
        <h3 class="titulo-meta">{{ meta.titulo }}</h3>
        <p class="descripcion-meta">{{ meta.descripcion }}</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.metas {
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

.subtitulo-metas {
  text-align: center;
  color: #666;
  font-size: 1.1rem;
  margin-bottom: 40px;
}

.grid-metas {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 25px;
  margin-top: 30px;
}

.tarjeta-meta {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 30px;
  border-radius: 20px;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.tarjeta-meta::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 5px;
  background: linear-gradient(90deg, #667eea, #764ba2);
}

.tarjeta-meta:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.3);
}

.icono-meta {
  font-size: 3rem;
  margin-bottom: 15px;
}

.etiqueta-plazo {
  display: inline-block;
  background: linear-gradient(90deg, #667eea, #764ba2);
  color: white;
  padding: 5px 15px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 15px;
}

.titulo-meta {
  font-size: 1.4rem;
  color: #333;
  margin-bottom: 12px;
  font-weight: 700;
}

.descripcion-meta {
  font-size: 1rem;
  color: #555;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .metas {
    padding: 30px 20px;
  }
  
  .grid-metas {
    grid-template-columns: 1fr;
  }
}
</style>