# FITACCESS — Plataforma de Gestión de Gimnasios

Aplicación web responsive desarrollada en **HTML5** y **CSS3** para la gestión de gimnasios, orientada a consultar la disponibilidad de máquinas, reservar clases grupales y verificar el estado de membresía. Los datos mostrados son de demostración.

## Funcionalidades principales

- **Panel principal (`index.html`):** resumen de aforo, acceso rápido a clases grupales, tarjetas de disponibilidad de máquinas, listado de sesiones del día y estado de membresía.
- **Disponibilidad de máquinas (`pages/maquinas.html`):** vista completa por zona con filtros interactivos en CSS puro (Todas, Cardio, Fuerza, Funcional y Solo disponibles).
- **Clases grupales (`pages/clases.html`):** horario filtrable por turno, reserva rápida en un toque y formulario accesible de confirmación.
- **Estado de membresía (`pages/membresia.html`):** vigencia del plan, pase QR de demostración, beneficios activos, historial de pagos responsive y formulario de gestión.
- **Diseño adaptable (Web y Móvil):** menú lateral y encabezados en escritorio; navegación inferior, tarjetas verticales y acceso rápido a clases en dispositivos móviles.

## Tecnologías utilizadas

- **HTML5 semántico** (accesibilidad, formularios nativos y estructura modular).
- **CSS3** (variables CSS, regla de color 60-30-10, Flexbox, Grid, media queries y hoja de estilos compartida).
- **SVG ligeros** para logotipo, íconos y pase QR de demostración sin dependencias externas.

## Estructura de carpetas

```text
fitaccess/
├── assets/
│   └── icons/
│       └── logo.svg
├── css/
│   └── styles.css
├── pages/
│   ├── maquinas.html
│   ├── clases.html
│   └── membresia.html
├── index.html
├── README.md
├── favicon.ico
└── .gitignore
```

## Instrucciones de ejecución y despliegue

### Ejecución local
1. Descomprime el archivo `fitaccess.zip`.
2. Abre `fitaccess/index.html` directamente en cualquier navegador web moderno.

### Despliegue en GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube el contenido de la carpeta `fitaccess/` a la raíz de la rama `main` (asegurando que `index.html` quede en la raíz).
3. En el repositorio, ingresa a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y guarda los cambios.
