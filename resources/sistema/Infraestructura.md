# 🎌 Kamidex

Kamidex es una aplicación web responsive orientada a dispositivos móviles que permite llevar un control y seguimiento de animes:

- ✅ Vistos
- ⏳ Pendientes
- ❌ No vistos

El objetivo es ofrecer una experiencia simple, rápida y moderna para organizar y visualizar el progreso de consumo de anime.

---

# 🚀 Stack Tecnológico

## Backend
- Laravel

## Frontend
- Vue 3
- Inertia.js
- Vite
- Tailwind CSS

## Lenguaje
- JavaScript (sin TypeScript)

---

# 🧠 Arquitectura General

El proyecto sigue la arquitectura basada en **Inertia.js**, donde:

- Laravel actúa como backend (rutas, lógica, API)
- Vue maneja toda la interfaz
- Blade solo sirve como contenedor base

---

# 📁 Estructura del Proyecto
resources/
├── js/
│ ├── app.js
│ ├── Pages/
│ │ └── Home.vue
│ ├── Components/
│ ├── Layouts/
│ └── Composables/
│
└── views/
└── app.blade.php


---

# 🔄 Flujo de la Aplicación
Ruta Laravel
↓
Inertia::render()
↓
app.blade.php
↓
app.js (Vue + Inertia)
↓
Página Vue (Pages/*.vue)

---

#🎨 Frontend
Tailwind CSS

Se utiliza para estilos rápidos y responsive:

- Mobile First
- Clases utilitarias
- Diseño moderno

---

#📱 Enfoque Responsive

Kamidex está diseñado principalmente para:

- 📱 Móviles (prioridad)
- 💻 Escritorio (adaptado)

Estrategia:

- Mobile First con Tailwind
- Layouts flexibles
- Componentes reutilizables