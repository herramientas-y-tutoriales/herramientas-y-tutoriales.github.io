---
layout: post
title: "Cómo decidir si un detalle de Shopify va en metafield, metaobjeto o página"
description: "Elige metafields, metaobjetos o páginas compartidas para ordenar los detalles de Shopify sin duplicar contenido ni esconder información útil."
date: 2026-12-13 10:34:27 +0000
categories: [herramientas, tutoriales]
tags: [shopify, metafields, metaobjetos, fichas-de-producto, ecommerce]
canonical_url: ""
image: "/assets/img/posts/2026-12-13-como-decidir-si-un-detalle-de-shopify-va-en-metafield-metaobjeto-o-pag/cover-2f107a420c25.webp"
---

# Cómo decidir si un detalle de Shopify va en metafield, metaobjeto o página

Cuando una ficha de Shopify crece, el problema no se resuelve añadiendo más pestañas: primero hay que decidir dónde vive cada dato. Usa un **metafield** para un detalle propio de un producto, un **metaobjeto** cuando ese bloque tiene varios campos y se reutiliza, y una **página compartida** cuando el texto es igual para muchas fichas. Después, una herramienta como [Supra Tabs & Accordions](https://apps.shopify.com/supra-tabs-accordions) puede mostrar cada fuente con tabs en escritorio y acordeones en móvil, sin volver a editar el tema.

La regla evita dos extremos muy habituales: copiar la misma política en cincuenta descripciones o convertir cada producto en una pequeña base de datos imposible de mantener.

![Mapa visual para elegir el origen de los datos de producto](/assets/img/posts/2026-12-13-como-decidir-si-un-detalle-de-shopify-va-en-metafield-metaobjeto-o-pag/image-01-7d627b6bb4ad.webp)

## La pregunta que decide el origen

Antes de crear un campo, toma un detalle concreto —por ejemplo, la garantía de una cafetera— y contesta estas tres preguntas:

1. **¿Cambia de un producto a otro?** Si cambia, necesita una fuente ligada al producto.
2. **¿Es una sola pieza de información o un conjunto?** Un material único no se comporta igual que una tabla de medidas con varias columnas.
3. **¿Quién debe actualizarlo y cuántas veces?** Un texto legal común no gana nada por vivir repetido en cada SKU.

| Si el detalle es… | Mejor origen | Ejemplo |
| --- | --- | --- |
| Un valor único por producto | Metafield | `material`, `capacidad`, `cuidados` |
| Un bloque con campos relacionados y reutilizable | Metaobjeto | guía de tallas, tabla de ingredientes, garantía |
| Exactamente el mismo para muchas fichas | Página de Shopify | envíos, devoluciones, contacto |
| Texto que presenta solo ese producto | Descripción | qué es, para quién sirve, matices de compra |

Shopify define los metafields como campos personalizados que amplían recursos como el producto; son una buena casa para un dato particular, con tipo y validación. Los metaobjetos, en cambio, son estructuras con varios campos que se pueden referenciar y reutilizar. Esa distinción es mucho más útil que pensar en “más campos” frente a “menos campos”. [La documentación de metafields de Shopify](https://shopify.dev/docs/apps/build/metafields) y su [guía de metaobjetos](https://shopify.dev/docs/apps/build/metaobjects) explican ese reparto.

## Un ejemplo: una tienda con ropa, cosmética y pequeños electrodomésticos

Imagina un catálogo que no se parece a sí mismo. La camiseta necesita composición, cuidados y guía de talla. La crema necesita ingredientes y modo de uso. La batidora necesita potencia, accesorios y garantía. Obligar a las tres a tener las mismas pestañas deja huecos, etiquetas absurdas o contenido duplicado.

![Tres tipos de producto reunidos bajo una misma estructura de detalles](/assets/img/posts/2026-12-13-como-decidir-si-un-detalle-de-shopify-va-en-metafield-metaobjeto-o-pag/image-02-109f60c84764.webp)

Yo partiría de este pequeño contrato de contenido:

- **Descripción:** el argumento de compra específico: corte de la camiseta, textura de la crema o uso principal de la batidora.
- **Metafields:** composición para la camiseta, volumen para la crema, potencia para la batidora. Solo aparecen cuando existe el valor.
- **Metaobjetos:** una guía de talla con medidas relacionadas; una ficha de ingredientes que puede usarse en varios productos; una garantía que combina periodo, cobertura y exclusiones.
- **Página compartida:** envíos y devoluciones. No cambian por producto, así que un único enlace evita divergencias.

Si tienes muchas variantes, separa primero lo que realmente cambia de una variante de lo que describe al producto padre. Para el mismo ejercicio de limpieza de catálogo, puede venirte bien esta guía sobre [cómo renombrar SKU de Shopify en masa sin romper variantes](https://herramientas-y-tutoriales.github.io/2026/11/18/como-renombrar-sku-de-shopify-en-masa-sin-romper-variantes/): la idea de proteger la relación entre dato y variante vale igual aquí.

## Después, presenta las fuentes sin esconderlas

Con las fuentes claras, ya tiene sentido decidir cómo se leen. Supra Tabs & Accordions permite construir un conjunto, asignarlo por colección, etiqueta, proveedor, tipo o productos concretos, y usar contenido de descripciones, campos por producto, páginas o archivos. La ficha de la app confirma además que un mismo bloque puede mostrarse como pestañas en escritorio y acordeones en móvil.

El truco no es crear una pestaña por cada dato. Agrupa por pregunta del comprador:

- **“¿Me sirve?”**: compatibilidad, talla o medidas.
- **“¿Cómo es?”**: materiales, ingredientes o especificaciones.
- **“¿Qué pasa después?”**: cuidados, garantía y devolución.

Una guía de tallas, por ejemplo, merece ser visible antes de la política de devoluciones. Puedes complementar esa decisión con este [checklist de guía de tallas para Shopify antes de publicar](https://herramientas-y-tutoriales.github.io/2026/11/13/checklist-de-guia-de-tallas-para-shopify-antes-de-publicar/). Y si tu catálogo usa muestras, define también qué información pertenece a la variante y cuál al producto enlazado: aquí tienes una explicación de [cuándo usar variantes y cuándo enlazar productos](https://herramientas-y-tutoriales.github.io/2026/11/21/muestras-de-color-en-shopify-cuando-usar-variantes-y-cuando-enlazar-pr/).

## Prueba el sistema con tres productos antes de extenderlo

No apliques el primer conjunto a todo el catálogo por entusiasmo. Elige tres fichas deliberadamente distintas: una con todos los datos, una con datos mínimos y una con una excepción real. Revisa estas seis cosas:

![Lista de revisión para una página de producto adaptable](/assets/img/posts/2026-12-13-como-decidir-si-un-detalle-de-shopify-va-en-metafield-metaobjeto-o-pag/image-03-99c2e89239e5.webp)

1. Cada etiqueta responde a una pregunta comprensible, no al nombre técnico de un campo.
2. Ninguna sección vacía llega a la ficha.
3. El dato específico aparece en el producto correcto.
4. El bloque reutilizable muestra todos sus campos y no una versión pegada a mano.
5. La página compartida se abre y conserva un texto único y actualizado.
6. En móvil, el orden de acordeones sigue el orden de decisión del comprador.

Este control también sirve para detectar contenido que debería dejar de ser una imagen. Si la información es texto estructurado, un campo editable suele ser más fácil de corregir y de mantener accesible que una captura. En cambio, para revisar la foto que acompaña la ficha, usa un proceso aparte como el de [revisar una foto de producto antes de publicarla en Shopify](https://herramientas-y-tutoriales.github.io/2026/11/04/como-revisar-una-foto-de-producto-antes-de-publicarla-en-shopify/).

## No confundas la presentación con la fuente

Las pestañas y los acordeones ordenan la lectura; no arreglan datos inconexos. Primero crea un mapa simple de fuentes, prueba tres productos y solo después añade el bloque a la plantilla de producto. Las extensiones de tema de Shopify se construyen alrededor de bloques de app, así que esta separación entre contenido y presentación es una forma prudente de mantener el tema más estable.

Si necesitas una capa de presentación sin editar código de tema una y otra vez, [instala Supra Tabs & Accordions desde la Shopify App Store](https://apps.shopify.com/supra-tabs-accordions). Es gratuita y está pensada para aplicar un conjunto de contenido a partes del catálogo; conserva tus datos de Shopify como fuente y te deja concentrarte en que cada detalle aparezca donde ayuda a decidir.

El siguiente paso es muy concreto: abre tres fichas distintas, escribe al lado de cada detalle “producto”, “bloque reutilizable” o “texto común”, y crea solo el primer campo que supere esa prueba.
