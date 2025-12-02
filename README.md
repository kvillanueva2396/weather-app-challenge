# Frontend Mentor - Aplicación del clima

![Vista previa del diseño para el desafío de codificación de la aplicación del clima](./preview.jpg)

## ¡Bienvenido! 👋

Gracias por revisar este desafío de codificación.

Los desafíos de [Frontend Mentor](https://www.frontendmentor.io) te ayudan a mejorar tus habilidades de codificación construyendo proyectos realistas.

**Para hacer este desafío, necesitas un buen entendimiento de HTML, CSS y JavaScript.**

## El desafío

Construye una aplicación del clima usando la [API de Open-Meteo](https://open-meteo.com/) y haz que se vea lo más parecida posible al diseño.

Puedes usar cualquier herramienta que te guste para ayudarte a completar el desafío. Así que si tienes algo que te gustaría practicar, siéntete libre de intentarlo.

Tus usuarios deberían poder:

- Buscar información del clima ingresando una ubicación en la barra de búsqueda
- Ver las condiciones climáticas actuales incluyendo temperatura, ícono del clima y detalles de la ubicación
- Ver métricas climáticas adicionales como temperatura de "sensación térmica", porcentaje de humedad, velocidad del viento y cantidades de precipitación
- Navegar un pronóstico del clima de 7 días con temperaturas máximas/mínimas diarias e íconos del clima
- Ver un pronóstico por hora que muestra los cambios de temperatura a lo largo del día
- Cambiar entre diferentes días de la semana usando el selector de días en la sección de pronóstico por hora
- Alternar entre unidades de medida Imperial y Métrica a través del menú desplegable de unidades
- Ver el diseño óptimo de la interfaz dependiendo del tamaño de pantalla de su dispositivo
- Ver estados hover y focus para todos los elementos interactivos en la página

## Comenzando

### Qué está incluido

Tu tarea es construir el proyecto siguiendo los diseños dentro de la carpeta `/design`. Encontrarás versiones móvil y de escritorio del diseño.

**En tu descarga:**

- Diseños móvil y de escritorio (formato JPG)
- Todos los recursos necesarios en la carpeta `/assets`
- Archivos de fuentes variables y estáticas (o enlace a Google Fonts)
- `style-guide.md` con colores, fuentes y otras especificaciones de diseño

**¿Quieres construcciones más precisas?** Los diseños están en formato JPG estático, lo que significa que necesitarás usar tu mejor criterio para estilos como `font-size`, `padding` y `margin`. Si deseas el archivo de diseño de Figma para ayudarte a construir una solución más precisa y rápida, puedes [suscribirte como miembro PRO](https://www.frontendmentor.io/pro).

### Configuración de la API

Este proyecto usa la [API de Open-Meteo](https://open-meteo.com/) para obtener datos del clima.

**Buenas noticias:** ¡Open-Meteo es completamente gratis y no requiere una clave API! Puedes comenzar a hacer solicitudes de inmediato.

- **Documentación de la API:** [https://open-meteo.com/en/docs](https://open-meteo.com/en/docs)
- **Sin límites de tasa** para uso personal razonable
- Endpoint de ejemplo: `https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&current_weather=true`

Consulta su documentación para todos los parámetros meteorológicos disponibles y capacidades de búsqueda de ubicación.

## Construyendo tu proyecto

Siéntete libre de usar cualquier flujo de trabajo con el que te sientas cómodo. A continuación se sugiere un proceso, pero no sientas que necesitas seguir estos pasos:

1. Inicializa tu proyecto como un repositorio público en [GitHub](https://github.com/). Crear un repositorio hará más fácil compartir tu código con la comunidad si necesitas ayuda. Si no estás seguro de cómo hacer esto, [lee este recurso de Try Git](https://try.github.io/).
2. Configura tu repositorio para publicar tu código en una dirección web. Esto también será útil si necesitas ayuda durante un desafío ya que puedes compartir la URL de tu proyecto con la URL de tu repositorio. Hay varias formas de hacer esto, y proporcionamos algunas recomendaciones a continuación.
3. Revisa los diseños para comenzar a planificar cómo abordarás el proyecto. Este paso es crucial para ayudarte a pensar con anticipación en las clases CSS para crear estilos reutilizables.
4. Antes de agregar cualquier estilo, estructura tu contenido con HTML. Escribir tu HTML primero puede ayudarte a enfocar tu atención en crear contenido bien estructurado.
5. Escribe los estilos base para tu proyecto, incluyendo estilos de contenido general, como `font-family` y `font-size`.
6. Comienza a agregar estilos desde la parte superior de la página y trabaja hacia abajo. Solo pasa a la siguiente sección una vez que estés satisfecho de haber completado el área en la que estás trabajando.

**¿Necesitas ayuda?** [Únete a nuestra comunidad](https://www.frontendmentor.io/community) y haz preguntas en el canal **#help**.

## Desplegando tu proyecto

Como se mencionó anteriormente, hay muchas formas de alojar tu proyecto de forma gratuita. Nuestros hosts recomendados son:

- [GitHub Pages](https://pages.github.com/)
- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)

Puedes alojar tu sitio usando una de estas soluciones o cualquiera de nuestros otros proveedores de confianza. [Lee más sobre nuestros hosts recomendados y de confianza](https://medium.com/frontend-mentor/frontend-mentor-trusted-hosting-providers-bf000dfebe).

## Enviando tu solución

Envía tu solución en la plataforma para que el resto de la comunidad la vea. Sigue nuestra ["Guía completa para enviar soluciones"](https://medium.com/frontend-mentor/a-complete-guide-to-submitting-solutions-on-frontend-mentor-ac6384162248) para obtener consejos sobre cómo hacer esto.

Recuerda, si estás buscando comentarios sobre tu solución, asegúrate de hacer preguntas al enviarla. Cuanto más específico y detallado seas con tus preguntas, mayor será la probabilidad de que obtengas comentarios valiosos de la comunidad.

**Recomendamos encarecidamente sobrescribir este `README.md` con uno personalizado.** Hemos proporcionado una plantilla dentro del archivo [`README-template.md`](./README-template.md) en este código inicial. La plantilla proporciona una guía sobre qué agregar. Un `README` personalizado te ayudará a explicar tu proyecto y reflexionar sobre tus aprendizajes.

## Compartiendo tu solución

Hay múltiples lugares donde puedes compartir tu solución:

1. Envíala en la plataforma y comparte tu página de solución en el canal **#finished-projects** de nuestra [comunidad](https://www.frontendmentor.io/community)
2. Tuitea a [@frontendmentor](https://twitter.com/frontendmentor) y menciona **@frontendmentor**, incluyendo las URLs del repositorio y en vivo en el tweet. Nos encantaría ver lo que has construido y ayudar a compartirlo.
3. Comparte tu solución en otros canales sociales como LinkedIn.
4. Escribe en un blog sobre tu experiencia construyendo tu proyecto. Escribir sobre tu flujo de trabajo, elecciones técnicas y hablar sobre tu código es una forma brillante de reforzar lo que has aprendido. Excelentes plataformas para escribir son [dev.to](https://dev.to/), [Hashnode](https://hashnode.com/) y [CodeNewbie](https://community.codenewbie.org/).

## ¿Tienes comentarios para nosotros?

¡Nos encanta recibir comentarios! Siempre estamos buscando mejorar nuestros desafíos y nuestra plataforma. Así que si tienes algo que te gustaría mencionar, por favor envía un correo a hi[at]frontendmentor[dot]io.

**Este desafío es completamente gratuito. Por favor compártelo con cualquiera que lo encuentre útil para practicar.**

**¡Diviértete construyendo!** 🚀
