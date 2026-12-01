# 009 · Recorrido guiado e identidad nueva — brainstorm

Estado: borrador para revisión del equipo (sin aprobar)

Prototipo navegable: `web/public/recorrido.html` (en el preview de Vercel, `/recorrido.html`).
Es una maqueta para discutir la idea: no es la app y no reemplaza ninguna página.

## Problema

El inicio actual es una colección de tarjetas (gráfica, tres secciones, KPI, noticias).
No cuenta una historia: quien llega no sabe por dónde empezar ni qué es lo importante.
Además, la identidad TEJ (grises y naranja) no transmite el tema.

## Público

Personas del sector eléctrico y del gobierno (aclarado por Juanita Giraldo, 2026-12-01).
Información técnica pero no tan compleja; tema de nicho. No necesitan que se les explique
qué es una batería: necesitan saber **cómo avanzan los proyectos de almacenamiento en
Colombia** (capacidad instalada, ubicaciones, datos técnicos) y qué reglas los gobiernan.

## Propuesta

Convertir el inicio en un **recorrido por capítulos** que la plataforma guía con el
scroll (GSAP + ScrollTrigger, ya en el stack aprobado). Las páginas actuales (`/mapa`,
`/vehiculos`, `/normativa`, `/noticias`) se mantienen como consulta a fondo, y cada
capítulo termina con un botón «Explorar» hacia la suya.

| # | Capítulo | Qué cuenta | Datos |
|---|---|---|---|
| — | Portada | Cifras clave en operación y anunciadas, índice de capítulos | `proyectos` |
| 1 | Avance | Tablero por estado (anunciado → construcción → operación) y cuánto de lo anunciado ya opera | `proyectos` |
| 2 | Dónde | Mapa que se va llenando por año de FPO, con ficha técnica por proyecto | `proyectos` |
| 3 | Datos técnicos | Duración (MWh/MW) por año y usos por servicio | `proyectos` |
| 4 | Reglas | Cuatro hitos normativos, uno destacado, con resumen, «Entenderla mejor», a quién aplica y enlace al texto oficial | `normativa` |
| 5 | Movilidad | Baterías en vehículos eléctricos (unidades, MWh, química) | `vehiculos_*` |
| 6 | Hoy | Últimas noticias | `noticias` |
| — | Cierre | Cómo aportar datos y glosario | — |

Cada capítulo tiene un fondo distinto (oscuro, claro, papel, acento) para que las
secciones se diferencien a simple vista.

## Identidad visual

Paleta elegida por el usuario el 2026-12-01: **C «Del sol a la noche»**, ámbar `#ffb020`
(energía solar que se guarda), índigo `#1e1b4b` (la noche, cuando se descarga) y coral
`#ff6b4a` (acento), con la tipografía Manrope. Reemplaza los tokens TEJ, así que hay que
actualizar la regla visual de `CLAUDE.md` al aprobar.

## Reglas que se mantienen

- Ninguna cifra, norma o noticia inventada: todo sale de la base (los textos del
  capítulo de reglas son los aprobados por el editor en `/admin`).
- MW y MWh nunca se suman ni comparten eje.
- Español de Colombia con coma decimal.
- Respeta `prefers-reduced-motion`: sin animación, el contenido se lee completo.

## Riesgos y preguntas abiertas

- **Alto de pantalla:** en el prototipo el capítulo del mapa se fija al hacer scroll y
  no cabe en pantallas bajas. En la app, cada capítulo debe caber en una pantalla de
  portátil (≈ 700 px de alto) y probarse en varios altos con Playwright.
- **Rendimiento:** el LCP del inicio ya estaba en 2,5–3 s. GSAP debe cargarse sin
  bloquear la primera pintura.
- **Hitos normativos:** confirmar que los cuatro elegidos (Ley 1715 de 2014, CREG 098 de
  2019, Decreto MME 393 de 2026 y CREG 101 113 de 2026 como clave) son los correctos.
- ¿El recorrido reemplaza el inicio o vive en una ruta propia mientras se valida?
