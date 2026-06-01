# EcoTech - Landing Page de Energía Renovable

**EcoTech** es una página de aterrizaje (Landing Page) moderna, de alto impacto visual y rendimiento optimizado, construida con **Vue 3** y **Vite**. El objetivo del proyecto es promover el uso de energías limpias y facilitar la captación de clientes potenciales a través de una experiencia de usuario fluida y un canal de contacto robusto.

## Características Principales

* **Vue 3 & Composition API:** Lógica moderna estructurada bajo la sintaxis `<script setup>` y manejo eficiente de estados reactivos mediante `ref`.
* **Hero Section Premium:** Sección de bienvenida a pantalla completa que implementa una imagen local de alta resolución optimizada en formato moderno (`/Panel-solar.avif`) combinado con un *overlay* gradiente translúcido para garantizar un contraste perfecto y máxima legibilidad del texto blanco.
* **Validación de Formulario Avanzada:** El campo de "Nombre completo" bloquea la entrada de números y caracteres especiales mediante expresiones regulares (RegEx), permitiendo exclusivamente letras, espacios, acentos y la letra "ñ". Adicionalmente, cuenta con respaldo de validación nativa HTML5 mediante el atributo `pattern`.
* **Notificaciones Estéticas (SweetAlert2):** Se eliminaron los avisos grises del navegador para integrar ventanas emergentes modernas con animaciones fluidas, iconos interactivos de éxito/error y botones personalizados con la paleta de colores de la marca.
* **Iconografía Vectorial Impecable:** Uso de gráficos SVG nativos en la sección de beneficios ("Ahorro Garantizado", "Instalación Rápida") asegurando que los iconos nunca pierdan nitidez, sin importar la resolución de la pantalla.
* **Navegación Fluida (UX):** Desplazamiento suave (*smooth scroll*) controlado por CSS para guiar al usuario de manera cómoda a través de las distintas secciones del sitio.

## Tecnologías Utilizadas

* **Vue.js 3** (Framework reactivo para el frontend)
* **Vite** (Entorno de desarrollo y empaquetador ultra rápido)
* **SweetAlert2** (Librería avanzada para el manejo de alertas y modales)
* **CSS3 Moderno** (Flexbox, posicionamiento absoluto, gradientes dinámicos y transiciones de estado)

## Estructura de Archivos Clave

El proyecto se organiza de manera modular respetando las buenas prácticas de Vue:

```text
ecotech-vue/
├── public/
│   ├── Panel-solar.avif  # Imagen optimizada de fondo para el Hero
│   ├── favicon.svg       # Icono oficial en la pestaña del navegador
│   └── icons.svg         # Sprite de vectores e iconos cargados en caché
├── src/
│   ├── components/
│   │   ├── Navbar.vue       # Barra de navegación superior
│   │   ├── Hero.vue         # Portada con fondo fixed y efecto parallax
│   │   ├── Features.vue     # Tarjetas de beneficios con iconos SVG
│   │   ├── ContactForm.vue  # Formulario interactivo con lógica de validación
│   │   └── Footer.vue       # Cierre de página con derechos reservados
│   ├── App.vue              # Componente principal que orquesta la estructura modular
│   └── main.js              # Punto de entrada de la aplicación Vue
└── README.md