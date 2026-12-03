# gvcweb-site

## What this project is
Sitio web corporativo de GVCWEB (gvcweb.mx) — empresa propia de Francisco Javier Canseco Velazco, fundada en 1992, integradora de TI, ciberseguridad, videovigilancia CCTV, cableado estructurado y SAP B1 Cloud. Este proyecto reemplaza el sitio actual (Next.js, en producción en gvcweb.mx) con una versión estática, sin los bugs de hydration (React error #425/#423) ni el header que tapa contenido al hacer scroll que tiene el sitio actual, y con diseño/contenido mejorado. Público objetivo: dueños y gerentes de TI de PyMEs y empresas medianas en México que buscan un integrador de confianza.

## Which line of work
**Negocio propio** (confirmado por mí el 2026-12-02). Nunca mezclar con otros clientes o proyectos personales.

## Stack & architecture
HTML/CSS/JS estático, sin framework ni build step. Elegido sobre Next.js porque el sitio actual tiene bugs de hydration achacables al framework para un sitio que es, en esencia, contenido fijo (home, sobre nosotros, contacto) — no justifica la complejidad de React/Next para este caso. No cambiar a un framework con build a menos que se agregue un blog, un panel de cliente, o lógica de servidor real.

## Conventions
- Global rules in `~/.claude/CLAUDE.md` always apply.
- Deliverable texts verbatim in `assets/`, dated; old versions in `assets/archive/`.
- Secrets only in `.env` (every `.env*` gitignored; `.env.template` holds placeholders only). Nota: un sitio estático sin backend probablemente no necesite secretos en absoluto (salvo, p.ej., una API key de un servicio de formulario de contacto).

## How to run
Nada que instalar. El sitio vive en `docs/` (así lo requiere GitHub Pages para servir desde una subcarpeta). Abrir `docs/index.html` directamente, o para desarrollo local: `cd docs && python3 -m http.server 8743` y abrir `http://localhost:8743`.

## Publicación
Publicado con GitHub Pages desde el repo `jcansecov/gvcweb-site` (repo público desde 2026-12-02 — ver Decisions log en PROJECT_STATE.md), rama `main`, carpeta `/docs`. Dominio personalizado vía `docs/CNAME` (`gvcweb.mx`) + registros DNS en GoDaddy apuntando a GitHub Pages.

## Do NOT
- No reintroducir un framework con build step sin que el alcance del sitio lo justifique.
- No publicar sustituyendo gvcweb.mx hasta que el usuario (Javier) dé el visto bueno explícito del contenido y diseño finales.
- No inventar datos de la empresa (teléfono, dirección, certificaciones) que no estén confirmados por Javier o tomados del sitio actual.

Project status lives in PROJECT_STATE.md — read it first, update it during work.

@PROJECT_STATE.md
