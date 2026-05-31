<script setup>
import { reactive, ref } from 'vue'

const emit = defineEmits(['form-submitted'])

const form = reactive({
  name: '',
  email: '',
  phone: '',
  projectType: '',
  password: ''
})

const errors = reactive({
  name: '',
  email: '',
  phone: '',
  projectType: '',
  password: ''
})

const isSubmitting = ref(false)

const validateField = (field) => {
  errors[field] = ''
  
  if (field === 'name') {
    if (form.name.trim().length < 3) {
      errors.name = 'El nombre debe tener al menos 3 caracteres.'
    }
  }

  if (field === 'email') {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!emailRegex.test(form.email)) {
      errors.email = 'Introduce un correo electrónico válido.'
    }
  }

  if (field === 'phone') {
    if (form.phone.trim().length < 9) {
      errors.phone = 'El teléfono debe tener al menos 9 dígitos.'
    }
  }

  if (field === 'projectType') {
    if (!form.projectType) {
      errors.projectType = 'Por favor, selecciona un tipo de proyecto.'
    }
  }

  if (field === 'password') {
    if (form.password.length < 6) {
      errors.password = 'El código PIN debe tener al menos 6 caracteres.'
    }
  }
}

const handleSubmit = () => {
  // Validate all fields
  Object.keys(form).forEach(validateField)

  const hasErrors = Object.values(errors).some(error => error !== '')

  if (!hasErrors) {
    isSubmitting.value = true
    
    // Simulate API call
    setTimeout(() => {
      emit('form-submitted')
      
      // Reset form (optional, since the original reloaded the page)
      // For a better SPA experience, we just show notification
      isSubmitting.value = false
      Object.keys(form).forEach(key => form[key] = '')
    }, 2000)
  }
}

const handlePhoneInput = (e) => {
  form.phone = e.target.value.replace(/[^0-9+ ]/g, '')
  validateField('phone')
}
</script>

<template>
  <section class="contact section" id="contact">
    <h2 class="section__title">Contáctanos</h2>
    <div class="contact__container container">
      <form @submit.prevent="handleSubmit" class="contact__form" id="contact-form" novalidate>
        <div class="contact__group">
          <div class="contact__box">
            <label for="name" class="contact__label">Nombre Completo</label>
            <input 
              v-model="form.name"
              @input="validateField('name')"
              type="text" 
              id="name" 
              placeholder="Escribe tu nombre completo" 
              class="contact__input"
              :class="{ 'invalid': errors.name }"
              required
            >
            <span class="contact__error" :style="{ display: errors.name ? 'block' : 'none' }">{{ errors.name }}</span>
          </div>
          
          <div class="contact__box">
            <label for="email" class="contact__label">Correo Electrónico</label>
            <input 
              v-model="form.email"
              @input="validateField('email')"
              type="email" 
              id="email" 
              placeholder="Escribe tu correo electrónico" 
              class="contact__input"
              :class="{ 'invalid': errors.email }"
              required
            >
            <span class="contact__error" :style="{ display: errors.email ? 'block' : 'none' }">{{ errors.email }}</span>
          </div>
        </div>

        <div class="contact__group">
          <div class="contact__box">
            <label for="phone" class="contact__label">Teléfono</label>
            <input 
              :value="form.phone"
              @input="handlePhoneInput"
              type="tel" 
              id="phone" 
              placeholder="+593 00 000 0000" 
              class="contact__input"
              :class="{ 'invalid': errors.phone }"
              inputmode="numeric" 
              pattern="[0-9+ ]*" 
              required
            >
            <span class="contact__error" :style="{ display: errors.phone ? 'block' : 'none' }">{{ errors.phone }}</span>
          </div>

          <div class="contact__box">
            <label for="project-type" class="contact__label">Tipo de Proyecto</label>
            <select 
              v-model="form.projectType"
              @change="validateField('projectType')"
              id="project-type" 
              class="contact__input"
              :class="{ 'invalid': errors.projectType }"
              required
            >
              <option value="" disabled selected>Selecciona una opción</option>
              <option value="web">Desarrollo Web</option>
              <option value="ui">Diseño UI/UX</option>
              <option value="seo">Optimización SEO</option>
            </select>
            <span class="contact__error" :style="{ display: errors.projectType ? 'block' : 'none' }">{{ errors.projectType }}</span>
          </div>
        </div>

        <div class="contact__box">
          <label for="password" class="contact__label">Código de Seguridad (PIN Personal)</label>
          <input 
            v-model="form.password"
            @input="validateField('password')"
            type="password" 
            id="password" 
            placeholder="Mínimo 6 caracteres" 
            class="contact__input"
            :class="{ 'invalid': errors.password }"
            required
          >
          <span class="contact__error" :style="{ display: errors.password ? 'block' : 'none' }">{{ errors.password }}</span>
        </div>

        <button 
          type="submit" 
          class="button contact__button"
          :disabled="isSubmitting"
          :style="{ opacity: isSubmitting ? '0.5' : '1' }"
        >
          {{ isSubmitting ? 'Enviando...' : 'Enviar Mensaje' }}
        </button>
      </form>
    </div>
  </section>
</template>

<style scoped>
/*=============== CONTACT ===============*/
.contact__container {
  background-color: var(--container-color);
  padding: 2.5rem 1.5rem;
  border-radius: 1.5rem;
}

.contact__form {
  display: grid;
  row-gap: 1.5rem;
}

.contact__group {
  display: grid;
  row-gap: 1.5rem;
}

.contact__box {
  display: grid;
  row-gap: .5rem;
}

.contact__label {
  font-size: var(--small-font-size);
  color: var(--title-color);
  margin-left: .5rem;
}

.contact__input {
  width: 100%;
  background-color: var(--input-color);
  color: var(--text-color);
  padding: 1.25rem;
  border-radius: .75rem;
  border: 1px solid var(--border-color);
  transition: .3s;
}

.contact__input::placeholder {
  color: var(--text-color-light);
}

.contact__input:focus {
  border-color: var(--first-color);
}

.contact__error {
  font-size: var(--smaller-font-size);
  color: #ff4d4d;
  margin-top: .25rem;
  margin-left: .5rem;
}

.invalid {
  border-color: #ff4d4d !important;
}

.contact__button {
  width: 100%;
  border: none;
  display: inline-block;
  background-color: var(--first-color);
  color: #fff;
  padding: 1rem 2rem;
  border-radius: .5rem;
  font-weight: var(--font-medium);
  transition: .3s;
  cursor: pointer;
}

.contact__button:hover {
  background-color: var(--first-color-alt);
  transform: translateY(-3px);
}

@media screen and (min-width: 576px) {
  .contact__group {
    grid-template-columns: repeat(2, 1fr);
    column-gap: 1.5rem;
  }
}
</style>
