<script setup lang="ts">
useHead({
  title: 'Blog',
  meta: [
    {
      name: 'description',
      content: 'Artículos y notas de Nathali Chacón Murillo sobre desarrollo web, Apex y bases de datos.'
    }
  ]
})

const posts = [
  {
    date: '2026-06-10',
    title: 'Cómo empecé a programar en Apex',
    excerpt:
      'Un repaso de mis primeros pasos con Salesforce y Apex, y por qué me llamó la atención este lenguaje.',
    tag: 'Apex'
  },
  {
    date: '2026-05-18',
    title: 'Buenas prácticas al diseñar sistemas para RRHH',
    excerpt:
      'Notas sobre cómo pensar la experiencia de usuario en sistemas internos de recursos humanos.',
    tag: 'UX'
  },
  {
    date: '2026-04-02',
    title: 'Nuxt 3 para portafolios estáticos',
    excerpt:
      'Por qué elegí Nuxt para construir este portafolio: rutas automáticas, layouts y despliegue sencillo.',
    tag: 'Nuxt'
  }
]

function formatDate(date: string) {
  return new Date(date).toLocaleDateString('es-CR', { day: '2-digit', month: 'long', year: 'numeric' })
}
</script>

<template>
  <section class="section blog-hero">
    <div class="container">
      <span class="eyebrow">Blog</span>
      <h1>Notas y aprendizajes</h1>
      <p class="lead">Aquí comparto ideas sobre desarrollo web, Apex, bases de datos y diseño de interfaces.</p>
    </div>
  </section>

  <section class="section blog-section">
    <div class="container blog-list">
      <article v-for="post in posts" :key="post.title" class="card blog-card">
        <span class="tag">{{ post.tag }}</span>
        <h2>{{ post.title }}</h2>
        <p>{{ post.excerpt }}</p>
        <time :datetime="post.date">{{ formatDate(post.date) }}</time>
      </article>
    </div>
  </section>
</template>

<style scoped>
.blog-hero {
  padding-bottom: 20px;
}

.blog-hero h1 {
  font-size: clamp(2rem, 4vw, 2.8rem);
  margin: 14px 0 16px;
}

.lead {
  max-width: 560px;
}

.blog-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.blog-card {
  display: flex;
  flex-direction: column;
  gap: 10px;
  align-items: flex-start;
}

.blog-card h2 {
  font-size: 1.3rem;
  position: relative;
}

.blog-card p {
  position: relative;
}

.blog-card time {
  font-size: 0.82rem;
  color: var(--purple-light);
  position: relative;
}
</style>
