# Casa Nativa — Catálogo digital de mobiliario

Prototipo web responsivo para una mueblería. Combina una experiencia de catálogo de estilo editorial con herramientas para administrar productos y generar catálogos PDF personalizados.

**[Ver demostración en vivo](https://casa-nativa-catalogo-demo.vercel.app)** · **[Catálogo PDF de ejemplo](catalogo-casa-nativa.pdf)**

![Sofá Alba: fotografía de muestra de la colección](assets/sofa.webp)

## Funcionalidades

- Catálogo responsivo, búsqueda, filtros por categoría y ordenamiento.
- Fichas de producto con fotografías, materiales, dimensiones y precios.
- Panel administrativo de demostración: creación, edición y eliminación de productos.
- Carga y compresión de fotografías a WebP desde el navegador.
- Selección de productos y generación de PDF con plantilla editorial, mediante la función de impresión del navegador.
- Configuración local del número de contacto e integración con WhatsApp.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| HTML5 y CSS3 | Interfaz adaptativa y estilos de impresión |
| JavaScript (ES6+) | Búsqueda, filtros, gestión y exportación |
| Web Storage API | Persistencia local de los datos de demostración |
| Canvas API | Compresión de imágenes |
| Vercel | Publicación de la demo |

## Estructura del proyecto

```text
casa-nativa-catalogo/
├── index.html
├── style.css
├── app.js
├── products.js
├── assets/
├── catalogo-casa-nativa.pdf
└── vercel.json
```

## Ejecución local

No requiere instalación de dependencias. Clona el repositorio y abre la carpeta del proyecto con un servidor estático:

```bash
git clone https://github.com/JoelLara10/casa-nativa-catalogo.git
cd casa-nativa-catalogo
python -m http.server 8080
```

Abre `http://localhost:8080` en el navegador.

## Estado y siguiente etapa

Esta versión es un **prototipo funcional de portafolio**, no una aplicación comercial terminada. El panel de demostración utiliza almacenamiento local y no cuenta con autenticación ni sincronización entre dispositivos. Para una versión de producción se contempla una API, autenticación segura, base de datos compartida y almacenamiento de imágenes.

Los nombres, fotografías, materiales, dimensiones y precios son contenidos de ejemplo. Las fotografías se generaron para la demostración y no representan productos reales.
