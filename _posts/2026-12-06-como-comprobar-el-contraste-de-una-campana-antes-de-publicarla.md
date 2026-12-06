---
layout: post
title: "Cómo comprobar el contraste de una campaña antes de publicarla"
description: "Una revisión breve de contraste para textos, botones y foco antes de publicar una campaña o una página de producto."
date: 2026-12-06 17:36:45 +0000
categories: [herramientas, tutoriales]
tags: [accesibilidad, diseno-web, contraste, campanas, herramientas-online]
canonical_url: ""
image: "/assets/img/posts/2026-12-06-como-comprobar-el-contraste-de-una-campana-antes-de-publicarla/cover-b2fcd4b6e7c6.webp"
---

Si vas a publicar una campaña, revisa el contraste antes de programarla: compara el texto con su fondo, los botones con lo que los rodea y el foco del teclado con la superficie donde aparece. Para una comprobación rápida, el texto normal suele necesitar 4,5:1; el texto grande y los controles visuales importantes, 3:1. No es una auditoría completa de accesibilidad, pero evita un error muy frecuente: una pieza bonita que parte de la audiencia no puede leer ni usar.

![Botones y muestras de color para comparar contraste](/assets/img/posts/2026-12-06-como-comprobar-el-contraste-de-una-campana-antes-de-publicarla/image-01-a3b797549c4d.webp)

## Por qué comprobar el contraste antes de publicar

Una campaña pequeña concentra muchas decisiones en muy poco espacio: una llamada a la acción, una foto, un descuento, una variante de color y un enlace. Si el botón amarillo se pierde sobre una foto clara o el texto rosa queda demasiado tenue en móvil, el problema no es solo estético. El mensaje tarda más en entenderse y la acción principal deja de ser evidente.

La referencia práctica para este control es [WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). Su criterio de contraste mínimo pide al menos 4,5:1 para texto normal y 3:1 para texto grande. El número es un umbral, no una puntuación redondeable: 4,499:1 no llega a 4,5:1.

Me gusta separar esta revisión de la revisión de voz. Si estás ajustando el copy de una promoción, primero conserva la idea principal —como en esta guía para [mejorar un post de X sin perder tu voz](https://herramientas-y-tutoriales.github.io/2026/12/04/como-mejorar-un-post-de-x-con-ia-sin-perder-tu-voz/)— y después comprueba que la presentación no le quite claridad.

## Qué comprobar: texto, controles y foco no son la misma prueba

Usa esta regla corta antes de abrir una herramienta:

| Elemento | Referencia útil | Qué comparar |
| --- | --- | --- |
| Texto normal | 4,5:1 | El color de la letra y su fondo real |
| Texto grande | 3:1 | La letra y el fondo real |
| Botón, icono o borde necesario | 3:1 | El elemento y los colores adyacentes |
| Indicador de foco | 3:1 como señal visual importante | El anillo o cambio de estado y lo que toca |

El texto grande no significa simplemente “un titular que parece grande”. WCAG lo relaciona con aproximadamente 24 px normal o 18,5 px en negrita, según las métricas CSS. Si dudas, trátalo como texto normal. Es la decisión más segura y evita que un tipo fino, muy decorativo o comprimido parezca legible solo en tu pantalla.

Los controles merecen otra pasada. El criterio de [contraste no textual](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) pide 3:1 para la información visual necesaria para identificar controles, estados y gráficos significativos. Un icono de carrito aislado, el borde que hace reconocible un campo o un check de selección pueden importar tanto como el texto del botón.

![Lupa revisando botones y señales visuales](/assets/img/posts/2026-12-06-como-comprobar-el-contraste-de-una-campana-antes-de-publicarla/image-02-b9e022a0d545.webp)

## Una revisión de cinco minutos con un comprobador local

Abre el [Color Contrast Checker de Tiny Online Tools](https://tiny-online.tools/design-tools/color-contrast-checker) y trabaja con las parejas de color reales de tu pieza. El sitio presenta sus utilidades como herramientas de navegador sin cuenta, sin seguimiento y sin subir archivos; para este caso, te interesa introducir los colores y revisar el resultado sin convertir la comprobación en otro proyecto.

1. **Anota las parejas, no solo tu paleta.** Copia el color de cada texto y el fondo que de verdad tiene detrás. Un texto blanco sobre una imagen con zonas claras no tiene una sola pareja de contraste: elige otro fondo, añade una capa sólida o saca el texto de la foto.
2. **Empieza por la acción principal.** Revisa el botón de comprar, reservar, ver colección o registrarse. Comprueba su etiqueta, su borde si el borde es lo que lo define y su estado de foco.
3. **Pasa por los textos pequeños.** Precio anterior, condiciones, texto de formulario, enlace secundario y pie de creatividad suelen ser los olvidados. Si cambiaste una plantilla, conviene revisar también el texto en la imagen; puedes seguir una edición contenida con esta guía sobre [cambiar texto en una plantilla PSD sin desordenar el diseño](https://herramientas-y-tutoriales.github.io/2026/12/01/como-cambiar-un-texto-en-una-plantilla-psd-sin-desordenar-el-diseno/).
4. **Mira los estados, no solo la captura estática.** Recorre el teclado con Tab y confirma que sabes dónde estás. El foco no tiene que ser estridente, pero sí reconocible contra el fondo.
5. **Prueba el tamaño más incómodo.** Abre la pieza en un móvil o estrecha la ventana. Una combinación que pasa en una tarjeta amplia puede perderse cuando el texto se superpone a otra imagen o se reduce.

## Dos fallos que el número no resuelve solo

Un contraste correcto no arregla un mensaje ambiguo ni un diseño que depende únicamente del color. Si “agotado” y “disponible” solo se diferencian por rojo y verde, añade una etiqueta, icono o texto. Y si hay una foto de producto retocada, no uses el contraste como excusa para tapar información útil: primero decide qué cambio visual es honesto con esta pauta para [evaluar si una distracción se puede borrar de una foto de producto](https://herramientas-y-tutoriales.github.io/2026/11/29/como-decidir-si-una-distraccion-se-puede-borrar-de-una-foto-de-producto/).

Tampoco sustituyas la jerarquía por color. Un botón puede cumplir 3:1 y seguir enterrado entre cinco llamadas iguales. Deja una acción principal, una secundaria y suficiente espacio alrededor. Si estás preparando una ficha de producto, la misma disciplina ayuda al [limpiar texto de proveedor antes de publicarlo](https://herramientas-y-tutoriales.github.io/2026/11/28/como-limpiar-texto-de-proveedor-antes-de-publicarlo-en-una-ficha-de-pr/): lo que no aporta decisión puede competir con lo que sí importa.

![Radio y tarjetas de revisión de accesibilidad](/assets/img/posts/2026-12-06-como-comprobar-el-contraste-de-una-campana-antes-de-publicarla/image-03-2bb87f138815.webp)

## Checklist antes de pulsar Publicar

- El texto normal más pequeño llega a 4,5:1 contra su fondo efectivo.
- Los títulos que usas como “grandes” tienen tamaño y peso suficientes; si no, pasan la prueba de 4,5:1.
- El botón principal conserva contraste en el estado normal y el foco es visible al navegar con teclado.
- Iconos, checks, bordes necesarios y gráficos que explican algo no desaparecen contra los colores vecinos.
- Ninguna diferencia importante depende solamente de rojo, verde, rosa o cualquier otro tono.
- La foto, el móvil y el modo oscuro —si existe— no cambian la pareja de colores sin volver a revisarla.

No necesitas convertir cada publicación en una auditoría larga. Empieza por la acción principal y los textos que condicionan una compra o un registro. La próxima vez que cierres una campaña, abre el [comprobador de contraste](https://tiny-online.tools/design-tools/color-contrast-checker), revisa esas parejas y corrige lo que falle antes de que el diseño llegue a la audiencia.
