---
layout: post
title: "Cómo mover Webflow a hosting estático sin perder enlaces compartidos"
description: "Guía para publicar una exportación estática de Webflow sin romper rutas, redirecciones ni vistas previas compartidas."
date: 2026-12-23 15:30:40 +0000
categories: [herramientas, tutoriales]
tags: [webflow, hosting-estatico, migracion-web, seo, herramientas]
canonical_url: ""
image: "/assets/img/posts/2026-12-23-como-mover-webflow-a-hosting-estatico-sin-perder-enlaces-compartidos/cover-5dee2573d0e8.webp"
---

# Cómo mover Webflow a hosting estático sin perder enlaces compartidos

Mover una web de Webflow a hosting estático puede conservar sus páginas y su diseño, pero solo si tratas las URLs como parte del producto. La forma segura es exportar, inventariar las rutas que ya circulan, probar el sitio en un dominio de ensayo y activar el dominio solo cuando cada URL importante responda donde corresponde. [ExFlow para Webflow](https://exflow.site/webflow) sirve para obtener la copia estática —HTML, CSS, JavaScript, medios y páginas públicas—; el trabajo que evita sorpresas es el corte de rutas.

No es una guía para rediseñar ni para cambiar todos tus enlaces. Es un método pequeño para que una ficha enlazada desde una newsletter, una campaña o un perfil social siga llevando a la gente al lugar correcto.

![Tarjetas de rutas para inventariar enlaces de una web](/assets/img/posts/2026-12-23-como-mover-webflow-a-hosting-estatico-sin-perder-enlaces-compartidos/image-01-0ffee0cbca57.webp)

## Antes de exportar: decide qué URL debe sobrevivir

Una exportación estática no convierte por sí sola cada servicio de Webflow en un equivalente. Sí puede dejarte una copia portátil del sitio publicado: ExFlow indica que recorre las páginas públicas, recoge activos y reescribe enlaces a rutas locales. Pero un formulario nativo, una búsqueda, el editor o un checkout necesitan un servicio que siga existiendo del otro lado.

Empieza por una lista corta de URLs que no pueden fallar. No hace falta documentar todo el sitio a mano. Prioriza:

- La portada, contacto y páginas de campaña activas.
- Las fichas CMS más enlazadas: artículos, casos, productos o portfolio.
- URLs que salen en anuncios, email, QR, biografías y documentos descargables.
- Rutas antiguas que hoy redirigen a una página nueva.
- La página de error y cualquier subdominio que también vayas a mover.

Para cada fila añade cuatro columnas: URL actual, destino esperado, prioridad y decisión. Las decisiones útiles son **mantener**, **redirigir** o **retirar con una explicación**. Esa mini tabla es tu contrato de publicación. Si tu Webflow usa CMS, completa primero la [revisión de CMS y activos antes del cambio](https://herramientas-y-tutoriales.github.io/2026/12/02/exportar-webflow-a-html-revision-de-cms-y-activos-antes-del-cambio/): una página de colección que no se exporta no se arregla con una redirección ingeniosa.

## Exporta una copia que puedas inspeccionar

En ExFlow, usa la URL publicada de Webflow y activa los componentes que necesita tu sitio: páginas, CSS, JavaScript e imágenes o medios. Para una web con colecciones, selecciona la opción de recorrer todas las páginas públicas. La página de producto explica que el exportador puede incluir páginas CMS como HTML estático y descargar activos referenciados desde CSS o JavaScript.

Descarga el ZIP o envíalo a un repositorio Git si tu destino de hosting lo aprovecha. Git no es obligatorio, pero facilita comparar un export nuevo con el anterior y volver atrás si descubres un fallo. Si vas a publicar archivos `.html`, comprueba cómo los sirve tu host: una ruta con barra final y una ruta con extensión no siempre se comportan igual.

Hay un límite importante: que una página se vea no demuestra que sus funciones de servidor sigan vivas. Antes de mover el dominio, define el reemplazo de cada integración. Para los envíos, aquí tienes una guía específica de [cómo reemplazar formularios Webflow al autoalojar un sitio estático](https://herramientas-y-tutoriales.github.io/2026/12/12/como-reemplazar-formularios-webflow-al-autoalojar-un-sitio-estatico/).

![Prueba de un sitio estático antes de activar el dominio](/assets/img/posts/2026-12-23-como-mover-webflow-a-hosting-estatico-sin-perder-enlaces-compartidos/image-02-554e003332fa.webp)

## El corte que evita enlaces rotos: prueba con un dominio de ensayo

Sube el export a un dominio temporal o a la URL de preview del proveedor de hosting. Este paso separa dos preguntas que a menudo se mezclan: “¿se descargaron los archivos?” y “¿se sirven igual que en producción?”.

Prueba en móvil y escritorio, y abre una ventana privada. Navega desde la portada, pero también pega directamente cada URL prioritaria de tu lista. Así detectas rutas que solo fallan al entrar desde fuera, recursos que aún apuntan a un dominio antiguo y errores que oculta una sesión iniciada.

Usa esta tabla como criterio para pasar a producción:

| Señal | Qué revisar en el ensayo | Cuándo no avanzar |
| --- | --- | --- |
| Ruta | La URL abre la página esperada, con o sin barra según tu host | Devuelve 404 o carga una página distinta |
| Redirección | La URL vieja llega al destino en un solo salto razonable | Hay bucle, cadena larga o destino genérico |
| Activos | Imágenes, fuentes, vídeo y CSS cargan sin referencias al dominio anterior | Faltan recursos o aparecen errores de consola |
| Compartir | El título, descripción e imagen al pegar el enlace corresponden a la página | Se muestra una vista previa vieja, vacía o de otra página |
| Conversión | Formularios, reservas o botones de pago llevan al servicio previsto | El visitante envía datos a un endpoint inexistente |

No intentes “arreglar” todos los 404 redirigiéndolos a la portada. Para un lector, eso es casi tan confuso como una página no encontrada; para una campaña, además oculta cuál era el enlace que falló.

## Conserva los metadatos que viajan con el enlace

Cuando alguien comparte una URL, no comparte solo la página: comparte su título, descripción e imagen de vista previa. Por eso, antes del cambio, abre las páginas prioritarias en una herramienta de inspección de enlaces de la red donde tengas campaña activa, o al menos revisa el HTML publicado.

Busca estos elementos en cada página importante:

- Un `title` y una meta descripción que correspondan a la página.
- Etiquetas Open Graph, sobre todo `og:title`, `og:description`, `og:image` y `og:url`.
- Una URL canónica que apunte al dominio final, no al de ensayo.
- Una imagen de previsualización accesible por HTTPS.

El dominio de ensayo debe ayudarte a encontrar errores, no convertirse en la URL canónica. Configura el dominio final, HTTPS y las redirecciones antes de actualizar canonicals. Después, vuelve a compartir una URL de prueba: muchas plataformas guardan la vista previa en caché y pueden tardar en renovar la imagen.

![Mesa de revisión de enlaces y vistas previas tras una migración](/assets/img/posts/2026-12-23-como-mover-webflow-a-hosting-estatico-sin-perder-enlaces-compartidos/image-03-ee872dff40e9.webp)

## Activa el dominio por etapas

Con el ensayo aprobado, prepara la configuración de redirecciones en el host nuevo y conserva la lista de rutas como un archivo de trabajo. En cuanto el DNS apunte al nuevo sitio, repite el recorrido de URLs prioritarias desde una red normal y desde una ventana privada. Revisa también los enlaces de navegación, el sitemap y la página 404.

Para un sitio que evoluciona con frecuencia, conviene repetir este inventario antes de cada exportación. Una [copia de Webflow antes de un rediseño](https://herramientas-y-tutoriales.github.io/2026/09/16/como-crear-una-copia-de-webflow-antes-de-un-rediseno/) reduce el riesgo de que la única referencia a una URL o un recurso esté en una versión que ya no está publicada. Y si el caso es Framer, el problema sigue siendo parecido pero no idéntico: revisa qué [servicios debes reconectar al sacar un sitio Framer de Framer](https://herramientas-y-tutoriales.github.io/2026/12/06/que-servicios-debes-reconectar-al-sacar-un-sitio-framer-de-framer/).

ExFlow también ofrece exportadores específicos para [Framer](https://exflow.site/framer) y [Squarespace](https://exflow.site/squarespace). En los tres casos, la exportación te da archivos; la continuidad llega cuando compruebas rutas, servicios y señales de búsqueda antes de declarar terminado el cambio.

## Una regla simple para cerrar la migración

No des por terminado el traslado cuando el ZIP exista ni cuando la portada cargue. Ciérralo cuando las URLs que la gente ya conoce abran lo que prometen, las redirecciones tengan intención y una vista previa compartida represente la página correcta.

Haz hoy una lista de diez URLs que protegerías si cambiaras de host mañana. Después ejecuta una exportación de prueba con ExFlow y comprueba esa lista en un dominio de ensayo. Es una hora de trabajo que evita que una migración aparentemente tranquila corte el camino a tus mejores páginas.
