<script setup>
import { ref } from 'vue'
import TheHeader from './components/TheHeader.vue'
import HeroSection from './components/HeroSection.vue'
import BenefitsSection from './components/BenefitsSection.vue'
import AboutSection from './components/AboutSection.vue'
import ContactSection from './components/ContactSection.vue'
import TheFooter from './components/TheFooter.vue'
import AppNotification from './components/AppNotification.vue'

const showNotification = ref(false)

const handleFormSubmitted = () => {
  showNotification.value = true
  
  // Hide notification after 3 seconds
  setTimeout(() => {
    showNotification.value = false
  }, 3000)
}
</script>

<template>
  <TheHeader />

  <main class="main">
    <HeroSection />
    <BenefitsSection />
    <AboutSection />
    <ContactSection @form-submitted="handleFormSubmitted" />
  </main>

  <TheFooter />

  <AppNotification 
    :show="showNotification" 
    message="¡Mensaje enviado con éxito! Nos contactaremos pronto."
  />
</template>

<style>
/* Global styles for main container if needed */
.main {
  overflow: hidden; /* For animations or long content */
}
</style>
