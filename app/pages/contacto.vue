<script setup lang="ts">
useHead({
  title: 'Contacto',
  meta: [
    {
      name: 'description',
      content: 'Escríbele a Nathali Chacón Murillo por correo o teléfono. Ubicada en Liberia, Guanacaste, Costa Rica.'
    }
  ]
})

const channels = [
  { label: 'Correo', value: 'nathalichacon24@gmail.com', href: 'mailto:nathalichacon24@gmail.com' },
  { label: 'Teléfono', value: '+506 8604 1107', href: 'tel:+50686041107' },
  { label: 'Ubicación', value: 'Liberia, Guanacaste · Costa Rica', href: null }
]

const form = reactive({ name: '', email: '', message: '' })
const sent = ref(false)

function submitForm() {
  sent.value = true
}
</script>

<template>
  <section class="section contact-section">
    <div class="container contact-grid">
      <div>
        <span class="eyebrow">Contacto</span>
        <h1>Hablemos</h1>
        <p class="lead">
          ¿Tienes un proyecto en mente o alguna consulta? Con gusto te respondo por cualquiera de
          estos medios.
        </p>

        <ul class="channels">
          <li v-for="ch in channels" :key="ch.label" class="channel-item">
            <span class="channel-label">{{ ch.label }}</span>
            <a v-if="ch.href" :href="ch.href" class="channel-value">{{ ch.value }}</a>
            <span v-else class="channel-value">{{ ch.value }}</span>
          </li>
        </ul>
      </div>

      <form class="card contact-form" @submit.prevent="submitForm">
        <h2>Enviar un mensaje</h2>

        <label class="field">
          <span>Nombre</span>
          <input v-model="form.name" type="text" placeholder="Tu nombre" required />
        </label>

        <label class="field">
          <span>Correo</span>
          <input v-model="form.email" type="email" placeholder="tucorreo@ejemplo.com" required />
        </label>

        <label class="field">
          <span>Mensaje</span>
          <textarea v-model="form.message" rows="4" placeholder="Contame en qué te puedo ayudar" required />
        </label>

        <button type="submit" class="btn btn-primary">Enviar mensaje</button>
        <p v-if="sent" class="sent-msg">
          ¡Gracias por escribir! Este formulario es de demostración: para contactarme directamente
          usá el correo <a href="mailto:nathalichacon24@gmail.com">nathalichacon24@gmail.com</a>.
        </p>
      </form>
    </div>
  </section>
</template>

<style scoped>
.contact-section {
  padding-top: 72px;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1.1fr;
  gap: 48px;
  align-items: start;
}

.contact-section h1 {
  font-size: clamp(2rem, 4vw, 2.8rem);
  margin: 14px 0 16px;
}

.lead {
  max-width: 480px;
  margin-bottom: 32px;
}

.channels {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.channel-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.channel-label {
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--pink-soft);
  font-weight: 600;
}

.channel-value {
  color: var(--text);
  font-weight: 500;
}

a.channel-value:hover {
  color: var(--purple-light);
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.contact-form h2 {
  font-size: 1.4rem;
  margin-bottom: 4px;
  position: relative;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.88rem;
  color: var(--text-muted);
  position: relative;
}

.field input,
.field textarea {
  font-family: var(--font-body);
  padding: 12px 14px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border);
  background: rgba(13, 7, 20, 0.6);
  color: var(--text);
  resize: vertical;
}

.field input:focus,
.field textarea:focus {
  outline: none;
  border-color: var(--purple-light);
}

.sent-msg {
  font-size: 0.85rem;
  color: var(--purple-light);
  position: relative;
}

.sent-msg a {
  text-decoration: underline;
}

@media (max-width: 900px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
}
</style>
