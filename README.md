# Advance Coat — Landing Resina Epoxi Cristal

Landing page de alta conversión para vender la Resina Epoxi Cristal de Advance Coat. Apuntada a artesanas que hacen llaveros, aros, dijes y accesorios con resina.

**Stack:** Vite + React + Tailwind CSS + Framer Motion + Lucide Icons

---

## 🚀 Cómo correrla en tu máquina (local)

Requisitos: tener [Node.js](https://nodejs.org/) instalado (versión 18 o superior).

```bash
# 1. Instalar dependencias
npm install

# 2. Levantar servidor de desarrollo
npm run dev

# 3. Abrir en el navegador
# http://localhost:5173
```

Para generar el build de producción:

```bash
npm run build
```

Los archivos compilados van a la carpeta `dist/`.

---

## 📤 Cómo subirla a GitHub

### Si todavía no tenés una cuenta en GitHub

1. Crear cuenta en [github.com](https://github.com).
2. Instalar [Git](https://git-scm.com/downloads) en tu compu si no lo tenés.

### Subir el proyecto

```bash
# 1. Inicializar repo
git init
git add .
git commit -m "Primera versión de la landing"

# 2. Crear un repo nuevo en GitHub (sin README, sin .gitignore, sin licencia)
# Te van a dar una URL tipo: https://github.com/TU-USUARIO/advance-coat-landing.git

# 3. Conectar y pushear
git branch -M main
git remote add origin https://github.com/TU-USUARIO/advance-coat-landing.git
git push -u origin main
```

---

## 🌐 Cómo deployar en Vercel (gratis)

1. Ir a [vercel.com](https://vercel.com) y crearte una cuenta con tu GitHub.
2. Click en **"Add New..." → "Project"**.
3. Seleccionar el repo `advance-coat-landing`.
4. **Vercel detecta automáticamente que es Vite** — no hace falta tocar nada en la configuración. Solo apretar **"Deploy"**.
5. En ~2 minutos la landing está online en una URL tipo `advance-coat-landing.vercel.app`.

### Conectar un dominio propio (ej: `resina.advancecoat.com.ar`)

1. En el dashboard de Vercel, ir al proyecto → **Settings → Domains**.
2. Agregar el dominio que quieras (subdominio o dominio nuevo).
3. Vercel te da unos registros DNS (CNAME o A) para configurar en el panel de tu dominio.
4. Esperar la propagación DNS (entre 5 min y 24hs).

---

## 🔧 Cómo editar contenido

### Cambiar links de compra

Los links de compra están definidos como constantes al principio de cada componente que los usa. Buscá la variable `PRODUCT_URL` o `STORE_URL` en:

- `src/components/Navbar.jsx`
- `src/components/Hero.jsx`
- `src/components/Presentations.jsx`
- `src/components/FinalCTA.jsx`

### Cambiar testimonios

Editar el array `testimonials` en `src/components/SocialProof.jsx`.

### Cambiar preguntas frecuentes

Editar el array `faqs` en `src/components/FAQ.jsx`.

### Cambiar colores de marca

Editar `tailwind.config.js` → sección `colors`.

### Cambiar imágenes

Reemplazar los archivos en `public/images/` manteniendo el mismo nombre.

---

## 📁 Estructura de archivos

```
advance-coat-landing/
├── public/
│   └── images/              ← Todas las imágenes (logos, productos, trabajos)
├── src/
│   ├── components/          ← Un componente por sección
│   │   ├── TopBar.jsx
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── BenefitsStrip.jsx
│   │   ├── WhatIsResin.jsx
│   │   ├── Gallery.jsx
│   │   ├── WhyAdvanceCoat.jsx
│   │   ├── TechSpecs.jsx
│   │   ├── Presentations.jsx
│   │   ├── HowToUse.jsx
│   │   ├── SocialProof.jsx
│   │   ├── FAQ.jsx
│   │   ├── FinalCTA.jsx
│   │   ├── Footer.jsx
│   │   └── WhatsAppFloat.jsx
│   ├── App.jsx              ← Orquesta todos los componentes
│   ├── main.jsx             ← Entry point de React
│   └── index.css            ← Estilos globales + Tailwind
├── index.html               ← HTML base con meta tags SEO
├── tailwind.config.js       ← Configuración de paleta y fuentes
├── postcss.config.js
├── vite.config.js
├── package.json
└── .gitignore
```

---

## 💡 Notas

- **Idioma:** español rioplatense argentino (vos, podés, querés).
- **Mobile-first:** diseñada pensando en celular primero.
- **SEO:** meta tags configurados en `index.html`. Para mejorarlo, agregar sitemap y schema.org markup más adelante.
- **Performance:** imágenes con `loading="lazy"` donde corresponde. Para producción real, convertir imágenes pesadas a WebP.

---

© Advance Coat — Resinas Epoxi · Industria Argentina
