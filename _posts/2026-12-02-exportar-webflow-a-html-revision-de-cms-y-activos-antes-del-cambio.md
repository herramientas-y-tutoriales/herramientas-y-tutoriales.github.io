---
layout: post
title: "Exportar Webflow a HTML: revisión de CMS y activos antes del cambio"
description: "Aprende a exportar un sitio Webflow a HTML y revisar CMS, activos, formularios y enlaces antes de alojarlo fuera."
date: 2026-12-02 02:30:23 +0000
categories: [herramientas, tutoriales]
tags: [webflow, html, hosting, cms, sitios-web]
canonical_url: ""
image: "/assets/img/posts/2026-12-02-exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/cover-aa4d1b94630f.webp"
---

# Exportar Webflow a HTML: revisión de CMS y activos antes del cambio

Sí, puedes sacar un sitio publicado de Webflow como HTML estático y alojarlo donde te convenga, pero el archivo descargado no es el final del trabajo. Antes de cambiar el hosting, revisa que las páginas CMS, los recursos y los elementos que dependen de un servicio externo tengan un destino claro. **ExFlow** ofrece un [exportador de Webflow a HTML](https://exflow.site/webflow) que reúne páginas, CSS, JavaScript, imágenes y páginas de colección; después, la calidad depende de una revisión concreta, no de mirar la portada durante diez segundos.

![Estación de radio con archivos estáticos de sitio web listos para exportar](/assets/img/posts/2026-12-02-exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/image-01-aa4d1b94630f.webp)

Esta guía sirve para una web de presentación, un portfolio, un blog o una entrega a cliente que quieres conservar y servir como sitio estático. No sirve para prometer que una exportación convierta en estático aquello que necesita un servidor: por ejemplo, los envíos nativos de formularios, el checkout de ecommerce, la búsqueda del sitio o el editor de Webflow requieren una alternativa.

## Decide qué significa “listo para salir”

Mi regla sencilla: no programes el cambio hasta que puedas responder dónde vive cada cosa importante. Un sitio estático puede conservar el aspecto y mucho comportamiento del navegador, pero no sustituye por sí solo los servicios que responden a una petición.

| Componente | Comprueba | Decisión antes de publicar |
| --- | --- | --- |
| Páginas normales | Inicio, servicios, contacto y páginas legales | Deben abrir con la misma URL o con una redirección prevista |
| Colecciones CMS | Artículos, casos, productos o portfolio | Muestrea varios elementos, no solo el primero |
| Activos | Imágenes, fuentes, vídeo, CSS y JavaScript | Deben cargarse desde rutas válidas en el nuevo dominio |
| Formularios | Contacto, suscripción, descarga | Define un endpoint o servicio nuevo y prueba la entrega |
| Integraciones | Búsqueda, checkout, área privada, analítica | Conserva, sustituye o declara fuera de alcance cada una |

Ese último renglón evita el error más caro: confundir una copia visual con una operación completa. Una landing sin formularios puede estar lista en una tarde; un catálogo con captación y automatizaciones merece una lista de responsables.

## 1. Haz una exportación que incluya las rutas que importan

En el [exportador de Webflow de ExFlow](https://exflow.site/webflow), parte de la URL publicada del sitio y activa la descarga de CSS, JavaScript, imágenes y medios. Para una web con blog, casos o fichas, activa también la opción de recorrer todas las páginas. ExFlow indica que detecta las páginas públicas mediante el sitemap y los enlaces internos, y que convierte las páginas de colección en archivos HTML individuales.

Antes de exportar, prepara una muestra de control: la portada, una página larga, una página de cada colección y una URL profunda que alguien haya compartido. Anota esas URLs. Son mucho más útiles que una inspección al azar cuando toque comparar el resultado.

![Tarjetas de archivos web pasando una revisión de exportación](/assets/img/posts/2026-12-02-exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/image-02-e02a48d67503.webp)

## 2. Revisa las colecciones CMS como contenido, no como una carpeta

Las rutas CMS suelen ser la parte con más valor de una web: artículos, estudios de caso, recursos y proyectos. Abre al menos cinco páginas de cada colección, repartidas entre elementos antiguos, nuevos y especialmente largos. En cada una comprueba título, imagen principal, metadatos, enlaces internos, imágenes insertadas y cualquier bloque de código o vídeo.

No basta con que la cuadrícula de tarjetas aparezca bien. Abre las tarjetas y pega una URL profunda directamente en una ventana privada. Si el nuevo host no sabe responder a rutas sin `.html`, decide si exportar con esa extensión o configurar redirecciones y reglas de reescritura. Esa pequeña prueba descubre muchos “funciona en mi ordenador”.

Si también gestionas otros constructores, el mismo hábito ayuda al [preparar un mapa de servicios antes de exportar Squarespace](https://herramientas-y-tutoriales.github.io/2026/11/27/como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/) y al [entregar un sitio Framer autoalojado](https://herramientas-y-tutoriales.github.io/2026/11/28/como-entregar-un-sitio-framer-autoalojado-sin-convertirlo-en-una-caja/): inventario primero, cambio después.

## 3. Localiza activos y comportamiento antes de elegir hosting

Una exportación útil no son solo archivos `.html`. Revisa que el navegador descargue sin errores las fuentes, imágenes responsive, fondos, CSS y scripts. Haz una pasada en escritorio y móvil: un breakpoint con una imagen rota puede esconderse perfectamente en una revisión de escritorio.

Para interacciones, prueba las que dan contexto al contenido: menú móvil, pestañas, acordeones, carruseles, lightboxes y animaciones de entrada. ExFlow describe que conserva el runtime y los atributos usados por las interacciones de Webflow, pero la comprobación debe hacerse en el resultado alojado, con tus propias páginas y tu propia mezcla de scripts. Si tu proyecto tiene mucho movimiento, esta [lista de inventario de animaciones antes de una exportación estática](https://the-lean-ecommerce.github.io/2026/11/29/how-to-build-a-framer-motion-inventory-before-static-export/) ayuda a convertir una sensación vaga en pruebas observables.

## 4. Elige el destino según el mantenimiento que aceptas

Una vez que tienes una copia estática, la pregunta ya no es “¿puedo sacarla?”, sino “¿quién actualizará y revertirá los cambios?”. ExFlow permite descargar un ZIP o sincronizar a Git, S3, FTP o su alojamiento; elige con una regla práctica:

- **ZIP para respaldo o entrega única.** Guárdalo con fecha y con una nota de la URL de origen.
- **Git para revisión y reversión.** Es la opción más clara si el sitio tendrá exportaciones periódicas y alguien puede revisar cambios.
- **S3 o un host estático para infraestructura existente.** Encaja si ya tenéis dominio, CDN y responsable técnico.
- **FTP para un servidor compartido.** Es razonable si ese es el entorno del cliente, pero exige más cuidado con la carpeta de destino.

![Sitio estático listo para enviarse a distintos destinos de alojamiento](/assets/img/posts/2026-12-02-exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/image-03-f2eefa6cc9b8.webp)

Si eliges GitHub Pages, sigue la [documentación oficial para crear un sitio de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) y prueba el dominio final, no solo el enlace de previsualización. Para una entrega de Framer, también puedes tomar ideas de esta guía sobre [exportar antes de entregar a un cliente](https://herramientas-y-tutoriales.github.io/2026/11/30/como-exportar-un-sitio-framer-antes-de-entregarlo-a-un-cliente/).

## 5. Pasa la prueba de cambio de dominio

Antes de apuntar el dominio principal, publica el resultado en una URL temporal y sigue esta lista:

1. Abre la muestra de control y comprueba que cada página responde.
2. Recorre enlaces internos, navegación, pie de página y botones de llamada a la acción.
3. Envía un formulario de prueba o desactívalo hasta que tenga destino.
4. Comprueba título, descripción, imagen social y URL canónica de una página normal y una CMS.
5. Mide escritorio y móvil; prueba menú, interacción y un enlace profundo desde incógnito.
6. Conserva la versión anterior hasta que las redirecciones y la analítica estén verificadas.

![Pruebas de enlaces, medios y formularios en un sitio web responsive](/assets/img/posts/2026-12-02-exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/image-04-dbfda2732f0d.webp)

La ventaja real de una exportación no es “abandonar Webflow” por deporte. Es tener una copia utilizable, una ruta de despliegue entendible y una entrega que no dependa de que una persona recuerde dónde está cada ajuste. Cuando quieras tener esa base, empieza con una [exportación de Webflow en ExFlow](https://exflow.site/webflow), revisa una colección completa y solo entonces mueve el tráfico.

## Conclusión

Exportar Webflow a HTML es viable cuando tratas el resultado como una entrega técnica: páginas CMS muestreadas, activos cargando, funciones con responsable y un plan de reversión. Haz una exportación, publica una vista temporal y usa la lista anterior antes de tocar el dominio; es el camino más corto para ganar portabilidad sin descubrir problemas con visitantes reales.
