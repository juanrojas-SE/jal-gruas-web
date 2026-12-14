# JAL Grúas — Landing page

Sitio web de **JAL Grúas**, empresa colombiana de servicio de grúas.

🔗 **En producción:** https://jalgruaservice.com

## Sobre el proyecto

Proyecto real desarrollado para un cliente entre septiembre y octubre de 2026. Me encargué de todo el ciclo: levantamiento de requerimientos con el cliente, planificación y orden de desarrollo, iteraciones hasta la aprobación final y despliegue en producción.

## Funcionalidades

- Secciones de inicio, servicios, galería de trabajos y llamada a la acción.
- Formulario de solicitud de cotización.
- Contacto directo por WhatsApp.
- Diseño responsive con Tailwind CSS.
- Páginas legales según la normativa colombiana: política de privacidad, términos y condiciones y política de cookies.
- SEO básico: `sitemap.xml` e imágenes con carga diferida (lazy loading).

## Seguridad

- Content Security Policy (CSP) definida en el HTML.
- Tratamiento de las entradas del formulario antes de usarlas.
- Enlaces externos con `rel="noopener"` y política de referrer.

## Tecnologías

- HTML5
- Tailwind CSS
- JavaScript (vanilla)
- Git y GitHub
- Netlify (despliegue)

## Estructura

```
index.html        Página principal
privacidad.html   Política de privacidad
terminos.html     Términos y condiciones
cookies.html      Política de cookies
sitemap.xml       Mapa del sitio para buscadores
ads.txt           Verificación de Google AdSense
Servicio*.jpeg    Imágenes de la galería
Logo.webp         Logo de la empresa
```

## Ejecutar localmente

No requiere instalación ni build: clona el repositorio y abre `index.html` en el navegador.

```bash
git clone https://github.com/juanrojas-SE/jal-gruas-web.git
```

## Desarrollo asistido por IA

Usé Claude como asistente de programación para generar, mejorar y optimizar código. La planificación, las decisiones, la validación con el cliente y el despliegue fueron míos.

## Autor

**Juan Manuel Rojas Molina** — Estudiante de Ingeniería de Software, Tecnológico de Antioquia (TDEA)

[LinkedIn](https://www.linkedin.com/in/juanrojas-software)

## Derechos

El logo, las imágenes y los textos pertenecen a JAL Grúas. El código se publica con fines de portafolio.
