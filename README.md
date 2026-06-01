# Instituto Inglés de Toluca Demo

Demo visual de una landing page institucional para el Instituto Inglés de Toluca, diseñada para presentar la oferta educativa, el modelo educativo, el proceso de admisiones y un canal de contacto directo con enfoque comercial y UX clara.

El proyecto incluye también una página de blog demo separada para mantener una arquitectura de navegación más ordenada y no interrumpir el flujo principal de conversión de la landing.

## Objetivo del proyecto

Esta demo fue construida para mostrar una propuesta moderna, sencilla y profesional de sitio escolar con los siguientes objetivos:

- Comunicar la identidad del Instituto Inglés de Toluca de forma clara.
- Presentar la oferta educativa por niveles escolares.
- Explicar el modelo educativo con componentes visuales fáciles de recorrer.
- Facilitar el contacto mediante formulario y CTA a WhatsApp.
- Simular un blog institucional sin depender del sitio oficial.

## Alcance actual

El proyecto contiene dos páginas HTML estáticas:

- `index.html`: landing page principal.
- `blog.html`: blog demo institucional.

También incluye:

- `logo_IIT.jpg`: logotipo utilizado en la cabecera.
- `DESIGN.md`: lineamientos visuales base del sistema de diseño.
- `screen.png`: recurso visual disponible en el repositorio.

## Estructura de la landing

La página principal `index.html` está organizada en las siguientes secciones:

1. `Inicio`
   Hero principal con propuesta de valor, CTA de admisiones y resumen de fortalezas.

2. `Nosotros`
   Presentación institucional enfocada en educación integral, visión global y acompañamiento.

3. `Oferta Educativa`
   Sección con tabuladores para:
   - Preescolar
   - Primaria
   - Secundaria

4. `Modelo Educativo`
   Explicación de pilares formativos:
   - Educación bilingüe e internacional
   - Formación integral
   - Innovación pedagógica

   También incluye:
   - Actividades deportivas
   - Actividades artísticas y culturales
   - Sistema trilingüe

5. `Admisiones`
   Flujo visual de 4 pasos para admisión.

6. `Contacto`
   Formulario demo con integración hacia WhatsApp y accesos complementarios a redes.

## Estructura del blog demo

La página `blog.html` fue creada para reemplazar la redirección al blog oficial y respetar una mejor experiencia de usuario dentro de la demo.

Incluye:

- Hero editorial para diferenciar el contexto del blog.
- Artículo destacado con contenido demostrativo.
- Bloque lateral de publicaciones recientes.
- Mensaje de continuidad con la landing principal.
- Sección de `5 comentarios demo` para dar realismo a la presentación.

## Decisiones de UX

Las decisiones principales de experiencia de usuario son:

- Separar el blog en una página dedicada para no mezclar navegación editorial con conversión de admisiones.
- Mantener navegación coherente entre `index.html` y `blog.html`.
- Usar llamadas a la acción visibles en hero, admisiones, contacto y botón flotante.
- Presentar contenido largo mediante bloques escaneables y tarjetas de lectura rápida.
- Mostrar oferta educativa en tabuladores para reducir fricción visual.

## Estilo visual

El sitio sigue una línea institucional moderna basada en el documento `DESIGN.md`.

Características principales:

- Paleta sobria con azul institucional, rojo/acento y tonos cálidos neutros.
- Tipografías:
  - `Montserrat` para encabezados.
  - `Source Sans 3` para texto base.
- Composición con tarjetas redondeadas, sombras suaves y jerarquía editorial clara.
- Diseño responsive para escritorio y móvil.

## Tecnologías utilizadas

- HTML5
- Tailwind CSS vía CDN
- JavaScript vanilla para interacciones simples
- Google Fonts
- Material Symbols

## Interacciones implementadas

### En `index.html`

- Menú principal responsive.
- Menú móvil desplegable.
- Resaltado de navegación según scroll.
- Tabs para la sección de oferta educativa.
- Formulario demo que genera mensaje precargado para WhatsApp.
- Botón flotante de WhatsApp.

### En `blog.html`

- Menú responsive consistente con la landing.
- Integración de navegación entre blog y landing.
- Diseño de lectura editorial con sidebar.

## Integración con WhatsApp

La implementación actual es de tipo demo.

- El formulario no envía datos a un backend.
- Al enviar el formulario se abre WhatsApp con un mensaje precargado.
- El botón flotante también abre una conversación demo.

Si se desea pasar a producción, lo ideal es:

1. Definir el número oficial del colegio.
2. Reemplazar `wa.me/?text=...` por un enlace directo con número.
3. Conectar el formulario a un backend, CRM o Google Sheets.

## Cómo visualizar el proyecto

Como es un proyecto estático, basta con abrir los archivos HTML directamente en el navegador:

- `index.html`
- `blog.html`

También puede usarse una extensión como Live Server para navegación local más cómoda.

## Archivos principales

- `index.html`: landing page principal.
- `blog.html`: blog demo.
- `logo_IIT.jpg`: logotipo institucional usado en la cabecera.
- `DESIGN.md`: guía visual base.
- `README.md`: documentación general del proyecto.

## Consideraciones técnicas

- Tailwind está cargado desde CDN, lo cual es adecuado para demo, pero no ideal para producción.
- Las imágenes provienen de recursos institucionales y de apoyo visual externo para fines demostrativos.
- No existe persistencia de datos ni backend.
- El contenido del blog y los comentarios son demostrativos.

## Recomendaciones para siguiente iteración

1. Migrar Tailwind CDN a un flujo de build local.
2. Añadir favicon del instituto.
3. Reutilizar el logo en footer y metadata social.
4. Crear varias entradas de blog con navegación entre listados y detalle.
5. Conectar el formulario a un servicio real de captura de leads.
6. Optimizar imágenes locales para mejorar tiempos de carga.

## Estado del proyecto

Estado actual: demo funcional y visualmente consistente para presentación.

Enfoque actual:

- Mostrar propuesta estética.
- Validar arquitectura de navegación.
- Simular experiencia de contacto y blog institucional.
