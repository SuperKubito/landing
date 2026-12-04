# Kubito · Landing

Landing de [Kubito](https://github.com/SuperKubito/main): una página de scroll con escenas 3D que cuenta cómo una idea pasa de la consola al celular.

**Sitio:** https://superkubito.github.io/landing/

## Stack

Sitio estático, sin build ni dependencias que instalar.

- HTML, CSS y JavaScript en un único `index.html`.
- [Three.js](https://threejs.org/) 0.160 (con `GLTFLoader` y `RoomEnvironment`) y [Lenis](https://lenis.darkroom.engineering/) 1.3 para el scroll suave, ambos cargados desde jsDelivr.
- Tipografías Poppins y DM Sans desde Google Fonts.

## Estructura

- `index.html`: página completa (estilos, markup y escena 3D).
- `logo-claro.png` (header, sobre fondo oscuro) y `logo-azul.png` (footer, sobre fondo claro).
- `favicon.ico`, `favicon-48.png` y `apple-touch-icon.png`: íconos de la pestaña y del home screen (mascota sobre Azul de Marca).
- `models/models.js`: modelos 3D (`.glb` exportados de Blender) codificados en base64 en `window.GLB`. Se cargan como script para que la página funcione sin servidor de archivos.

## Correr en local

Cualquier servidor estático sirve. Por ejemplo:

```bash
python -m http.server 8000
```

Después abrir http://localhost:8000. Hace falta conexión a internet por los CDN.

## Despliegue

GitHub Pages publica la rama `main` desde la raíz. Cada push a `main` republica el sitio en pocos minutos.

## Pendientes

- Reemplazar los links de contacto placeholder (`wa.me/`, `mailto:correo@dominio.com`) y el perfil de LinkedIn.
