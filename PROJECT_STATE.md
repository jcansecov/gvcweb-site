# PROJECT STATE — gvcweb-site
Line of work: Negocio propio · Last updated: 2026-12-02

## Where we are
Sitio nuevo construido en `site/` (HTML/CSS/JS estático, sin framework): 3 páginas (index, sobre-nosotros, contacto), con el logo real de la empresa, paleta de marca, y el contenido del sitio actual reescrito/mejorado. Probado en navegador (desktop + mobile) con un servidor local (`python3 -m http.server`) — sin errores de consola. El sitio es ahora puramente informativo: sin teléfono, sin WhatsApp, sin CTAs de "cotización" — el único canal de contacto es correo electrónico (ver Decisions log). Pendiente: que Javier revise el resultado antes de decidir hosting y reemplazar gvcweb.mx.

## Done
- 2026-12-02: project created.
- 2026-12-02: auditoría del sitio actual (home, /sobre-nuestra-empresa, /contact) — ver hallazgos abajo en "Decisions log" y en Open bugs del sitio viejo (no de este proyecto).
- 2026-12-02: logo real de la empresa localizado en `~/Documents/Appclaude/logo_gvcweb.png` y copiado a `site/assets/img/logo-gvcweb.png`.
- 2026-12-02: construidas las 3 páginas (`site/index.html`, `site/sobre-nosotros.html`, `site/contacto.html`), `site/css/styles.css` y `site/js/main.js`.
- 2026-12-02: probado en navegador (desktop + mobile emulado). Encontrados y corregidos tres bugs propios de esta primera versión:
  1. Header móvil se desbordaba (logo y botón de menú empujados fuera de pantalla por los botones de WhatsApp/Cotización) → esos botones ahora solo viven dentro del panel del menú móvil en pantallas chicas.
  2. El panel del menú móvil no cubría la pantalla completa: `backdrop-filter` en `.site-header` creaba un nuevo "containing block" para sus hijos `position: fixed`, comprimiendo el panel al alto del header → se movió el `<nav class="nav-mobile">` fuera del `<header>` en el HTML de las 3 páginas.
  3. El formulario de contacto tenía `novalidate`, así que los campos "required" no bloqueaban el envío → se quitó el atributo; confirmado que ahora sí bloquea el envío con campos vacíos.
- 2026-12-02: confirmado con Javier que el teléfono/WhatsApp correcto era +52 55 5572 7276 (se descartó el número +1 951-956-4011 del sitio viejo) — luego superado por la decisión de quitar todo teléfono/WhatsApp (ver Decisions log).
- 2026-12-02: sitio convertido a "solo informativo, contacto solo por correo": quitados teléfono, WhatsApp y los botones "Solicitar Cotización" de las 3 páginas, footer y menú (desktop + móvil); quitado el campo "Teléfono" del formulario de contacto; el formulario ahora envía con `<form action="mailto:info@gvcweb.com">` (abre el cliente de correo del visitante, sin backend); limpiada la clase CSS `.btn-whatsapp` que quedó sin uso; corregido un bug de layout propio (texto + link como hijos sueltos de un contenedor flex, se partían en dos columnas) en la nota del formulario.
- 2026-12-02: quitada, a pedido de Javier, la nota aclaratoria "Solo por correo electrónico / Por el momento solo atendemos..." de la página de Contacto — no la quería, bastan los bloques de Correo electrónico y Horario de respuesta.

## In progress
- Pendiente de revisión visual por Javier (aún no se le ha mostrado el resultado de este último cambio).

## Next steps
1. Mostrar el sitio a Javier (capturas o sirviendo `site/` localmente) y recoger su feedback de diseño/contenido.
2. Confirmar si el envío por `mailto:` (abre el cliente de correo del visitante) es aceptable como solución definitiva, o si más adelante se prefiere un formulario con backend real (Formspree, función serverless, etc.) — hoy no hay decisión tomada sobre esto, solo se implementó el mínimo viable sin backend.
3. Revisar/confirmar textos que quedaron marcados como no verificados en la auditoría (ver abajo).
4. Decidir hosting (pendiente — Javier prefirió decidirlo después) y plan de corte DNS para reemplazar gvcweb.mx sin downtime.
5. Primer commit de git: revisar lista de archivos en stage + barrido de secretos (ninguno esperado, es sitio estático sin backend) antes de confirmar con Javier.

## Open bugs
- Ninguno abierto en el sitio nuevo a la fecha (los bugs encontrados durante las pruebas de esta sesión ya se corrigieron — ver "Done").

## Security gates
- `.env*` ignored: ☑ (en `.gitignore`, aunque este proyecto no tiene secretos todavía) · private remote: ☑ (git@github.com:jcansecov/gvcweb-site.git, privado, push/pull por SSH sin tokens desde 2026-12-02) · first commit reviewed (staged list + secret sweep): ☑ (commit `58952b4`, 2026-12-02)

## Decisions log
- 2026-12-02: Elegido HTML/CSS/JS estático sobre mantener Next.js porque el sitio actual en Next.js presenta errores de hydration de React (#425/#423) en todas las páginas revisadas, y el sitio es esencialmente contenido fijo (no necesita SSR/CSR de React). No cambiar a un framework con build salvo que se agregue funcionalidad dinámica real (blog, panel de cliente, lógica de servidor).
- 2026-12-02: Hosting pendiente de decidir — Javier prefirió decidirlo cuando el sitio esté listo para publicar, no ahora.
- 2026-12-02: Quitados teléfono, WhatsApp y cualquier CTA de "solicitar cotización" del sitio completo; el único canal de contacto es correo electrónico (info@gvcweb.com), vía mailto o el formulario. Razón que dio Javier: está migrando los servicios y la operación de la compañía a Mexicali ("por todos los temas"), así que por ahora el sitio debe ser solo informativo y no comprometer un número de teléfono ni invitar a pedir cotizaciones. No reintroducir teléfono/WhatsApp/CTAs de cotización en el sitio público sin que Javier lo pida explícitamente — esta razón de fondo (migración a Mexicali) es contexto interno del proyecto, no debe aparecer como texto en el sitio público a menos que Javier lo pida.

## Auditoría del sitio actual (gvcweb.mx, Next.js) — referencia para no repetir errores
- Funciona bien: hero visual fuerte, copy de servicios específico y técnico (ITIL, ISO, PCI, Protected B), sección "Sobre Nosotros" con misión/valores diferenciados (incl. neurodiversidad), logos de clientes reales en escala de grises, menú hamburguesa móvil funcional.
- Bug: errores de consola `Minified React error #425` y `#423` (hydration mismatch) en las 3 páginas revisadas (home, /sobre-nuestra-empresa, /contact).
- Bug: el header fijo se monta encima del contenido al hacer scroll en varias secciones (service cards, "Nuestros Clientes", y tapa el campo "Nombre" del formulario de contacto) — probable problema de z-index/padding-top del header sticky.
- Por confirmar (no verificado): el link "SERVICIOS" del nav no mostró comportamiento de dropdown visible al inspeccionar, aunque tiene ícono de flecha.
