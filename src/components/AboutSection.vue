<template>
  <section class="about section" id="about">
    <div class="about__container container grid">
      <article class="about__data">
        <h2 class="section__title">Sobre Nosotros</h2>
        <p class="about__description">
          En NexGen, fusionamos creatividad y tecnología para resolver problemas complejos. Somos un equipo de apasionados por el desarrollo web que cree en el poder de una buena interfaz para transformar negocios.
        </p>
        <ul class="about__list">
          <li class="about__item">Más de 10 años de experiencia técnica.</li>
          <li class="about__item">Estrategias basadas en datos y UX.</li>
          <li class="about__item">Atención personalizada y escalable.</li>
        </ul>
      </article>
      
      <article class="about__info-box">
        <h3 class="about__subtitle">Nuestra Misión</h3>
        <p class="about__text">
          Nuestra misión es democratizar el acceso a tecnología de punta para empresas de todos los tamaños. No solo entregamos código, entregamos soluciones que impulsan el crecimiento real y sostenible en el ecosistema digital actual.
        </p>
        <p class="about__text">
          Nos especializamos en arquitecturas modernas, garantizando que tu proyecto sea escalable, seguro y extremadamente rápido.
        </p>
      </article>
    </div>
  </section>
</template>

<style scoped>
/*=============== ABOUT ===============*/
.about__container {
  row-gap: 2.5rem;
}

.about__data {
  text-align: center;
}

.about__description {
  margin-bottom: var(--mb-1-5);
}

.about__list {
  display: grid;
  row-gap: .75rem;
  text-align: left;
  justify-content: center;
  margin-bottom: var(--mb-2);
}

.about__item {
  display: flex;
  align-items: center;
  column-gap: .5rem;
}

.about__item::before {
  content: '✓';
  color: var(--first-color);
  font-weight: bold;
}

.about__info-box {
  background-color: var(--container-color);
  padding: 2rem;
  border-radius: 1.5rem;
  border-left: 4px solid var(--first-color);
}

.about__subtitle {
  font-size: var(--h2-font-size);
  margin-bottom: var(--mb-1);
  color: var(--first-color);
}

.about__text {
  margin-bottom: var(--mb-1);
  line-height: 1.6;
}

@media screen and (min-width: 767px) {
  .about__container {
    grid-template-columns: repeat(2, 1fr);
    align-items: center;
  }

  .about__data {
    text-align: initial;
  }
}
</style>
