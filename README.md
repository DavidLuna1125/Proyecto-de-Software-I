# Divina Selva Jáshnan · Esencias Andino-Amazónicas

Sitio web multipágina y responsivo para las formulaciones cosméticas botánicas a base de açaí y extractos naturales de Mocoa, Putumayo, Colombia.

## Estructura del proyecto

```
├── index.html        Inicio: portada, accesos rápidos y productos destacados
├── nosotros.html     Identidad de la marca e ingredientes
├── servicios.html    Los 3 pasos del ritual y temporizador del paso 2
├── galeria.html      Catálogo con búsqueda, filtros, detalle y "Mi lista"
├── contacto.html     Formulario con validación y preguntas frecuentes
├── css/estilos.css   Estilos propios, paleta de marca y diseño responsivo
├── js/script.js      Toda la lógica JavaScript
└── img/              Fondo, logo y fotos de los productos
```

## Paleta de colores (tomada del logotipo)

| Color | Uso | Código |
|---|---|---|
| Morado ciruela | Letras "Divina" y "Jáshnan": títulos, botones, menú | `#7E1A62` |
| Verde selva | Letras "Selva" y hojas: acentos, etiquetas, temporizador | `#2AA294` (texto: `#177A70`) |
| Lila flor | La flor de açaí: fondos suaves, bordes | `#C08FB4` |

Los colores están definidos como variables en `:root` dentro de `css/estilos.css`.

## Diseño responsivo

- Rejilla de Bootstrap 5.3 (`col-md-*`, `col-lg-*`).
- Tamaños de letra fluidos con `clamp()`.
- Menú desplegable en celular y tablet (menos de 992 px).
- Ventana de detalle a pantalla completa en celulares.
- Filtros con desplazamiento horizontal en pantallas pequeñas.
- Probado en 375 px (celular), 768 px (tablet) y 1366 px (escritorio), sin desplazamiento horizontal.

## Lógica JavaScript (`js/script.js`)

| Función | Temas del curso |
|---|---|
| Catálogo creado desde el arreglo `PRODUCTOS` | Arrays de objetos, objetos literales, `createElement`, `forEach` |
| Buscador (sin importar tildes) y filtros por categoría | Evento `input`, `keydown` (Escape), `filter`, `switch`, `reduce` para contar |
| Ventana de detalle con pestañas (navegables con flechas) | Manipulación del DOM, `classList`, eventos de teclado |
| "Mi lista" de productos guardada entre páginas | `JSON.stringify`, `JSON.parse`, `localStorage`, `push`, `includes` |
| Aviso de "ritual completo" y mensaje listo para WhatsApp o correo | `map`, `filter`, plantillas de texto |
| Ingredientes agrupados automáticamente (Nosotros) | `reduce` que transforma un array en un objeto |
| Pasos interactivos del ritual | Eventos `click`, desestructuración |
| Temporizador del paso 2 (1 min de masaje + 2 min de reposo) | `setInterval`, `clearInterval`, operadores |
| Validación del formulario, contador de caracteres y borrador automático | Eventos `submit`, `blur`, `input`, `reset`, `preventDefault`, expresiones regulares |
| Menú que se cierra solo, sombra al bajar, botón "subir", animaciones | `scroll`, `resize`, delegación de eventos, `stopPropagation`, `IntersectionObserver` |

## Tecnologías

- HTML5, CSS3 y JavaScript (sin librerías adicionales)
- Bootstrap 5.3.3 (CDN): rejilla, menú, acordeón, ventana modal y panel lateral
- Font Awesome 6.5 (CDN)
- Google Fonts: Playfair Display y Plus Jakarta Sans

## Cómo verlo

Abre `index.html` en el navegador. Para publicarlo, sube la carpeta completa a GitHub Pages: los nombres de archivos no tienen espacios ni tildes, así que las rutas funcionan en cualquier servidor.

© 2026 Divina Selva Jáshnan · Mocoa, Putumayo, Colombia.
