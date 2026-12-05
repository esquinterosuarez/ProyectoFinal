# ProyectoFinal

# Portafolio web - Estefania Quintero

Sitio web personal tipo hoja de vida / portafolio, hecho con HTML, CSS y Bootstrap 5. Tiene tema oscuro, diseño responsivo y tres páginas conectadas entre sí.

## Páginas

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio: presentación, sobre mí, proyectos destacados y habilidades |
| `proyectos.html` | Los 6 proyectos realizados, cada uno con su captura, descripción y tecnologías |
| `contacto.html` | Datos de contacto y formulario de mensaje |

## Estructura de carpetas

```
/
├── index.html
├── proyectos.html
├── contacto.html
├── README.md
├── images/
│   ├── perfil.foto.jpg
│   ├── perfil2.jpg
│   ├── Estefania_HV.pdf
│   └── Proyecto1.png ... Proyecto6.png
├── Proyecto1/index.html   (Portafolio)
├── Proyecto2/index.html   (Clothes bazar)
├── Proyecto3/index.html   (Blog Isabel Allende)
├── Proyecto4/index.html   (Viajeros)
├── Proyecto5/index.html   (Página sostenible)
└── Proyecto6/index.html   (Blog sostenible)
```

## Tecnologías

- HTML5
- CSS3
- [Bootstrap 5.3.3](https://getbootstrap.com/) (por CDN)
- [Bootstrap Icons 1.11.3](https://icons.getbootstrap.com/) (por CDN)

Como Bootstrap y los iconos se cargan por CDN, se necesita conexión a internet para verlos correctamente.

## Formulario de contacto

El formulario de `contacto.html` tiene `action="#"`, por lo que todavía no envía mensajes. Para que funcione puedes usar un servicio como:

- [Formspree](https://formspree.io): cambia el `action` por `https://formspree.io/f/TU_ID`.
- [EmailJS](https://www.emailjs.com).

## Autora

**Estefania Quintero**, estudiante de Tecnología en Análisis y Desarrollo de Software, Medellín, Colombia.
