---
layout: post
title: "Qué servicios debes reconectar al sacar un sitio Framer de Framer"
description: "Guía para exportar un sitio Framer a estático, decidir qué servicios reconectar y revisar el resultado antes de cambiar de hosting."
date: 2026-12-06 11:30:05 +0000
categories: [herramientas, tutoriales]
tags: [framer, hosting-estatico, exportacion-web, migracion-web]
canonical_url: ""
image: "/assets/img/posts/2026-12-06-que-servicios-debes-reconectar-al-sacar-un-sitio-framer-de-framer/cover-697b4e290d8f.webp"
---

Si vas a sacar un sitio de Framer para alojarlo como archivos estáticos, no basta con comprobar que la portada abre. Las páginas, estilos, animaciones y recursos pueden viajar con el export; los servicios que Framer atendía en sus servidores —formularios, analítica y algunas integraciones— requieren una decisión explícita. La forma más segura de hacerlo es crear un mapa de servicios antes de cambiar el dominio.

[ExFlow para Framer](https://exflow.site/framer) está pensado para convertir un sitio Framer publicado en HTML, CSS, JavaScript, fuentes y medios que puedes descargar o enviar a Git, S3 o FTP. Eso resuelve la copia del sitio visible. El siguiente paso es decidir qué conexiones deben seguir vivas cuando la copia se sirva desde otro hosting.

![Panel visual para decidir qué servicios reconectar tras un export de Framer](/assets/img/posts/2026-12-06-que-servicios-debes-reconectar-al-sacar-un-sitio-framer-de-framer/image-01-580d3365db18.webp)

## Primero: separa la página de los servicios

Un export estático no es una réplica automática de todo lo que ocurre detrás de una página. Piensa en dos capas: la **capa visual** (rutas, imágenes, fuentes, estilos, efectos y contenido que ya carga en el navegador) y la **capa de servicio** (datos o acciones que dependen de un proveedor). Esta distinción evita el error clásico: ver una landing bonita en el entorno de pruebas y descubrir después que nadie recibe los mensajes del formulario.

Usa esta ficha breve antes de exportar. No hace falta convertirla en un documento enorme; basta con una línea por servicio real.

| Elemento | Pregunta de decisión | Acción antes del cambio |
| --- | --- | --- |
| Formulario de contacto | ¿A qué dirección o CRM llega cada envío? | Elige un endpoint o servicio de formularios y prueba un envío. |
| Analítica y píxeles | ¿Qué medición es necesaria y quién es responsable? | Conserva o reemplaza el script, respetando consentimiento y privacidad. |
| Código personalizado | ¿Depende de una URL, clave o evento concreto? | Revisa cada script y prueba las páginas donde se carga. |
| Contenido CMS | ¿Cada ruta importante aparece en la copia? | Compara una muestra de listados y fichas con el sitio publicado. |
| Redirecciones | ¿Hay URLs antiguas que todavía reciben visitas? | Configúralas en el nuevo host, no dentro de una imagen del sitio. |

## Haz el mapa antes de tocar el DNS

Abre el proyecto publicado y recorre las páginas con una hoja de cuatro columnas: **qué hace**, **dónde aparece**, **qué lo atiende hoy** y **qué pasará después del export**. Una newsletter puede ser un formulario incrustado; un calendario puede venir de otra plataforma; un chat puede ser un script. No des por hecho que un bloque visual implica que su función quedará conectada.

Framer documenta que el código personalizado puede incluir analítica, etiquetas de marketing, widgets de soporte, CSS, JavaScript y datos estructurados; además, puede limitarse a páginas concretas o ejecutarse en cada visita. Esa es una buena pista para tu inventario: revisa los fragmentos de código y anota su ubicación y condición de carga.

El resultado útil no es «todo parece funcionar», sino decisiones claras como estas:

- **Se conserva tal cual:** una biblioteca de animación o un recurso que ya se carga en el navegador.
- **Se reconecta:** un formulario, una automatización, una etiqueta de medición o un widget.
- **Se elimina:** una prueba antigua, un píxel duplicado o un bloque que ya no tiene propietario.
- **Se sustituye:** una función de Framer que quieres resolver con un proveedor distinto o con desarrollo propio.

![Conexión de un formulario tras mover un sitio Framer a hosting estático](/assets/img/posts/2026-12-06-que-servicios-debes-reconectar-al-sacar-un-sitio-framer-de-framer/image-02-55842b1d589b.webp)

## Exporta una copia que puedas revisar

Con el mapa preparado, pega la URL publicada en [ExFlow para Framer](https://exflow.site/framer). Según su documentación, el proceso carga las páginas en un navegador, espera la hidratación y recoge las peticiones necesarias para reescribirlas a archivos locales. Incluye HTML, CSS, JavaScript, fuentes, medios y páginas de CMS descubiertas desde el sitemap y los enlaces internos.

Para un primer intento, trata el ZIP como una **copia de prueba**, no como el nuevo sitio definitivo. Guárdalo con fecha y súbelo a un host de staging o a una rama de Git. Si trabajas con un desarrollador, esa copia también es una entrega concreta: puede inspeccionar archivos y añadir endpoints sin pedir acceso al editor de Framer.

ExFlow explica una excepción importante: las funciones que se ejecutan del lado del servidor, como la gestión nativa de formularios, la analítica vinculada a Framer y las páginas protegidas dinámicamente, no se trasladan como servicio. Las animaciones e interacciones del lado del cliente sí pueden formar parte de la exportación, pero tu mapa sigue siendo necesario para las conexiones externas.

## Reconecta por orden de riesgo

No todos los servicios tienen la misma urgencia. Mi orden práctico es este:

1. **Captación:** formularios, reservas y compras. Si fallan, el sitio pierde oportunidades aunque se vea perfecto.
2. **Confianza y cumplimiento:** banner de cookies, scripts de consentimiento, políticas y páginas con acceso restringido.
3. **Medición:** analítica, píxeles y eventos que usa el equipo para tomar decisiones.
4. **Comodidades:** chat, calendario, mapas o widgets que pueden esperar una segunda pasada.

En cada caso, haz una prueba observable. Envía un mensaje de prueba y confirma su llegada. Abre una ventana privada y comprueba la carga del script solo después de aceptar el consentimiento si esa es tu configuración. Visita la ruta donde vive el widget, no solo la portada. Una reconexión no está terminada cuando el código está pegado: está terminada cuando el resultado esperado se puede verificar.

Si lo que necesitas es una entrega ordenada para un cliente, acompaña este método con la guía sobre [cómo entregar un sitio Framer autoalojado sin convertirlo en una caja negra](https://herramientas-y-tutoriales.github.io/2026/11/28/como-entregar-un-sitio-framer-autoalojado-sin-convertirlo-en-una-caja/). Y si aún no tienes la copia, aquí tienes el proceso de [exportar un sitio Framer antes de entregarlo a un cliente](https://herramientas-y-tutoriales.github.io/2026/11/30/como-exportar-un-sitio-framer-antes-de-entregarlo-a-un-cliente/).

## Pasa una revisión de veinte minutos

Antes de apuntar el dominio al nuevo hosting, revisa en escritorio y móvil una ruta principal, una ruta secundaria y cualquier página de conversión. Esta es la revisión mínima:

- enlaces internos y botones que llevan a páginas reales;
- imágenes, vídeos y fuentes sin errores de carga;
- menú, estados hover y movimiento que importan al recorrido;
- envío y confirmación de cada formulario;
- etiquetas de título, descripción y datos estructurados;
- redirecciones de las URLs que cambian;
- carga de scripts de analítica, chat o consentimiento donde corresponde.

![Revisión final de enlaces, imágenes, formulario y metadatos de un sitio estático](/assets/img/posts/2026-12-06-que-servicios-debes-reconectar-al-sacar-un-sitio-framer-de-framer/image-03-44120065653f.webp)

Esta revisión se parece a la que conviene hacer al [exportar Webflow a HTML](https://herramientas-y-tutoriales.github.io/2026/12/02/exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/): los archivos son solo una parte del cambio; las rutas, activos y señales de descubrimiento merecen su propia comprobación. En cambio, si el sitio es de Squarespace, empieza por identificar qué servicios sustituir con esta guía para [migrar Squarespace a estático](https://herramientas-y-tutoriales.github.io/2026/12/05/migrar-squarespace-a-estatico-que-servicios-debes-reemplazar-antes-del/). ExFlow también tiene exportadores específicos para [Webflow](https://exflow.site/webflow) y [Squarespace](https://exflow.site/squarespace), pero conviene mantener cada plan de salida centrado en la plataforma que usas.

## La próxima acción

No cambies el dominio todavía. Haz hoy una lista de tus formularios, scripts y rutas críticas; después genera una copia de staging con [ExFlow](https://exflow.site/framer) y marca cada elemento como conservar, reconectar, eliminar o sustituir. Cuando puedas demostrar que esas cuatro decisiones funcionan fuera de Framer, el alojamiento estático deja de ser un salto de fe y se convierte en una entrega controlada.
