<script setup lang="ts">
useHead({
  title: 'Inicio',
  meta: [
    {
      name: 'description',
      content:
        'Bienvenida al portafolio de Nathali Chacón Murillo, desarrolladora web frontend y Apex, estudiante de la Universidad Nacional de Costa Rica.'
    }
  ]
})

const stack = ['Apex (Salesforce)', 'JavaScript', 'Vue / Nuxt', 'Bases de datos', 'HTML & CSS', 'Sistemas de RRHH y Contabilidad']
</script>

<template>
  <section class="hero">
    <div class="container hero-inner">
      <div class="hero-copy">
        <span class="eyebrow">Portafolio personal</span>
        <h1>
          Hola, soy <span class="gradient-text">Nathali Chacón Murillo</span>
        </h1>
        <p class="hero-lead">
          Desarrolladora web enfocada en <strong>frontend con JavaScript</strong>, desarrollo en
          <strong>Apex</strong> y bases de datos, con experiencia construyendo soluciones para
          <strong>recursos humanos y contabilidad</strong>. Estudiante de la Universidad Nacional de
          Costa Rica.
        </p>
        <div class="hero-actions">
          <NuxtLink to="/proyectos" class="btn btn-primary">Ver proyectos</NuxtLink>
          <NuxtLink to="/contacto" class="btn btn-ghost">Contactarme</NuxtLink>
        </div>
        <ul class="hero-meta">
          <li>📍 Liberia, Guanacaste · Costa Rica</li>
          <li>🗣️ Español (nativo) · Inglés (avanzado)</li>
        </ul>
      </div>

      <div class="hero-visual" aria-hidden="true">
        <div class="orb orb-1" />
        <div class="orb orb-2" />
        <div class="hero-card">
          <span class="hero-card-mark">N</span>
          <p class="hero-card-title">Nathali Chacón Murillo</p>
          <p class="hero-card-sub">Universidad Nacional de Costa Rica</p>
        </div>
      </div>
    </div>
  </section>

  <section class="section">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Lo que sé hacer</span>
        <h2>Tecnologías y áreas en las que trabajo</h2>
      </div>
      <div class="stack-grid">
        <div v-for="item in stack" :key="item" class="stack-chip">
          {{ item }}
        </div>
      </div>
    </div>
  </section>

  <section class="section cta-section">
    <div class="container cta-card card">
      <div>
        <h2>¿Buscas a alguien para tu próximo proyecto?</h2>
        <p>Con gusto conversamos sobre tu idea, sistema o página web.</p>
      </div>
      <NuxtLink to="/contacto" class="btn btn-primary">Escribime</NuxtLink>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding: 88px 0 40px;
  position: relative;
  overflow: hidden;
}

.hero-inner {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 48px;
  align-items: center;
}

.hero-copy h1 {
  font-size: clamp(2.2rem, 5vw, 3.4rem);
  margin: 14px 0 20px;
}

.hero-lead {
  font-size: 1.05rem;
  max-width: 520px;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin: 30px 0 26px;
}

.hero-meta {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.9rem;
  color: var(--text-muted);
}

.hero-visual {
  position: relative;
  min-height: 340px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(2px);
  opacity: 0.55;
}

.orb-1 {
  width: 260px;
  height: 260px;
  background: radial-gradient(circle, var(--purple), transparent 70%);
  top: -20px;
  right: 10px;
}

.orb-2 {
  width: 180px;
  height: 180px;
  background: radial-gradient(circle, var(--pink), transparent 70%);
  bottom: -10px;
  left: 20px;
}

.hero-card {
  position: relative;
  z-index: 1;
  width: 260px;
  padding: 36px 24px;
  border-radius: var(--radius-lg);
  background: linear-gradient(180deg, rgba(26, 16, 39, 0.9), rgba(13, 7, 20, 0.9));
  border: 1px solid var(--border);
  text-align: center;
  box-shadow: 0 30px 60px -20px rgba(147, 51, 234, 0.45);
}

.hero-card-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 68px;
  height: 68px;
  border-radius: 22px;
  font-family: var(--font-title);
  font-size: 1.9rem;
  font-weight: 700;
  color: #fff;
  background: linear-gradient(135deg, var(--purple-deep), var(--pink));
  margin-bottom: 16px;
}

.hero-card-title {
  color: var(--text);
  font-weight: 600;
  margin: 0;
}

.hero-card-sub {
  font-size: 0.82rem;
  margin-top: 6px;
}

.stack-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.stack-chip {
  padding: 12px 20px;
  border-radius: 999px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  font-size: 0.9rem;
  color: var(--text);
}

.cta-card {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.cta-card h2 {
  font-size: 1.7rem;
  margin-bottom: 8px;
}

@media (max-width: 900px) {
  .hero-inner {
    grid-template-columns: 1fr;
  }
  .hero-visual {
    order: -1;
    min-height: 240px;
  }
}
</style>
