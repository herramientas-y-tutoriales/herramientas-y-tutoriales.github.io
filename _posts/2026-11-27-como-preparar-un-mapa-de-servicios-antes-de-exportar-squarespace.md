---
layout: post
title: "Cómo preparar un mapa de servicios antes de exportar Squarespace"
description: "Crea un mapa de servicios para exportar tu sitio Squarespace, detectar funciones que no viajan con HTML y planificar un alojamiento estático."
date: 2026-11-27 10:33:27 +0000
categories: [herramientas, tutoriales]
tags: [squarespace, alojamiento-estatico, migracion-web, copias-de-seguridad, exflow]
canonical_url: ""
image: "/assets/img/posts/2026-11-27-como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/cover-fa7fc3b75efe.webp"
---

# Cómo preparar un mapa de servicios antes de exportar Squarespace

Si vas a sacar un sitio de Squarespace para alojarlo como web estática, no basta con descargar páginas: primero necesitas distinguir qué se convierte en archivos y qué sigue viviendo en un servicio. Un mapa de servicios de una sola hoja evita que el nuevo sitio se vea perfecto y, sin embargo, deje de recibir formularios, reservas o ventas. [ExFlow para Squarespace](https://exflow.site/squarespace) sirve para obtener la copia publicada en HTML, CSS, JavaScript y medios; tu mapa decide qué hay que conservar, sustituir o retirar antes de cambiar el dominio.

![Mapa visual de servicios activos de un sitio Squarespace](/assets/img/posts/2026-11-27-como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/image-01-5d4550b82361.webp)

## La copia estática no es una réplica de todos los servicios

Una web estática puede contener las páginas, imágenes, estilos, scripts y enlaces que el visitante carga en el navegador. Eso es muy valioso para un portfolio, una web de campaña terminada, un catálogo sin compra o una copia de seguridad que deba abrirse fuera de Squarespace. Pero ciertas acciones dependen de servidores: una consulta enviada por formulario, un cobro, una zona de miembros, las citas y una búsqueda interna necesitan un destino propio.

La página de ExFlow explica esta frontera con claridad: puede recorrer el sitio publicado, reescribir enlaces y descargar páginas, CSS, JavaScript, imágenes, vídeo, audio, fuentes y otros recursos públicos. También advierte que el checkout de Squarespace, los envíos de formularios, las áreas de miembros, la programación y la búsqueda no viajan como un servicio autónomo. Ese límite no es un fallo del export; es la pregunta que debes resolver antes de publicar la copia.

Mi regla corta: **si el visitante solo lee, mira o navega, anótalo como archivo; si deja datos, paga o inicia sesión, anótalo como servicio**.

## Haz el mapa en 20 minutos

Abre la web publicada en una ventana privada y recorre el menú como si fueras una persona que llega por primera vez. No empieces por el panel de administración: el objetivo es descubrir lo que realmente usa quien visita la web. Crea una tabla con estas cuatro columnas.

| Elemento visto en la web | Tipo | Decisión antes de moverla | Prueba de aceptación |
| --- | --- | --- | --- |
| Página Sobre mí, galería o artículo | Archivo | Exportar y conservar ruta | Carga, imágenes y metadatos correctos |
| Formulario de contacto | Servicio | Conectar un endpoint o servicio de formularios | Llega un mensaje de prueba |
| Botón Comprar | Servicio | Mantener plataforma de comercio o reemplazar flujo | Pedido de prueba en entorno seguro |
| Calendario o reserva | Servicio | Reinsertar la integración o retirar el CTA | Se puede completar una reserva de prueba |
| PDF descargable | Archivo | Confirmar que se copió y enlaza bien | Descarga desde móvil y escritorio |
| Buscador interno | Servicio | Sustituirlo o eliminarlo si el sitio es pequeño | La alternativa devuelve resultados útiles |

No necesitas adivinar la herramienta sustituta al principio. Basta con que cada fila tenga una decisión explícita: **mantener con otra integración, reemplazar, retirar o dejar para una segunda fase**. Es mejor retirar temporalmente un botón que promete una acción inexistente que conservarlo solo porque estaba en el diseño.

## Exporta la parte que sí es publicable

Con el mapa delante, usa el exportador específico de Squarespace. [ExFlow](https://exflow.site/squarespace) permite introducir la URL publicada, elegir CSS, JavaScript, imágenes/medios y todas las páginas, y descargar un ZIP o enviar el resultado a Git, S3, FTP o su alojamiento. Para un sitio protegido por contraseña de cara al público, la herramienta ofrece un campo para esa contraseña; un sitio no publicado sigue fuera del alcance de una captura de la web pública.

Antes de pulsar Exportar, prepara tres cosas sencillas:

1. **Una lista de rutas importantes.** Incluye inicio, contacto, las tres páginas con más tráfico, artículos recientes y cualquier landing que hayas compartido en campañas. Si tu sitio tiene contenidos que cambian con frecuencia, convierte esta lista en tu pequeño inventario de cada nueva exportación.
2. **Una carpeta con los recursos de marca.** Guarda por separado logotipo, favicon y documentos clave. Aunque el exportador recoge recursos enlazados, tener un original identificado te ayuda a detectar una omisión y a conservar una fuente de verdad.
3. **Un momento de congelación.** Anota la fecha y evita editar la web durante el recorrido y la descarga. Así sabrás qué versión estás comprobando.

Este enfoque también evita confundir una exportación nativa de contenido con una copia navegable de la web. Lo que necesitas para alojar una versión estática es un conjunto de archivos que reproduzca la parte pública, no solo textos que luego tendrías que reconstruir.

![Lista visual para revisar una copia estática](/assets/img/posts/2026-11-27-como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/image-02-9f8a7e1b965a.webp)

## Prueba el ZIP antes de tocar el dominio

No evalúes el resultado abriendo únicamente `index.html` con doble clic. Sube la copia a un entorno de prueba o sírvela localmente con un servidor sencillo para que las rutas y los recursos se comporten como lo harían en producción. Después revisa esta lista en móvil y escritorio:

- Las rutas prioritarias devuelven una página y no una pantalla de error.
- Navegación, pie, botones y enlaces externos llevan al destino correcto.
- Imágenes, vídeo, tipografías y descargas no dependen de una URL rota.
- Título, descripción y la imagen social aparecen en el código de cada página importante.
- Galerías, acordeones, carruseles y bloques con interacción conservan un comportamiento razonable.
- Los formularios, compra, membresía, reservas y búsqueda hacen exactamente lo que anotaste en el mapa: funcionan con su reemplazo, muestran un aviso temporal o ya no se presentan como disponibles.

Si estás preparando una entrega para otra persona, esta misma revisión se vuelve más clara con una [lista de dependencias para una entrega estática](https://outils-et-tutoriels.github.io/2026/11/22/exporter-un-site-framer-pour-une-remise-developpeur-la-carte-des-depen/). Y si el sitio tiene mucho contenido visual, el método de [conservar un original antes de hacer variantes](https://the-lean-ecommerce.github.io/2026/11/26/a-shopify-product-image-handoff-that-keeps-the-master-intact/) ayuda a separar los ficheros maestros de lo que vas a publicar.

## Decide el destino según tu siguiente tarea

Una vez que el ZIP pasa la prueba, el alojamiento es una decisión mucho más tranquila. Un repositorio Git encaja si quieres historial, revisión y despliegues repetibles. Un bucket compatible con S3 puede servir para una web estática que tu equipo ya administra desde infraestructura. FTP o SFTP todavía resuelve entregas en servidores tradicionales. Y un alojamiento administrado reduce pasos si no necesitas controlar la cadena de despliegue.

![Archivo exportado preparado para varios destinos de alojamiento](/assets/img/posts/2026-11-27-como-preparar-un-mapa-de-servicios-antes-de-exportar-squarespace/image-03-c361ffb3358f.webp)

No cambies el DNS todavía. Publica primero una URL temporal, pasa la lista de aceptación y guarda una pequeña ficha de entrega: fecha de exportación, URL de prueba, rutas revisadas, servicios reemplazados y responsable de cada pendiente. Es la misma disciplina que usarías al [probar una exportación de Webflow antes de apuntar el dominio](https://how-to-blog.gitlab.io/2026/11/26/how-to-test-a-webflow-static-export-before-you-point-your-domain/) o al [archivar un sitio Framer antes de cambios de acceso](https://how-to-blog.gitlab.io/2026/11/27/how-to-archive-a-framer-site-as-static-files-before-client-access-chan/): la copia no está lista porque existe; está lista cuando sabes qué hace y qué ya no hace.

## Cuándo no conviene convertir todo en estático

No todas las webs necesitan abandonar Squarespace. Si la tienda depende del checkout nativo, si las reservas son el corazón del negocio o si el equipo edita contenido a diario desde el panel, una migración completa puede añadir más mantenimiento que valor. En ese caso, el mapa sigue siendo útil como copia de seguridad, auditoría de dependencias o preparación para un rediseño, pero no obliga a cortar el servicio.

ExFlow también tiene exportadores dedicados para [Webflow](https://exflow.site/webflow) y [Framer](https://exflow.site/framer), aunque cada plataforma merece su propio inventario: no mezcles sus reglas solo por tener el mismo destino estático.

## La acción que desbloquea la exportación

Antes de exportar, abre una hoja y escribe cinco filas: contacto, compra, reservas, acceso privado y búsqueda. Marca archivo o servicio, asigna una decisión y una prueba. Después ejecuta una exportación de prueba con [ExFlow para Squarespace](https://exflow.site/squarespace). Esa media hora convierte un cambio de alojamiento incierto en una entrega que otra persona puede revisar con confianza.
