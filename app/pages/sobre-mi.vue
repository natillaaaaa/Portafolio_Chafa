<script setup lang="ts">
useHead({
  title: 'Sobre mí',
  meta: [
    {
      name: 'description',
      content:
        'Conoce a Nathali Chacón Murillo: estudiante de la Universidad Nacional de Costa Rica, desarrolladora Apex y frontend, ubicada en Liberia, Guanacaste.'
    }
  ]
})

const skills = [
  { name: 'Apex (Salesforce)', level: 90 },
  { name: 'JavaScript', level: 88 },
  { name: 'Bases de datos', level: 85 },
  { name: 'HTML / CSS', level: 90 },
  { name: 'Vue / Nuxt', level: 75 },
  { name: 'Sistemas de RRHH y Contabilidad', level: 80 }
]

const info = [
  { label: 'Nombre', value: 'Nathali Chacón Murillo' },
  { label: 'Universidad', value: 'Universidad Nacional de Costa Rica' },
  { label: 'Ubicación', value: 'Liberia, Guanacaste · Costa Rica' },
  { label: 'Idiomas', value: 'Español (nativo) · Inglés (avanzado)' }
]
</script>

<template>
  <section class="section about-hero">
    <div class="container about-grid">
      <div>
        <span class="eyebrow">Sobre mí</span>
        <h1>Un poco de mi historia</h1>
        <p class="about-text">
          Soy Nathali, desarrolladora web y estudiante de la Universidad Nacional de Costa Rica.
          Me especializo en <strong>Apex</strong> para el ecosistema Salesforce y en
          <strong>desarrollo frontend con JavaScript</strong>, además de trabajar cómodamente con
          distintos motores de <strong>bases de datos</strong>.
        </p>
        <p class="about-text">
          He desarrollado soluciones web orientadas a procesos de <strong>recursos humanos</strong>
          y <strong>contabilidad</strong>, buscando siempre interfaces claras, modernas y fáciles de
          usar. Me gusta cuidar tanto la lógica detrás de cada sistema como el diseño que ve la
          persona usuaria final.
        </p>
      </div>

      <div class="info-card card">
        <ul class="info-list">
          <li v-for="item in info" :key="item.label">
            <span class="info-label">{{ item.label }}</span>
            <span class="info-value">{{ item.value }}</span>
          </li>
        </ul>
      </div>
    </div>
  </section>

  <section class="section">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Habilidades</span>
        <h2>Con qué trabajo día a día</h2>
      </div>

      <div class="skills-list">
        <div v-for="skill in skills" :key="skill.name" class="skill-row">
          <div class="skill-top">
            <span>{{ skill.name }}</span>
            <span class="skill-percent">{{ skill.level }}%</span>
          </div>
          <div class="skill-bar">
            <div class="skill-bar-fill" :style="{ width: skill.level + '%' }" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-hero {
  padding-top: 72px;
}

.about-grid {
  display: grid;
  grid-template-columns: 1.3fr 0.9fr;
  gap: 48px;
  align-items: start;
}

.about-hero h1 {
  font-size: clamp(2rem, 4vw, 2.8rem);
  margin: 14px 0 22px;
}

.about-text {
  margin-bottom: 16px;
  max-width: 560px;
}

.info-list {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.info-list li {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.info-label {
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--pink-soft);
  font-weight: 600;
}

.info-value {
  color: var(--text);
  font-weight: 500;
}

.skills-list {
  display: flex;
  flex-direction: column;
  gap: 22px;
  max-width: 640px;
}

.skill-top {
  display: flex;
  justify-content: space-between;
  font-size: 0.92rem;
  margin-bottom: 8px;
  color: var(--text);
}

.skill-percent {
  color: var(--purple-light);
  font-weight: 600;
}

.skill-bar {
  height: 8px;
  border-radius: 999px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  overflow: hidden;
}

.skill-bar-fill {
  height: 100%;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--purple-deep), var(--purple-light), var(--pink));
}

@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
}
</style>
