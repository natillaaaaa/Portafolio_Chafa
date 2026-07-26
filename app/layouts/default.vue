<script setup lang="ts">
const links = [
  { to: '/', label: 'Inicio' },
  { to: '/sobre-mi', label: 'Sobre mí' },
  { to: '/proyectos', label: 'Proyectos' },
  { to: '/blog', label: 'Blog' },
  { to: '/contacto', label: 'Contacto' }
]

const open = ref(false)
const route = useRoute()
watch(() => route.path, () => { open.value = false })
</script>

<template>
  <div class="layout">
    <header class="site-header">
      <div class="container header-inner">
        <NuxtLink to="/" class="brand">
          <span class="brand-mark">N</span>
          <span class="brand-name">Nathali Chacón</span>
        </NuxtLink>

        <nav class="nav" :class="{ open }">
          <NuxtLink
            v-for="link in links"
            :key="link.to"
            :to="link.to"
            class="nav-link"
            active-class="nav-link-active"
          >
            {{ link.label }}
          </NuxtLink>
        </nav>

        <button class="burger" :class="{ open }" aria-label="Abrir menú" @click="open = !open">
          <span /><span /><span />
        </button>
      </div>
    </header>

    <main class="site-main">
      <slot />
    </main>

    <footer class="site-footer">
      <div class="container footer-inner">
        <div class="footer-brand">
          <span class="brand-mark small">N</span>
          <div>
            <p class="footer-name">Nathali Chacón Murillo</p>
            <p class="footer-role">Desarrolladora Web · Apex &amp; Frontend</p>
          </div>
        </div>

        <ul class="footer-links">
          <li v-for="link in links" :key="link.to">
            <NuxtLink :to="link.to">{{ link.label }}</NuxtLink>
          </li>
        </ul>

        <div class="footer-contact">
          <a href="mailto:nathalichacon24@gmail.com">nathalichacon24@gmail.com</a>
          <a href="tel:+50686041107">+506 8604 1107</a>
          <span>Liberia, Guanacaste · Costa Rica</span>
        </div>
      </div>
      <div class="container">
        <p class="footer-bottom">
          © {{ new Date().getFullYear() }} Nathali Chacón Murillo · Universidad Nacional de Costa Rica
        </p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: blur(14px);
  background: rgba(13, 7, 20, 0.72);
  border-bottom: 1px solid var(--border);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 76px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
}

.brand-mark {
  width: 38px;
  height: 38px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-title);
  font-weight: 700;
  font-size: 1.1rem;
  background: linear-gradient(135deg, var(--purple-deep), var(--pink));
  color: #fff;
}

.brand-mark.small {
  width: 34px;
  height: 34px;
  font-size: 1rem;
}

.brand-name {
  font-family: var(--font-title);
  font-weight: 600;
  font-size: 1.08rem;
  letter-spacing: 0.01em;
}

.nav {
  display: flex;
  align-items: center;
  gap: 6px;
}

.nav-link {
  padding: 9px 16px;
  border-radius: 999px;
  font-size: 0.92rem;
  font-weight: 500;
  color: var(--text-muted);
  transition: color 0.2s ease, background 0.2s ease;
}

.nav-link:hover {
  color: var(--text);
  background: rgba(192, 132, 252, 0.08);
}

.nav-link-active {
  color: #fff;
  background: linear-gradient(120deg, var(--purple-deep), var(--purple));
}

.burger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 6px;
}

.burger span {
  width: 22px;
  height: 2px;
  background: var(--text);
  border-radius: 2px;
  transition: transform .2s ease, opacity .2s ease;
}

.site-main {
  flex: 1;
}

.site-footer {
  border-top: 1px solid var(--border);
  padding: 56px 0 24px;
  background: linear-gradient(180deg, transparent, rgba(109, 40, 217, 0.08));
}

.footer-inner {
  display: flex;
  flex-wrap: wrap;
  gap: 32px;
  justify-content: space-between;
  padding-bottom: 32px;
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.footer-name {
  color: var(--text);
  font-weight: 600;
  margin: 0;
}

.footer-role {
  font-size: 0.85rem;
  margin: 2px 0 0;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  gap: 6px 18px;
}

.footer-links a {
  font-size: 0.9rem;
  color: var(--text-muted);
}

.footer-links a:hover {
  color: var(--pink-soft);
}

.footer-contact {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.9rem;
  color: var(--text-muted);
}

.footer-contact a:hover {
  color: var(--pink-soft);
}

.footer-bottom {
  border-top: 1px solid var(--border);
  padding-top: 20px;
  font-size: 0.8rem;
  text-align: center;
}

@media (max-width: 780px) {
  .nav {
    position: fixed;
    top: 76px;
    left: 0;
    right: 0;
    flex-direction: column;
    align-items: stretch;
    background: rgba(13, 7, 20, 0.98);
    border-bottom: 1px solid var(--border);
    padding: 10px 20px 20px;
    transform: translateY(-8px);
    opacity: 0;
    pointer-events: none;
    transition: all .2s ease;
  }
  .nav.open {
    transform: translateY(0);
    opacity: 1;
    pointer-events: auto;
  }
  .nav-link {
    padding: 12px 16px;
  }
  .burger {
    display: flex;
  }
}
</style>
