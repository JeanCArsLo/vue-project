<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isMenuOpen = ref(false)
const isHeaderScrolled = ref(false)
const activeLink = ref('hero')

const navLinks = [
  { id: 'hero', name: 'Inicio' },
  { id: 'benefits', name: 'Beneficios' },
  { id: 'about', name: 'Nosotros' },
  { id: 'contact', name: 'Contacto' },
]

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleScroll = () => {
  // Change background header
  isHeaderScrolled.value = window.scrollY >= 50

  // Scroll sections active link
  const scrollY = window.pageYOffset
  const sections = document.querySelectorAll('section[id]')
  
  sections.forEach(current => {
    const sectionHeight = current.offsetHeight
    const sectionTop = current.offsetTop - 58
    const sectionId = current.getAttribute('id')

    if (scrollY > sectionTop && scrollY <= sectionTop + sectionHeight) {
      activeLink.value = sectionId
    }
  })
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <header class="header" :class="{ 'scroll-header': isHeaderScrolled }">
    <nav class="nav container">
      <a href="#hero" class="nav__logo" @click="closeMenu">Nex<span>Gen</span></a>

      <div class="nav__menu" :class="{ 'show-menu': isMenuOpen }" id="nav-menu">
        <ul class="nav__list">
          <li v-for="link in navLinks" :key="link.id" class="nav__item">
            <a 
              :href="`#${link.id}`" 
              class="nav__link" 
              :class="{ 'active-link': activeLink === link.id }"
              @click="closeMenu"
            >
              {{ link.name }}
            </a>
          </li>
        </ul>

        <div class="nav__close" id="nav-close" @click="toggleMenu">
          <i class="close-icon">&times;</i>
        </div>
      </div>

      <div class="nav__toggle" id="nav-toggle" @click="toggleMenu">
        <i class="menu-icon">&#9776;</i>
      </div>
    </nav>
  </header>
</template>

<style scoped>
/*=============== HEADER & NAV ===============*/
.header {
  width: 100%;
  background-color: var(--body-color);
  position: fixed;
  top: 0;
  left: 0;
  z-index: var(--z-fixed);
  transition: .4s;
}

.scroll-header {
  box-shadow: 0 1px 4px hsla(210, 4%, 15%, .1);
}

.nav {
  height: var(--header-height);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav__logo {
  color: var(--title-color);
  font-weight: var(--font-semi-bold);
  font-size: 1.25rem;
}

.nav__logo span {
  color: var(--first-color);
}

@media screen and (max-width: 767px) {
  .nav__menu {
    position: fixed;
    background-color: var(--container-color);
    top: -100%;
    left: 0;
    width: 100%;
    padding: 4rem 0 3rem;
    transition: .4s;
    box-shadow: 0 4px 12px hsla(210, 20%, 4%, .2);
    border-radius: 0 0 1.5rem 1.5rem;
  }
}

.nav__list {
  display: flex;
  flex-direction: column;
  align-items: center;
  row-gap: 2rem;
}

.nav__link {
  color: var(--title-color);
  font-weight: var(--font-medium);
  transition: .3s;
}

.nav__link:hover {
  color: var(--first-color);
}

.nav__close {
  position: absolute;
  top: 1rem;
  right: 1.5rem;
  font-size: 2rem;
  cursor: pointer;
  color: var(--title-color);
}

.nav__toggle {
  font-size: 1.5rem;
  cursor: pointer;
  color: var(--title-color);
}

/* Show menu */
.show-menu {
  top: 0;
}

/* Active link */
.active-link {
  color: var(--first-color);
}

@media screen and (min-width: 767px) {
  .nav {
    column-gap: 3rem;
  }
  .nav__toggle, .nav__close {
    display: none;
  }
  .nav__list {
    flex-direction: row;
    column-gap: 3rem;
  }
  .nav__menu {
    margin-left: auto;
  }
}
</style>
