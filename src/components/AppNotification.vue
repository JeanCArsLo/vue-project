<script setup>
defineProps({
  show: {
    type: Boolean,
    default: false
  },
  message: {
    type: String,
    default: '¡Mensaje enviado con éxito!'
  }
})
</script>

<template>
  <div class="notification" :class="{ 'show-notification': show }">
    <div class="notification__content">
      <span class="notification__icon">✔</span>
      <p class="notification__message">{{ message }}</p>
    </div>
  </div>
</template>

<style scoped>
/*=============== NOTIFICATION ===============*/
.notification {
  position: fixed;
  top: -100px;
  right: 2rem;
  background-color: var(--container-color);
  padding: 1.25rem 2rem;
  border-radius: 1rem;
  border: 1px solid var(--first-color);
  box-shadow: 0 8px 24px hsla(210, 100%, 60%, 0.2);
  z-index: var(--z-fixed);
  transition: .5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.notification__content {
  display: flex;
  align-items: center;
  column-gap: 1rem;
}

.notification__icon {
  width: 30px;
  height: 30px;
  background-color: var(--first-color);
  color: #fff;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
}

.notification__message {
  color: var(--title-color);
  font-weight: var(--font-medium);
}

/* Show Notification */
.show-notification {
  top: 2rem;
}
</style>
