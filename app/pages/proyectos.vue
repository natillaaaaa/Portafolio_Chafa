<script setup lang="ts">
useHead({
  title: 'Proyectos',
  meta: [
    {
      name: 'description',
      content:
        'Proyectos de Nathali Chacón Murillo: sistemas web de recursos humanos, contabilidad y desarrollo Apex sobre Salesforce.'
    }
  ]
})

const projects = [
  {
    title: 'Sistema de gestión de RRHH',
    description:
      'Aplicación web para el control de personal, vacaciones y expedientes de colaboradores, con una interfaz sencilla para el equipo administrativo.',
    tags: ['Apex', 'Salesforce', 'Base de datos']
  },
  {
    title: 'Módulo de control contable',
    description:
      'Herramienta para el registro de movimientos contables y generación de reportes básicos, pensada para pequeñas empresas.',
    tags: ['JavaScript', 'Base de datos', 'UI/UX']
  },
  {
    title: 'Portafolio personal',
    description:
      'Este mismo sitio: un portafolio estático construido con Nuxt, con rutas automáticas, layout compartido y metadatos por página.',
    tags: ['Nuxt', 'Vue', 'CSS']
  },
  {
    title: 'Panel de indicadores internos',
    description:
      'Interfaz para visualizar indicadores de procesos internos de una organización, con tarjetas resumen y navegación simple.',
    tags: ['Frontend', 'JavaScript', 'Diseño UI']
  }
]
</script>

<template>
  <section class="section projects-hero">
    <div class="container">
      <span class="eyebrow">Proyectos</span>
      <h1>Cosas en las que he trabajado</h1>
      <p class="lead">
        Una selección de proyectos relacionados con desarrollo Apex, sistemas de recursos humanos,
        contabilidad y aplicaciones frontend.
      </p>
    </div>
  </section>

  <section class="section projects-section">
    <div class="container projects-grid">
      <article v-for="project in projects" :key="project.title" class="card project-card">
        <h2>{{ project.title }}</h2>
        <p>{{ project.description }}</p>
        <ul class="project-tags">
          <li v-for="tag in project.tags" :key="tag" class="tag">{{ tag }}</li>
        </ul>
      </article>
    </div>
  </section>
</template>

<style scoped>
.projects-hero {
  padding-bottom: 20px;
}

.projects-hero h1 {
  font-size: clamp(2rem, 4vw, 2.8rem);
  margin: 14px 0 16px;
}

.lead {
  max-width: 560px;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.project-card h2 {
  font-size: 1.35rem;
  margin-bottom: 12px;
  position: relative;
}

.project-card p {
  margin-bottom: 20px;
  position: relative;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  position: relative;
}

@media (max-width: 800px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>
