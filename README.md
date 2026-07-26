# Portafolio Personal · Nathali Chacón Murillo

Sitio web personal estático desarrollado con **Nuxt 4**, como parte de la
Tarea 1 (Sitio Web Personal Estático).

- **Nombre:** Nathali Chacón Murillo
- **Universidad:** Universidad Nacional de Costa Rica
- **Número:** 8604 1107
- **Correo:** nathalichacon24@gmail.com
- **Ubicación:** Liberia, Guanacaste · Costa Rica
- **Idiomas:** Español (nativo) · Inglés (avanzado)

## 🔗 Sitio publicado

> **URL de Netlify:** `<COMPLETAR AQUÍ DESPUÉS DE PUBLICAR>`

## 📄 Páginas

| Página     | Ruta         |
|------------|--------------|
| Inicio     | `/`          |
| Sobre Mí   | `/sobre-mi`  |
| Proyectos  | `/proyectos` |
| Blog       | `/blog`      |
| Contacto   | `/contacto`  |

## 🧱 Estructura del proyecto

```
app/
 ├─ app.vue                # Punto de entrada, monta el layout y las páginas
 ├─ layouts/
 │   └─ default.vue        # Layout compartido: header + navegación + footer
 ├─ pages/
 │   ├─ index.vue           # Inicio
 │   ├─ sobre-mi.vue        # Sobre Mí
 │   ├─ proyectos.vue       # Proyectos
 │   ├─ blog.vue            # Blog
 │   └─ contacto.vue        # Contacto
 └─ assets/css/main.css     # Paleta y estilos globales
public/                     # Favicon y estáticos
nuxt.config.ts              # Configuración global (metadatos, fuentes, nitro)
netlify.toml                # Configuración de build para Netlify
```

## ✅ Requerimientos cumplidos

- Proyecto creado con `nuxi init` (plantilla minimal de Nuxt 4).
- 5 páginas: Inicio, Sobre Mí, Proyectos, Contacto y Blog.
- Navegación entre páginas con `<NuxtLink>` (en el header y footer del layout).
- `layouts/default.vue` con header y footer compartidos por todas las páginas.
- `useHead()` en cada página para título y meta descripción propios.
- Configuración lista para publicar en Netlify (`netlify.toml`, preset `netlify-static`).

## 💻 Cómo correr el proyecto localmente

```bash
# instalar dependencias
npm install

# entorno de desarrollo (http://localhost:3000)
npm run dev

# generar versión estática de producción (carpeta dist/)
npm run generate

# previsualizar la build generada
npx serve dist
```

> Nota: no se sube la carpeta `node_modules/` al Aula Virtual, tal como lo pide
> el enunciado (ver `.gitignore`).

## 🚀 Cómo publicar en Netlify

1. Subir este proyecto a un repositorio de GitHub.
2. Entrar a [https://app.netlify.com](https://app.netlify.com) e iniciar sesión.
3. **Add new site → Import an existing project** y conectar el repositorio de GitHub.
4. Configurar el build:
   - **Build command:** `npm run generate`
   - **Publish directory:** `dist`
5. Deploy site. Netlify entrega una URL pública (ej. `https://nombre-random.netlify.app`).
6. Copiar esa URL y pegarla en la sección **"Sitio publicado"** de este README
   antes de subir la tarea al Aula Virtual.

Alternativa rápida sin GitHub: arrastrar la carpeta `dist/` (generada con
`npm run generate`) directamente a [https://app.netlify.com/drop](https://app.netlify.com/drop).

## 🎨 Diseño

Paleta negro + morado con acentos rosados, tipografía combinando
`Playfair Display` (títulos, elegante) y `Poppins` (texto, moderna),
tarjetas con bordes suaves, degradados y esquinas redondeadas.
