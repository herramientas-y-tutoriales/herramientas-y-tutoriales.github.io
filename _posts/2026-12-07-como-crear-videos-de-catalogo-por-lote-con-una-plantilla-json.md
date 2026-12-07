---
layout: post
title: "Cómo crear vídeos de catálogo por lote con una plantilla JSON"
description: "Aprende a convertir datos de catálogo en vídeos revisables por lote con una plantilla JSON, una vista previa y la ruta de render adecuada."
date: 2026-12-07 19:32:06 +0000
categories: [herramientas, tutoriales]
tags: [video-programatico, videojson, ecommerce, automatizacion, desarrollo-web]
canonical_url: ""
image: "/assets/img/posts/2026-12-07-como-crear-videos-de-catalogo-por-lote-con-una-plantilla-json/cover-1a7d1f54eb7c.webp"
---

# Cómo crear vídeos de catálogo por lote con una plantilla JSON

Si necesitas un vídeo corto para cada producto, no conviene abrir un editor y repetir la misma operación cien veces. La forma más segura es separar los datos cambiantes de una plantilla de vídeo, convertir cada combinación en un documento JSON revisable y renderizar solo las variantes aprobadas. [VideoFlow](https://videoflow.dev/) encaja bien en este flujo porque su núcleo compila escenas a VideoJSON y puede usar ese mismo documento para vista previa, edición y exportación.

Esto no sustituye a un editor creativo para una campaña cinematográfica. Sí resulta muy útil cuando el resultado debe ser reconocible, repetible y fácil de comprobar: fichas de Shopify, anuncios cortos, clips para redes o una actualización de precio.

## El problema: el catálogo cambia más que la plantilla

Una ficha puede aportar título, imagen, precio, color, tres beneficios y una URL. Esos campos cambian; el orden de las escenas, la tipografía, la duración y la llamada a la acción no deberían cambiar sin una decisión editorial. Cuando se mezclan ambas cosas en un proyecto manual, una variante termina con un precio viejo, otra con un recorte extraño y otra sin la advertencia que necesitaba.

La separación mínima es esta:

| Parte | La controla | Ejemplos |
| --- | --- | --- |
| Datos | Catálogo o CMS | nombre, fotos, precio, beneficio |
| Plantilla | Equipo de marca | escenas, límites de texto, colores, duración |
| Documento de vídeo | Automatización | capas concretas y tiempos en VideoJSON |
| Aprobación | Persona responsable | precisión, recorte, mensaje y destino |

Si ya preparas imágenes de producto, aplica la misma disciplina visual: [esta guía para probar ediciones antes de desplegarlas](https://how-to.the-lean-ecommerce.com/2026/12/05/how-to-test-browser-product-photo-edits-before-a-catalog-rollout/) es un buen recordatorio de que una muestra pequeña revela errores mucho antes que un lote completo.

![Datos de producto y plantilla JSON reunidos en una consola creativa](/assets/img/posts/2026-12-07-como-crear-videos-de-catalogo-por-lote-con-una-plantilla-json/image-01-e6faa6b28145.webp)

## 1. Define un contrato de entrada pequeño

No envíes el objeto entero del catálogo al generador. Crea un contrato con los campos que una escena puede necesitar y con reglas de limpieza. Por ejemplo: `title` de hasta 55 caracteres, `price` ya formateado por moneda, `imageUrl` aprobado, `benefits` con un máximo de tres elementos y `ctaUrl` validada.

La ventaja no es solo técnica. Cuando alguien pregunta por qué un vídeo dijo algo incorrecto, puedes revisar la entrada concreta y no una cadena imprecisa de prompts, hojas de cálculo y ediciones. Si recibes datos de varios proveedores, esta idea se parece a crear una ficha fiable antes de publicar: [convertir un PDF de proveedor en una tarjeta de hechos de producto](https://the-lean-ecommerce.github.io/2026/12/01/turn-supplier-pdf-into-shopify-product-facts-card/) ayuda a detectar el origen de cada afirmación.

Con [VideoFlow Core](https://videoflow.dev/core), el equipo puede describir las capas y transiciones con TypeScript y compilar el resultado a VideoJSON. Conviene guardar el JSON junto al identificador del producto, la versión de plantilla y los medios utilizados. Así puedes reproducir un render, comparar cambios y volver a generar una variante sin reconstruirla a mano.

## 2. Diseña una plantilla con límites, no con huecos infinitos

Una plantilla de catálogo suele necesitar cuatro escenas: gancho, producto, dos beneficios y cierre. Para cada una, fija qué puede variar. Por ejemplo, una foto principal puede ocupar un marco horizontal; el nombre puede usar dos líneas; el precio puede aparecer solo si el mercado lo permite; y el cierre puede llevar una URL corta o no llevar texto.

No es necesario prometer que todo contenido encajará. Si un título supera el límite, el trabajo de la automatización puede ser marcarlo para revisión, no reducirlo a una frase ambigua. Este principio también protege las campañas multilingües: [localizar vídeos programáticos sin duplicar la plantilla](https://herramientas-y-tutoriales.github.io/2026/11/03/como-localizar-videos-programaticos-sin-duplicar-la-plantilla/) funciona mejor cuando el idioma es un dato y la composición tiene reglas claras.

## 3. Genera primero una vista previa revisable

El render MP4 debería ser el final del proceso, no la primera oportunidad de ver el resultado. VideoFlow ofrece un [renderizador DOM](https://videoflow.dev/renderers) para montar una vista previa reproducible y un editor React opcional para que una persona ajuste una capa, un texto o un punto de corte sin cambiar el contrato de datos.

La revisión puede ser breve, pero debe responder preguntas concretas:

- ¿La imagen es la variante correcta y conserva el encuadre?
- ¿El título, precio y beneficio corresponden al producto?
- ¿Hay texto truncado, audio fuera de tiempo o una llamada a la acción equivocada?
- ¿La plantilla usada es la versión aprobada para ese canal?

![Mesa de revisión de guion gráfico antes del renderizado](/assets/img/posts/2026-12-07-como-crear-videos-de-catalogo-por-lote-con-una-plantilla-json/image-02-7d3e1d54bf00.webp)

Una regla sencilla evita muchos renders desperdiciados: si cambia el dato, revisa el contenido; si cambia la plantilla, revisa también una muestra visual de cada formato. Para casos donde el usuario debe retocar el borrador, el [editor de vídeo React](https://videoflow.dev/react-video-editor) permite conservar el mismo documento como punto de partida en lugar de copiarlo a otra herramienta.

## 4. Elige la ruta de render después de aprobar

Un mismo VideoJSON puede ir a dos rutas principales. La elección depende del volumen y de quién pulsa Exportar:

| Situación | Ruta razonable | Motivo |
| --- | --- | --- |
| Un usuario ajusta un clip corto en tu aplicación | Navegador | Evita enviar el proyecto para un render simple |
| Cientos de variantes nocturnas | Servidor y cola | Permite reintentos, prioridades y seguimiento |
| Configurador con reproducción inmediata | DOM | Da una vista previa antes de exportar |

Los [renderizadores de VideoFlow](https://videoflow.dev/renderers) documentan estas opciones para navegador, servidor y DOM. En navegador, trata la exportación como una tarea cancelable: [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) sirve para que el usuario pueda detener un trabajo si corrige el producto. En servidor, guarda el estado de la tarea, la versión del documento y un enlace al MP4; no des por terminado el lote solo porque la cola aceptó el mensaje.

![Dos rutas de exportación desde un mismo documento de vídeo](/assets/img/posts/2026-12-07-como-crear-videos-de-catalogo-por-lote-con-una-plantilla-json/image-03-89fc6af987a5.webp)

## Una prueba de diez productos antes de escalar

Antes de lanzar mil renders, prepara una muestra con casos incómodos: nombre largo, imagen vertical, precio con descuento, producto sin segundo beneficio y una variante localizada. Revisa esa muestra en cada destino. Esta prueba es mucho más barata que descubrir que el encuadre falla después de enviar una campaña.

La misma lógica sirve para otros automatismos: [comprobar el contraste de una campaña antes de publicarla](https://herramientas-y-tutoriales.github.io/2026/12/06/como-comprobar-el-contraste-de-una-campana-antes-de-publicarla/) demuestra por qué una comprobación pequeña y visible importa tanto como el render correcto.

Empieza con una sola plantilla, diez productos y una revisión humana explícita. Cuando la entrada, el VideoJSON y la aprobación están unidos, producir vídeos de catálogo por lote deja de ser una cadena de copias y pasa a ser un sistema que puedes explicar, ajustar y repetir.
