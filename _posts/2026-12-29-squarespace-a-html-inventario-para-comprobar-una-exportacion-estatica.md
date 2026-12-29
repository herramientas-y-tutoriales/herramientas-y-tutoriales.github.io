---
layout: post
title: "Squarespace a HTML: inventario para comprobar una exportación estática"
description: "Prepara un inventario y comprueba páginas, recursos y formularios al exportar Squarespace a HTML para alojamiento estático."
date: 2026-12-29 22:26:28 +0000
categories: [herramientas, tutoriales]
tags: [squarespace, html, alojamiento-web]
canonical_url: ""
image: "/assets/img/posts/2026-12-29-squarespace-a-html-inventario-para-comprobar-una-exportacion-estatica/cover-58fd2e48ee1f.webp"
---

Si quieres llevar un sitio de Squarespace a un alojamiento estático, primero distingue el contenido editable de la copia visible del sitio. La ruta práctica es inventariar páginas y funciones, exportar los archivos y probarlos en una dirección de prueba antes de cambiar el dominio. [ExFlow para Squarespace](https://exflow.site/squarespace) ofrece una exportación de la web publicada a HTML y otros archivos; el resultado necesita revisión, especialmente cuando hay formularios o funciones que dependen de servicios externos.

## ¿Qué copia necesitas: contenido o sitio visible?

La [exportación oficial de Squarespace](https://support.squarespace.com/hc/en-us/articles/206566687-Export-your-site-content) genera un archivo XML orientado a importar contenido en WordPress y tiene exclusiones. Es una opción útil si tu prioridad es trasladar contenido a ese sistema. No equivale a descargar una web lista para alojar con su diseño y comportamiento.

Una exportación estática busca conservar páginas HTML, hojas de estilo CSS, scripts JavaScript y recursos como imágenes. Tampoco es una copia editable del proyecto de Squarespace: si después cambias el original, tendrás que actualizar la copia exportada. Para una tienda con pagos, áreas de miembros o procesos que cambian constantemente, identifica primero cómo reemplazar cada función; una carpeta de archivos por sí sola no sustituye esos servicios.

![Inventario de páginas](/assets/img/posts/2026-12-29-squarespace-a-html-inventario-para-comprobar-una-exportacion-estatica/image-01-4b5a3f6c7f8e.webp)

## Prepara un inventario antes de exportar

Abre el sitio publicado y anota las rutas que deben seguir funcionando. Incluye inicio, servicios, contacto, entradas del blog, galerías y páginas legales. Añade páginas que reciben visitas desde campañas o enlaces antiguos, aunque no aparezcan en el menú. Si el sitio está protegido, confirma que tienes autorización y la contraseña necesaria antes de utilizar cualquier exportador.

Usa esta ficha por cada tipo de página; no necesitas rellenar una fila por cada foto, pero sí por cada plantilla o función distinta:

| Elemento | Qué registrar | Prueba de aceptación |
|---|---|---|
| Ruta | Dirección actual y destino esperado | Abre directamente y desde el menú |
| Contenido | Título, texto, imágenes y fecha de revisión | Coincide con la versión aprobada |
| Interacción | Galería, formulario o botón | Responde y completa la acción prevista |
| Dependencia | Servicio externo, integración o cuenta | Tiene responsable y plan de sustitución |
| Búsqueda | Título, descripción y enlaces relevantes | Son coherentes en la copia publicada |

Marca cada fila como pendiente, aprobada o bloqueada. Por ejemplo, una página de contacto puede verse perfecta y seguir bloqueada si el formulario no entrega mensajes. Esta distinción evita confundir una captura visual con una migración terminada.

## Exporta el sitio y conserva el original

1. Entra en [ExFlow para Squarespace](https://exflow.site/squarespace) e introduce la dirección del sitio publicado.
2. Revisa las opciones de exportar todas las páginas, CSS, JavaScript e imágenes. Elige la opción de extensión `.html` solo si encaja con las rutas que admite tu alojamiento de destino.
3. Ejecuta la exportación y descarga el ZIP. Guarda el archivo original con una fecha y conserva una segunda copia fuera del ordenador principal.
4. Descomprime una copia de trabajo. Comprueba que hay archivos para las páginas esperadas y carpetas de recursos; no borres el sitio de origen durante esta prueba.
5. Publica la copia en un entorno de prueba del alojamiento elegido. ExFlow también describe opciones de sincronización con Git, S3 o FTP y alojamiento propio; comprueba las condiciones de tu plan antes de elegirlas.

La exportación sirve como punto de partida, no como garantía de que cada función dinámica sobrevivirá. Compara las rutas reales del ZIP y del servidor con tu inventario. Abrir un archivo con doble clic puede ser útil para una primera mirada, pero no reemplaza la prueba bajo HTTP en el alojamiento: las rutas y los scripts pueden comportarse de otra manera.

![Archivos exportados](/assets/img/posts/2026-12-29-squarespace-a-html-inventario-para-comprobar-una-exportacion-estatica/image-02-6f546e5bea71.webp)

## Comprueba páginas, recursos y funciones

Empieza por una página representativa de cada tipo. Abre la dirección directamente, recarga y navega desde el menú. Revisa versión móvil y escritorio, tipografías, imágenes que aparecen al desplazarte, vídeos y galerías. Una imagen ausente puede deberse a una ruta distinta o a un recurso que no se descargó; localiza el archivo y vuelve a exportar o corrige la referencia antes de dar la página por aprobada.

Después prueba los enlaces internos y externos, incluidos los del pie de página. Comprueba títulos y descripciones en el código de las páginas importantes. Si una ruta cambia, prepara una redirección en el alojamiento cuando este lo permita y prueba la dirección antigua. Nuestra guía sobre [enlaces compartidos al mover Webflow](https://herramientas-y-tutoriales.github.io/2026/12/23/como-mover-webflow-a-hosting-estatico-sin-perder-enlaces-compartidos/) explica una revisión de rutas que también resulta útil para esta planificación, aunque los detalles de plataforma sean distintos.

Para formularios, envía una prueba controlada y verifica su recepción; si no funciona, configura un proveedor compatible y repite la prueba. Revisa también analítica, reservas, búsquedas, pagos y cualquier integración con datos personales. No des por aprobada una página solo porque el botón se ve bien: documenta quién recibe la acción y qué ocurre después.

![Revisión de enlaces](/assets/img/posts/2026-12-29-squarespace-a-html-inventario-para-comprobar-una-exportacion-estatica/image-03-d576d1556068.webp)

## ¿Cuándo conviene cambiar el dominio?

Cuando todas las rutas críticas y funciones tengan una prueba aprobada, prepara el cambio de dominio con instrucciones del proveedor de alojamiento y del gestor del dominio. Anota la configuración anterior, la persona responsable y el procedimiento para volver atrás. No canceles Squarespace hasta confirmar que la copia pública funciona y que has conservado lo necesario para editar o recuperar contenido. La guía sobre [cambio de dominio de un sitio Framer con vuelta atrás](https://herramientas-y-tutoriales.github.io/2026/12/27/como-cambiar-el-dominio-de-un-sitio-framer-estatico-con-vuelta-atras/) ofrece una lista complementaria para planificar ese momento.

Si solo necesitas trasladar texto a WordPress, empieza por la exportación oficial y revisa sus límites. Si necesitas una copia estática del sitio visible, prueba [ExFlow para Squarespace](https://exflow.site/squarespace) con una web pequeña y compara el resultado con tu ficha. ExFlow también ofrece exportadores para [Webflow](https://exflow.site/webflow) y [Framer](https://exflow.site/framer).

El siguiente paso es sencillo: crea tu inventario con las cinco columnas anteriores y marca como bloqueada cualquier función que aún no tenga una prueba satisfactoria.
