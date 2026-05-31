<template>
  <section class="hero section" id="hero">
    <article class="hero__container container grid">
      <div class="hero__data">
        <h1 class="hero__title">Impulsa tu Presencia Digital al <br> Siguiente Nivel</h1>
        <p class="hero__description">
          Creamos experiencias digitales de alto impacto que convierten visitantes en clientes leales. Diseño moderno, rápido y optimizado para los motores de búsqueda más exigentes.
        </p>
        <a href="#contact" class="button">Empieza Ahora</a>
      </div>
      <div class="hero__content-extra">
        <p class="hero__tagline">Innovación • Velocidad • Resultados</p>
      </div>
    </article>
  </section>
</template>

<style scoped>
/*=============== HERO ===============*/
.hero__container {
  row-gap: 3rem;
  padding-top: 2rem;
}

.hero__data {
  text-align: center;
}

.hero__title {
  font-size: var(--biggest-font-size);
  margin-bottom: var(--mb-1-5);
}

.hero__description {
  margin-bottom: var(--mb-2-5);
}

.hero__content-extra {
  text-align: center;
  padding: 1.5rem;
  background: linear-gradient(135deg, var(--container-color), var(--body-color));
  border-radius: 1rem;
  border: 1px solid var(--border-color);
}

.hero__tagline {
  font-size: var(--h3-font-size);
  color: var(--first-color);
  font-weight: var(--font-semi-bold);
  letter-spacing: 2px;
  text-transform: uppercase;
}

/*=============== BUTTONS ===============*/
.button {
  display: inline-block;
  background-color: var(--first-color);
  color: #fff;
  padding: 1rem 2rem;
  border-radius: .5rem;
  font-weight: var(--font-medium);
  transition: .3s;
  cursor: pointer;
}

.button:hover {
  background-color: var(--first-color-alt);
  transform: translateY(-3px);
}

@media screen and (min-width: 767px) {
  .hero__container {
    grid-template-columns: repeat(2, 1fr);
    align-items: center;
  }

  .hero__data {
    text-align: initial;
  }
}
</style>
