<script setup>
const benefits = [
  {
    title: 'Velocidad Extrema',
    description: 'Optimizamos cada línea de código para asegurar tiempos de carga menores a 2 segundos, mejorando la retención de usuarios.'
  },
  {
    title: 'Diseño Adaptable',
    description: 'Tu sitio se verá increíble en cualquier dispositivo, desde móviles hasta pantallas 4K, con una experiencia fluida.'
  },
  {
    title: 'SEO Optimizado',
    description: 'Estructura semántica avanzada pensada para posicionar tu marca en los primeros lugares de Google desde el día uno.'
  }
]
</script>

<template>
  <section class="benefits section" id="benefits">
    <h2 class="section__title">Nuestros Pilares</h2>
    <div class="benefits__container container grid">
      <article v-for="benefit in benefits" :key="benefit.title" class="benefits__card">
        <h3 class="benefits__subtitle">{{ benefit.title }}</h3>
        <p class="benefits__description">{{ benefit.description }}</p>
      </article>
    </div>
  </section>
</template>

<style scoped>
/*=============== BENEFITS ===============*/
.benefits__container {
  grid-template-columns: 1fr;
  justify-content: center;
}

.benefits__card {
  background-color: var(--container-color);
  padding: 2rem 1.5rem;
  border-radius: 1rem;
  text-align: center;
  border: 1px solid var(--border-color);
  transition: .3s;
}

.benefits__card:hover {
  border-color: var(--first-color);
  transform: translateY(-5px);
}

.benefits__subtitle {
  font-size: var(--h3-font-size);
  margin-bottom: var(--mb-0-75);
}

@media screen and (min-width: 767px) {
  .benefits__container {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
