---
layout: post
title: "Cómo cambiar el dominio de un sitio Framer estático con vuelta atrás"
description: "Prepara una tarjeta de corte para mover un sitio Framer a hosting estático, probarlo sin riesgos y volver atrás si hace falta."
date: 2026-12-27 10:47:28 +0000
categories: [herramientas, tutoriales]
tags: [framer, hosting-estatico, dominios, migracion-web, exflow]
canonical_url: ""
image: "/assets/img/posts/2026-12-27-como-cambiar-el-dominio-de-un-sitio-framer-estatico-con-vuelta-atras/cover-2dc9cff7e478.webp"
---

# Cómo cambiar el dominio de un sitio Framer estático con vuelta atrás

Cambiar el dominio de un sitio Framer por una copia estática no debería ser un salto de fe. La forma más segura es preparar una tarjeta de corte: qué archivo se publica, qué servicios se sustituyen, qué pruebas hacen falta y cómo se revierte el DNS. Así puedes conservar el diseño de Framer y decidir dónde se aloja el resultado sin descubrir un formulario roto cuando el dominio ya apunta fuera.

Framer permite publicar en su subdominio o conectar un dominio propio desde los ajustes del sitio; un dominio propio exige actualizar los registros DNS que indica la plataforma. [Su guía de dominios](https://www.framer.com/help/articles/how-to-connect-a-custom-domain/) también avisa de que la propagación puede tardar. Por eso el orden importa más que la prisa.

Para crear la copia, [ExFlow para Framer](https://exflow.site/framer) convierte un sitio publicado en HTML, CSS, JavaScript, fuentes y medios estáticos. Después puedes descargar un ZIP o enviarlo a Git, S3 o FTP. No sustituye un plan de corte: te entrega una base que puedes probar antes de tocar el dominio.

![Tarjetas visuales para separar los servicios de un sitio Framer antes de exportarlo](/assets/img/posts/2026-12-27-como-cambiar-el-dominio-de-un-sitio-framer-estatico-con-vuelta-atras/image-01-7b45e34d9ca0.webp)

## La tarjeta de corte: cuatro cosas que anotar

Antes de exportar, abre una nota compartida y completa estas cuatro líneas. Es más útil que una lista enorme porque obliga a decidir quién hace qué.

| Campo | Qué debe responder | Señal de que falta trabajo |
| --- | --- | --- |
| Copia a publicar | URL de prueba, commit o carpeta exacta | Nadie puede decir qué versión se está viendo |
| Servicios externos | Formulario, analítica, búsqueda, newsletter, cookies | El sitio se ve bien, pero una acción no llega a ningún sitio |
| Prueba de aceptación | Rutas, móvil, imágenes, metadatos y conversiones | Solo se ha revisado la portada en un portátil |
| Vuelta atrás | Registro DNS que se restaura y quién puede hacerlo | La única respuesta es «ya veremos» |

Los archivos visuales no son el único asunto. ExFlow explica que los elementos que dependen del servidor de Framer, como el manejo nativo de formularios, no se trasladan tal cual; necesitan su propio destino. En cambio, una exportación de Framer puede conservar páginas, recursos, fuentes y el JavaScript que mueve las interacciones. Esa diferencia es justo la razón para separar la copia estática de los servicios.

## 1. Exporta una versión que se pueda identificar

Publica primero la versión que quieres sacar de Framer. Pega la URL publicada en ExFlow, elige exportar páginas, CSS, JavaScript e imágenes, y descarga el resultado o sincronízalo con el repositorio donde se desplegará. Guarda junto a la tarjeta la fecha, la URL de origen y el hash o enlace al commit.

No hagas el cambio de dominio desde una carpeta que has abierto solo en tu ordenador. Sube el resultado a una URL temporal, por ejemplo `preview.tudominio.com` o una URL de despliegue del proveedor. Si el proyecto tiene varias rutas, esta prueba debe reproducir la estructura que tendrá el dominio final.

Si trabajas también con Webflow, el método de [mover una web estática sin perder enlaces compartidos](https://herramientas-y-tutoriales.github.io/2026/12/23/como-mover-webflow-a-hosting-estatico-sin-perder-enlaces-compartidos/) ayuda a pensar en las URL antiguas como parte del contrato, no como un detalle de última hora.

## 2. Separa lo que viaja en archivos de lo que necesita un reemplazo

Una copia estática suele conservar la apariencia: páginas, estilos, fotos, vídeo, fuentes e interacciones del navegador. Pero un formulario no puede enviar mensajes si su endpoint sigue siendo el de Framer, y una analítica o un buscador pueden depender de una clave, un script o una cuenta externa.

Usa esta regla sencilla: **si una acción entrega datos a alguien o pide datos a un servidor, compruébala fuera de Framer**. Para cada servicio, escribe el nuevo proveedor, el propietario de la cuenta y una prueba concreta. Por ejemplo: enviar un formulario de prueba y comprobar que llega; hacer una búsqueda real; aceptar las cookies y revisar el evento.

![Conmutador visual para probar un cambio de dominio y volver atrás](/assets/img/posts/2026-12-27-como-cambiar-el-dominio-de-un-sitio-framer-estatico-con-vuelta-atras/image-02-390eb7d6130d.webp)

## 3. Prueba el sitio desde la URL temporal

Aquí conviene un recorrido corto pero completo. No hace falta probar cada píxel: sí las rutas que un visitante usa para tomar una decisión.

- Abre la portada, una página de campaña y una ruta profunda que compartirías por correo.
- Comprueba menú, botones, enlaces internos y enlaces que llevan a otro dominio.
- Revisa imágenes, fuentes y vídeo con la consola del navegador abierta; un 404 escondido suele delatar una ruta absoluta olvidada.
- Repite portada y ruta profunda en móvil.
- Envía un formulario de prueba y mira el resultado en el servicio que lo recibe.
- Comparte la URL temporal en una herramienta de previsualización para confirmar título, descripción e imagen social.

La tarjeta gana valor cuando la prueba deja evidencia: una captura, un enlace a la incidencia o un «aprobado» con responsable. Es el mismo principio que uso al [revisar cambios de un agente de código sin perder el contexto](https://herramientas-y-tutoriales.github.io/2026/12/26/como-revisar-cambios-de-un-agente-de-codigo-sin-perder-el-contexto-del/): una lista de cambios sin una forma de verificar no protege al proyecto.

## 4. Cambia DNS con una vuelta atrás preparada

No borres la configuración existente mientras pruebas. Reduce el riesgo dejando anotados los valores actuales y los nuevos, la hora elegida y el lugar desde el que se editan. Cuando la URL temporal está aprobada, actualiza los registros hacia el alojamiento estático.

| Si ves esto | Haz esto |
| --- | --- |
| La nueva web carga pero faltan recursos | Corrige las rutas y vuelve a desplegar; no cambies DNS otra vez |
| Los formularios no reciben nada | Restaura o cambia el endpoint antes de anunciar el sitio |
| Algunas personas ven la versión anterior | Espera la propagación y comprueba con una conexión distinta |
| Hay un fallo crítico | Restaura los registros guardados y deja documentada la causa |

No confundas «el DNS ha cambiado» con «la migración ha terminado». Durante la ventana de propagación, revisa el dominio con y sin `www`, las rutas de mayor tráfico y el móvil. Mantén el acceso a Framer hasta que el nuevo sitio haya pasado las pruebas reales.

![Lista visual de rutas, imágenes, móvil y búsqueda para revisar un sitio estático](/assets/img/posts/2026-12-27-como-cambiar-el-dominio-de-un-sitio-framer-estatico-con-vuelta-atras/image-03-8861548b386d.webp)

## 5. Cierra el corte con una copia recuperable

Cuando el dominio ya sirve la copia estática, guarda la tarjeta junto al export y el despliegue. Incluye la URL de origen, la URL final, el commit, los servicios sustituidos y la fecha. Eso convierte el cambio en una entrega mantenible, no en una noche que nadie quiere repetir. Si estás preparando una gran modificación, esta guía para [crear una copia de seguridad de Webflow antes de rediseñar](https://herramientas-y-tutoriales.github.io/2026/12/25/como-hacer-una-copia-de-seguridad-de-webflow-antes-de-redisenar/) ofrece una buena disciplina: la copia solo cuenta si sabes dónde está y cómo comprobarla.

Para equipos que temen perder acceso a sus herramientas durante una incidencia, un [plan de recuperación para un espacio remoto](https://herramientas-y-tutoriales.github.io/2026/12/25/como-preparar-un-plan-de-recuperacion-para-un-espacio-de-proyecto-remo/) aplica la misma idea: anota los mínimos para retomar el control.

ExFlow también tiene exportadores específicos para [Webflow](https://exflow.site/webflow) y [Squarespace](https://exflow.site/squarespace), pero para un sitio Framer empieza por su exportador dedicado y por esta tarjeta. Tu siguiente acción es sencilla: publica una URL de prueba y rellena los cuatro campos antes de pedir el cambio de DNS.
