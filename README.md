# 👥 Meet the Team Section - devChallenges

Este proyecto consiste en una sección de presentación de equipo altamente adaptable y visualmente atractiva. El reto principal fue construir una cuadrícula asimétrica utilizando **CSS Grid**, donde los elementos de encabezado y acción (botón) se integran dinámicamente en el flujo de los perfiles de los miembros.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica avanzada utilizando `<header>`, `<article>` y `<section>`.
* **CSS3:** Implementación de Grid Layout, Flexbox, Posicionamiento y Media Queries.
* **Google Fonts:** Uso de la tipografía *Outfit* para un acabado profesional y limpio.

## ✨ Características Principales

* **Diseño Asimétrico:** Uso de `grid-column` y `grid-row` para posicionar el encabezado y el botón de llamada a la acción de forma no lineal en escritorio.
* **Estrategia Mobile-First:** El código base está optimizado para dispositivos móviles (columna única) y escala progresivamente hacia mallas complejas de 3 y 4 columnas.
* **Interactividad (Hover Effects):** Efectos de escala suaves en las fotografías de los miembros para mejorar la experiencia de usuario (UX).
* **Optimización de Imágenes:** Uso de la etiqueta `<picture>` para servir diferentes resoluciones de imagen según el tamaño de pantalla del usuario.

## 🧠 Conceptos Clave Aplicados

* **CSS Grid Avanzado:** Uso de la función `minmax()` y unidades `fr` para crear una rejilla fluida que evita desbordamientos.
* **Selectores Estructurales:** Implementación de la pseudo-clase `:nth-child()` para aplicar estilos temáticos y colores de fondo sin saturar el HTML con clases redundantes.
* **Composición de Capas (Stacking Context):** Manejo de `z-index` y `position: absolute` para superponer personajes sobre fondos degradados de forma precisa.
* **BEM Methodology (Lite):** Nomenclatura de clases clara y escalable (ej. `.card`, `.info-person`, `.photo-person`).

## 📦 Estructura del Proyecto

Asegúrate de mantener la siguiente jerarquía para que los recursos carguen correctamente:

```text
├── index.html
├── styles.css
└── /img
    ├── arrow up right.svg
    ├── Background_decor.svg
    ├── Background_decor@2x.png
    ├── favicon.ico
    ├── Gradient.svg
    ├── Gradient@2x.png
    ├── person_1.png
    ├── person_1@2x.png
    ├── person_2.png
    ├── person_2@2x.png
    ├── person_3.png
    ├── person_3@2x.png
    ├── person_4.png
    ├── person_4@2x.png
    ├── person_5.png
    └── person_5@2x.png
```
## 🚀 Instrucciones de Ejecución

1. **Clona el repositorio**
2. **Ejecución:** Abre el archivo `index.html` en tu navegador web preferido.
3. **Pruebas de Responsividad:** Utiliza las herramientas de desarrollador (F12) para observar cómo el Grid se reestructura automáticamente entre los 412px, 768px y 1024px.

## ✒️ Autora
* **Sara Sandoval** - Desarrollo
* Proyecto basado en el reto de [devChallenges.io](https://www.devchallenges.io)
