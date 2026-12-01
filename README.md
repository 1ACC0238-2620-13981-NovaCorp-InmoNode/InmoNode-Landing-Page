# inmoNode — Landing Page

Landing page informativa de **inmoNode** (US-P01), desarrollada por el equipo **NovaCorp** con HTML, CSS y JavaScript, sin frameworks ni dependencias.

inmoNode es una plataforma para la comercialización de lotes: app móvil con modo offline, lectura de vouchers con OCR, sincronización automática y portal web de autoservicio para compradores e inversionistas.

**Página publicada:** https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/

## Cómo verla en local

Algunas funciones necesitan servirla por HTTP en lugar de abrir `index.html` directamente:

- **WebStorm:** clic derecho en `index.html` → *Open in Browser* (usa su servidor integrado).
- **Terminal:** `npx serve .` y abrir la URL que muestra.

## Secciones

1. **Inicio:** propuesta de valor, plano de lotes animado y mockup de la app.
2. **Cifras:** lo que hace inmoNode y sus metas.
3. **El problema:** cómo se venden lotes hoy con papel y sin señal.
4. **La solución:** modo offline, OCR de vouchers, sincronización, repositorio digital y video About-the-Product.
5. **Cómo funciona:** los 3 pasos, del terreno a la oficina.
6. **Para quién:** agentes inmobiliarios y compradores.
7. **Por qué inmoNode:** comparativa con un CRM tradicional.
8. **Lo que escuchamos:** hallazgos de las entrevistas.
9. **Planes:** propuesta de suscripción y piloto académico.
10. **Equipo:** integrantes de NovaCorp y video About-the-Team.
11. **Preguntas frecuentes.**
12. **Demostración:** formulario para validar datos ficticios en el navegador, sin enviar ni guardar esos datos.

El sitio abre en inglés (`en-US`) y cada página enlaza a su versión en español latinoamericano (`es-419`). El pie incluye la política de privacidad y los términos de uso. Los videos se cargan al elegir reproducirlos y también tienen un enlace directo a YouTube.

## Estructura

```
index.html          Página principal en inglés
es.html             Página principal en español
privacy.html        Política de privacidad en inglés
privacidad.html     Política de privacidad en español
terms.html          Términos y condiciones en inglés
terminos.html       Términos y condiciones en español
css/styles.css      Estilos compartidos
js/main.js          Interacciones compartidas
assets/             Favicon e imagen para redes sociales (og-image.png)
assets/img/team/    Fotos del equipo
```

## Reporte del proyecto

https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Project-Report
