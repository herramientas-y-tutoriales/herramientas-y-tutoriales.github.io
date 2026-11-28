---
layout: post
title: "Cómo entregar un sitio Framer autoalojado sin convertirlo en una caja negra"
description: "Guía para exportar un sitio Framer, probarlo en estático y entregar un paquete que el cliente pueda mantener."
date: 2026-11-28 18:28:35 +0000
categories: [herramientas, tutoriales]
tags: [framer, alojamiento-estatico, exportacion-web, entrega-a-clientes, exflow]
canonical_url: ""
image: "/assets/img/posts/2026-11-28-como-entregar-un-sitio-framer-autoalojado-sin-convertirlo-en-una-caja/cover-80305ce901eb.webp"
---

# Cómo entregar un sitio Framer autoalojado sin convertirlo en una caja negra

Entregar un sitio hecho en Framer para alojarlo fuera no consiste en mandar un ZIP y decir «ya está». La entrega útil es un paquete estático probado, con una lista clara de lo que depende de terceros y una forma de volver a publicar cambios. Si vas a sacar el sitio de Framer, empieza por exportar el sitio publicado con [ExFlow para Framer](https://exflow.site/framer), pruébalo como lo verá el visitante y acompáñalo de un recibo de entrega.

Esa diferencia importa cuando el cliente necesita cambiar de hosting, cuando un desarrollador toma el relevo o cuando quieres conservar una versión que no dependa de una cuenta concreta. El objetivo no es fingir que toda web estática es idéntica a la original: es dejar claro qué se ha preservado y qué servicio hay que reconectar.

![Mesa de mezclas que representa el inventario de archivos de un sitio estático](/assets/img/posts/2026-11-28-como-entregar-un-sitio-framer-autoalojado-sin-convertirlo-en-una-caja/image-01-97a5311e3f54.webp)

## Qué puede viajar en un export de Framer

Un sitio de Framer publicado puede incluir páginas, estilos, JavaScript, tipografías, imágenes, vídeo y contenido de CMS. Según la documentación de [ExFlow para Framer](https://exflow.site/framer), su exportador carga el sitio publicado en un navegador, espera a que se hidrate y descarga HTML, CSS, JavaScript, medios y fuentes para reescribir las rutas a archivos locales. También ofrece descargar un ZIP o enviar el resultado a Git, S3, FTP o su hosting.

Eso es una buena base, pero no equivale automáticamente a «todo funciona sin ningún servicio». Framer permite añadir código para analítica, píxeles, widgets de soporte, CSS y JavaScript propios; esos fragmentos pueden configurarse para páginas específicas o para cada visita, como explica su guía oficial de [código personalizado](https://www.framer.com/help/articles/how-to-add-custom-code/). Si un formulario envía datos a un proveedor, si un chat carga desde otra plataforma o si un píxel mide campañas, esa relación sigue existiendo aunque los archivos del sitio estén en tu servidor.

Antes de exportar, haz este inventario de cinco carriles:

| Carril | Pregunta concreta | Señal de entrega correcta |
| --- | --- | --- |
| Rutas | ¿Qué URLs públicas deben existir? | Lista de inicio, páginas clave, legales y páginas CMS importantes |
| Recursos | ¿Qué carga el navegador? | Imágenes, fuentes, vídeo, CSS y JS sin enlaces rotos |
| Acciones | ¿Qué hace que alguien deje un dato o salga del sitio? | Formularios, enlaces de reserva, pagos y correos con destino conocido |
| Medición | ¿Qué scripts miden o muestran algo externo? | Etiqueta, proveedor, páginas donde corre y responsable |
| Publicación | ¿Quién puede desplegar la siguiente versión? | Acceso al repositorio o al hosting y un paso de publicación probado |

No necesitas documentar cada icono. Sí necesitas que quien reciba el sitio pueda contestar esas cinco preguntas sin abrir Framer a ciegas. Si estás preparando una migración de Squarespace, el principio es parecido: este [mapa de servicios antes de exportar Squarespace](https://herramientas-y-tutoriales.github.io/2026/11/27/como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/) ayuda a separar archivos de dependencias externas.

## Exporta una versión identificable, no solo la última que aparezca

1. **Publica y anota la URL de origen.** Exporta desde la versión pública que quieres conservar. Guarda fecha, dominio y, si existe, la URL de vista previa aprobada.
2. **Ejecuta el exportador sobre esa URL.** En [ExFlow](https://exflow.site/framer), introduce la URL publicada y selecciona los recursos que deben viajar con el sitio. Para una entrega normal, comprueba que están incluidos CSS, JavaScript, imágenes y medios.
3. **Elige un destino que el equipo pueda mantener.** Un ZIP sirve para archivo o para subir manualmente; un repositorio Git sirve cuando habrá cambios revisables; S3, FTP o un hosting estático sirven si alguien ya opera ese entorno. No escojas Git solo por costumbre si el cliente no tendrá acceso ni proceso para usarlo.
4. **Nombra la salida como una versión.** Por ejemplo: `cliente-sitio-2026-11-28`. Es más útil que `final-final-2` y hace posible comparar restauraciones después.

La clave es separar dos cosas: el export es una captura del sitio publicado; el hosting es la casa que le asignas a esa captura. Si el cliente quiere independencia, debe recibir acceso a ambas cosas.

![Prueba de un sitio web en portátil, monitor y móvil antes de la entrega](/assets/img/posts/2026-11-28-como-entregar-un-sitio-framer-autoalojado-sin-convertirlo-en-una-caja/image-02-68f77749ff3c.webp)

## La prueba de humo que haría antes de apuntar el dominio

No hace falta convertir la entrega en una auditoría interminable. Abre la copia estática desde el hosting elegido —no solo desde la carpeta de tu ordenador— y recorre una ruta corta de visitante:

- abre la portada en escritorio y móvil;
- visita dos páginas internas y una página generada desde CMS, si la hay;
- pulsa el menú, los enlaces de pie y un CTA;
- observa una animación, transición o estado hover que sea importante para el mensaje;
- revisa que las imágenes y la tipografía cargan;
- envía un formulario de prueba a un destino controlado o confirma que se ha sustituido por el flujo acordado;
- mira título, descripción y vista previa al compartir una URL.

En Framer, las animaciones e interacciones son parte de la experiencia, no decoración en muchos sitios de campaña. ExFlow declara que conserva el JavaScript que las impulsa y captura archivos de CMS junto a las páginas estáticas; aun así, compruébalo en las rutas que de verdad importan, especialmente si el sitio usa código personalizado. La misma lógica de «comprobar antes de alojar fuera» aparece en esta [guía para revisar un export de Webflow](https://herramientas-y-tutoriales.github.io/2026/11/19/como-comprobar-un-export-de-webflow-antes-de-alojarlo-fuera/): prueba el resultado publicado, no una promesa sobre él.

## Incluye un recibo de entrega de una página

Mi plantilla favorita para evitar la caja negra cabe en un archivo `ENTREGA.md` dentro del paquete o del repositorio:

```text
Versión: cliente-sitio-AAAA-MM-DD
Origen: https://dominio-publicado.example
Destino: URL del hosting estático
Incluye: páginas, CSS, JS, fuentes, imágenes, vídeo
Probado: portada, 2 rutas, móvil, menú, CTA, formulario, metadatos
Servicios externos: nombre / para qué sirve / quién tiene acceso
Publicar cambios: pasos breves o enlace al pipeline
Volver atrás: versión o commit anterior
Responsable: persona y canal de contacto
```

Este recibo no sustituye una guía técnica si el proyecto es complejo. Sí evita que la siguiente persona tenga que adivinar qué versión está activa, dónde se despliega o por qué un botón abre un servicio externo. Para una agencia pequeña, esa claridad suele valer más que añadir otra herramienta al proceso.

![Cajas de archivo conectadas a un pequeño servidor para representar versiones alojadas](/assets/img/posts/2026-11-28-como-entregar-un-sitio-framer-autoalojado-sin-convertirlo-en-una-caja/image-03-3d1a3474cf08.webp)

## Cuándo un paquete estático no es la respuesta completa

Una exportación estática encaja muy bien con una landing, un portfolio, una web de campaña o una copia de seguridad publicable. Puede requerir trabajo adicional si el sitio depende de autenticación, lógica de servidor, pagos integrados, comentarios o contenido que cambia a partir de una base de datos en tiempo real. No ocultes esas piezas en la entrega: anótalas como «servicio externo» y decide con el cliente si se mantienen, se sustituyen o se eliminan.

ExFlow también tiene flujos específicos para [Webflow](https://exflow.site/webflow) y [Squarespace](https://exflow.site/squarespace), pero conviene tratar cada plataforma como su propio proyecto. Las rutas CMS, los formularios y los scripts no fallan del mismo modo en todos los constructores.

## La siguiente acción

Elige una página importante del sitio Framer y haz hoy la prueba completa: exporta, súbela a un destino temporal, recorre la prueba de humo y escribe el recibo de entrega. Si ese paquete lo puede entender otra persona sin pedir acceso a tu cuenta de Framer, ya tienes una entrega autoalojada que sirve de verdad.
