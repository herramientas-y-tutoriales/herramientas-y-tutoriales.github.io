---
layout: post
title: "Cómo reemplazar formularios Webflow al autoalojar un sitio estático"
description: "Aprende a inventariar, sustituir y probar los formularios Webflow antes de publicar una copia estática autoalojada."
date: 2026-12-12 22:26:39 +0000
categories: [herramientas, tutoriales]
tags: [webflow, formularios, hosting-estatico, migracion-web, exflow]
canonical_url: ""
image: "/assets/img/posts/2026-12-12-como-reemplazar-formularios-webflow-al-autoalojar-un-sitio-estatico/cover-5fda02803148.webp"
---

# Cómo reemplazar formularios Webflow al autoalojar un sitio estático

Cuando exportas un sitio Webflow para alojarlo por tu cuenta, el diseño puede viajar muy bien, pero los formularios no: Webflow deja de procesar los envíos fuera de su hosting. La salida práctica es sencilla: antes de cambiar el dominio, inventaría cada formulario, decide qué destino recibirá cada dato y prueba el recorrido completo en el nuevo host.

Un exportador como [ExFlow para Webflow](https://exflow.site/webflow) sirve para llevarte las páginas, estilos, scripts, medios y rutas CMS como archivos estáticos. Eso resuelve la copia del sitio; el trabajo aparte es conservar la función de contacto, presupuesto o suscripción sin dar por hecho que un botón bonito sigue conectado a algo.

![Inventario de formularios y destinos para una migración](/assets/img/posts/2026-12-12-como-reemplazar-formularios-webflow-al-autoalojar-un-sitio-estatico/image-01-7ac99f60c90e.webp)

## Primero: separa la apariencia del circuito de datos

Un formulario tiene dos partes. La visible es el bloque con campos y botón. La invisible es el circuito que valida, guarda, avisa a alguien y quizá inicia una automatización. En Webflow, los envíos pueden consultarse en la configuración del sitio y sus notificaciones se configuran por formulario; al servir una copia externa, [Webflow indica que debes usar una herramienta externa o una integración de terceros](https://help.webflow.com/hc/en-us/articles/33961344521235-Form-submissions).

No hace falta convertir esta migración en un proyecto enorme. Sí hace falta no perder un caso importante porque el sitio nuevo “parece” terminado. Empieza por una ficha por formulario:

| Qué anotar | Ejemplo | Por qué importa |
| --- | --- | --- |
| Ubicación y nombre | Contacto del pie | Encuentra copias y variantes |
| Objetivo | Solicitar demo | Define quién debe recibirlo |
| Campos y adjuntos | Nombre, email, mensaje | Evita perder datos necesarios |
| Destino actual | Aviso a ventas | Identifica la dependencia real |
| Nuevo receptor | Endpoint propio o servicio de formularios | Hace explícito el reemplazo |
| Prueba de aceptación | Envío real con correo de prueba | Confirma el recorrido completo |

Incluye formularios escondidos en páginas de campaña, modales, pie de página y páginas CMS. Si el sitio tiene una descarga a cambio de email, ese también es un formulario, aunque visualmente sea solo un campo y un botón. Esta misma idea de sacar a la luz dependencias evita sorpresas al [preparar un mapa de servicios antes de exportar Squarespace](https://herramientas-y-tutoriales.github.io/2026/11/27/como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/).

## Elige un destino según lo que debe ocurrir después

No todos los formularios merecen el mismo reemplazo. Para un contacto sencillo puede bastar un endpoint de un proveedor de formularios que reenvíe el mensaje por correo. Para solicitudes de presupuesto, quizá necesitas un servicio que conecte con tu CRM. Para altas de newsletter, usa directamente la integración o API de la plataforma de email que ya empleas.

La regla útil es esta: **elige el destino por el siguiente paso, no por el aspecto del formulario**. Si la persona de ventas debe actuar en diez minutos, prueba también la notificación. Si el dato entra en una lista, verifica que llega con las etiquetas correctas. Si pides archivos, revisa el límite de tamaño, dónde se almacenan y quién puede acceder.

No prometas que una copia estática reemplaza una base de datos o un checkout. La propia documentación de ExFlow explica que una exportación estática conserva el sitio publicado y sus recursos, mientras que los servicios que requieren servidor —como el procesamiento nativo de formularios— necesitan una alternativa. Para una revisión más amplia de páginas CMS y activos, te puede servir esta guía de [exportar Webflow a HTML](https://herramientas-y-tutoriales.github.io/2026/12/02/exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/).

![Prueba de un formulario tras exportar un sitio Webflow](/assets/img/posts/2026-12-12-como-reemplazar-formularios-webflow-al-autoalojar-un-sitio-estatico/image-02-bb869ff143c6.webp)

## Cambia el endpoint y conserva el mensaje útil

Una vez elegido el receptor, ajusta el HTML o el script del formulario exportado según las instrucciones de ese servicio. Hazlo en una rama o carpeta de prueba, no directamente en la única copia que vas a publicar. Conserva tres detalles que suelen escaparse:

1. **El método y los nombres de los campos.** El destino puede esperar nombres concretos; cambiar `email` por otra etiqueta puede dejar un dato vacío.
2. **La respuesta al usuario.** Tras enviar, muestra confirmación clara y explica qué pasará después. Un mensaje visual sin recepción real es el fallo más engañoso de todos.
3. **La protección contra spam y la privacidad.** Si recoges datos personales, revisa consentimiento, enlace de privacidad, CAPTCHA o filtro antispam y acceso a los mensajes.

Si el sitio tiene varios idiomas o formularios que parecen idénticos, envía una prueba desde cada variante. Es el equivalente funcional de comprobar que las rutas sobreviven a un cambio: el botón puede existir en todas las páginas y fallar solo en una. Al sacar otros servicios de un constructor, también conviene documentar responsables y sustitutos; aquí tienes una lista útil sobre [qué servicios reconectar al sacar un sitio Framer](https://herramientas-y-tutoriales.github.io/2026/12/06/que-servicios-debes-reconectar-al-sacar-un-sitio-framer-de-framer/).

## Haz una prueba de tres minutos antes de cambiar DNS

Mi comprobación mínima es corta y repetible. Publica la copia estática en una URL temporal, abre cada formulario desde móvil y escritorio, y envía un registro de prueba con un identificador que puedas buscar, por ejemplo `PRUEBA-12DIC`. Después confirma esta cadena:

- El navegador no muestra error y aparece el mensaje de confirmación correcto.
- El destinatario recibe el envío una sola vez.
- Los campos, el consentimiento y los adjuntos llegan completos cuando aplican.
- La automatización posterior se ejecuta, si existe.
- La persona que atenderá mensajes sabe dónde mirar y cómo responder.

Guarda una captura o un correo de esa prueba junto al ZIP o al repositorio del export. Es una pequeña “receta de entrega”: deja claro que el sitio no solo carga, sino que sigue escuchando. Si necesitas un ejemplo de la misma disciplina aplicada a Framer, revisa [cómo mantener activos los formularios tras sacarlo de Framer](https://herramientas-y-tutoriales.github.io/2026/12/07/como-mantener-activos-los-formularios-al-sacar-un-sitio-framer-de-fram/).

![Archivo y despliegue verificado de un sitio estático](/assets/img/posts/2026-12-12-como-reemplazar-formularios-webflow-al-autoalojar-un-sitio-estatico/image-03-759274baef30.webp)

## Dónde encaja ExFlow en este cambio

El objetivo de [ExFlow](https://exflow.site/webflow) no es inventar un backend: te entrega una copia estática del sitio publicado, con HTML, CSS, JavaScript, imágenes y páginas públicas, para descargarla o enviarla a Git, S3, FTP o su hosting. Eso resulta especialmente útil porque puedes separar dos decisiones: primero validar que la copia conserva rutas y presentación; después conectar conscientemente los servicios que requieren procesamiento.

Antes de publicar definitivamente, revisa enlaces, imágenes, metadatos, redirecciones y formularios en el host final. Webflow, Framer y Squarespace no se exportan con exactamente las mismas dependencias, pero ExFlow también ofrece exportadores específicos para [Framer](https://exflow.site/framer) y [Squarespace](https://exflow.site/squarespace).

La próxima vez que autoalojes un sitio Webflow, no te limites a mirar si la portada carga. Haz la ficha de cada formulario, asigna su destino y guarda una prueba de recepción. Después sí: exporta la copia con ExFlow, publica primero en una URL temporal y cambia el dominio cuando el circuito completo funcione.
