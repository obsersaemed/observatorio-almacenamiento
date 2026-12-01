# Bitácora — Observatorio de Almacenamiento (MVP)

Registro de decisiones, hallazgos y avances del sitio único. Las bitácoras de
`BESS/` y `Vehiculos/` quedan como historial de cada módulo.

---

## 2026-10-19 — Arnés del proyecto

### Decisiones
- Sitio único (`sitio/`), migrable después al sitio TEJ.
- Alcance: solo SAEB (baterías).
- Vehículos eléctricos entra en el MVP.
- Entrega del MVP: 2026-10-27 (ocho días).

### Hecho
- `CLAUDE.md` con alcance, fuentes, estructura y reglas.
- `datos/` como fuente única: `esquemas.json`, `proyectos.csv` (copia de `Mapa/`),
  `normativa.csv` y `noticias.csv` (solo encabezado).
- `scripts/validar_datos.py` + 7 pruebas en `pruebas/` (todas pasan).
- Hook que valida `datos/` cada vez que Claude edita un archivo allí.
- Skills: `validar`, `ficha-normativa`, `buscar-noticias`, `cierre-sesion`.
- `sitio/index.html` (esqueleto con las 4 secciones) y servidor `sitio` en `launch.json`.

### Hallazgos
- **Coordenadas de los 7 proyectos fuera de Colombia**: el CSV trae `49,653` / `-739,128`
  en vez de `4,9653` / `-73,9128`. Al exportar se perdió la posición del separador decimal.
  El mapa actual (`Mapa/`) ubica mal los puntos. Corregir en la `Base de datos SAEB`
  (formato de celda) y volver a exportar.

### Entorno local
- Se instalaron con winget **Node.js 24.20.0 LTS** (npm 11.19.0) y **GitHub CLI 2.102.0**.
- Ya estaban instaladas las dependencias de Python de `Vehiculos/` y Chromium de Playwright.
- Sin Docker y con 3,4 GB de RAM: Supabase local descartado; se usará un proyecto
  "pruebas" en el plan gratuito.

### Supabase (T05)
- Proyecto `observatorio-pruebas` en la organización "Observatorio TEJ" (plan Free).
  Llaves nuevas (`sb_publishable_`/`sb_secret_`) en `web/.env.local`, que no se sube.
- La secret key se rotó el mismo día porque quedó expuesta en una salida de comandos.
- `supabase db push` falló al conectar por el pooler (usuario temporal `cli_login_postgres`)
  aunque los puertos 5432 y 6543 están abiertos. La migración `0001_base.sql` se aplicó en el
  SQL Editor. **Pendiente:** `npx supabase migration repair --status applied 0001` cuando la
  CLI conecte, para que Supabase registre la migración.
- La rama por defecto de Supabase se llama "main · PRODUCTION" aunque el proyecto sea de pruebas.

### Pendiente
- Respuestas a las preguntas 5–20 de la sesión anterior.
- Foto de la pizarra 3.

## 2026-10-20 — Coordenadas corregidas

- El usuario corrigió las coordenadas de los 7 proyectos en `datos/proyectos.csv` (por ejemplo
  `49,653` → `4.9653`). Validador: 0 errores. El archivo venía de Excel en cp1252 y entró sin
  revisión en los commits 4b851aa y 2eeb7ee (con `git add -A`); se pasó a UTF-8 sin cambiar datos.
- `validar_datos.leer_csv` ahora acepta UTF-8 y cp1252 (exportaciones de Excel).
- Lección: revisar `git status` antes de cada commit en lugar de `git add -A` a ciegas.
- Importación a Supabase **pruebas** (`scripts/importar.py --entorno pruebas`): 7 proyectos como
  Aprobado. El inicio muestra 17,0 MW y 12,8 MWh en operación (Termozipa, La Martina, Celsia
  Palmira 2) y 3/1/2/1 por estado; `/datos/proyectos.csv` trae los 7.

## 2026-10-20 — Publicación de prueba (T17)

- Repositorio privado https://github.com/obsersaemed/observatorio-almacenamiento (cuenta personal
  obsersaemed). Secretos del respaldo: SUPABASE_URL y SUPABASE_ANON_KEY; primera corrida del respaldo
  correcta (7 proyectos, commit del bot b0904f5).
- Vercel Hobby: proyecto observatorio-almacenamiento (equipo "Observatorio SAEB col"), Root
  Directory `web`, 6 variables (4 públicas marcadas como seguras, 2 privadas). Dominio
  https://observatorio-almacenamiento.vercel.app con datos de Supabase **pruebas** y llaves de
  prueba de Turnstile. No se usa la integración de Supabase de Vercel.

## 2026-10-20 — Cierre de sesión

### Hecho hoy
- Plataforma base 001 completa: T01–T17 y las correcciones del E2E T18–T21 (21/21 tareas).
- E2E limpio (agente independiente): 17/19 escenarios en verde en la primera corrida; las 3
  fallas (fuente e historial, mensaje de la base, formato es-CO en /admin) se corrigieron con
  TDD. Spec ajustada con aprobación: el formulario público no captura Estado (CA-16.1) y el
  historial se consulta en /admin con la fuente del aporte (CA-11.1).
- Migraciones aplicadas en Supabase pruebas (SQL Editor): 0001, 0002 y 0003.
- Sitio de prueba publicado: https://observatorio-almacenamiento.vercel.app (despliegue
  automático desde main). Respaldo diario activo en GitHub Actions.
- Pruebas: 123 web, 24 de integración, Python en verde; validador: 0 errores.

### Pendiente para la próxima sesión
1. **Volver a correr el E2E limpio** sobre la spec 001 para confirmar F1–F3 corregidas y cerrar
   la spec (puerta: E2E en verde + aprobación del usuario).
2. Vercel: confirmar que `SUPABASE_SERVICE_ROLE_KEY` y `TURNSTILE_SECRET_KEY` quedaron como Secret.
3. Supabase CLI: `npx supabase migration repair --status applied 0001 0002 0003` cuando el
   pooler conecte (hoy falla "failed to connect as temp role").
4. Antes del 27: llaves reales de Turnstile (P5) y decidir si producción usa el proyecto
   `observatorio` o se mantiene `observatorio-pruebas`.
5. Spec 002 · Implementación en el país (mapa, filtros, KPI): empezar con `brainstorm`.
6. Decisiones abiertas: preguntas 5–20 (clasificación por resolución, servicios, fuentes de
   noticias, bilingüe, mantenimiento).

## 2026-10-21 — 001 cerrada y 002 · Implementación en el país terminada

### Hecho
- **001:** el segundo E2E limpio dio 19/19 y la spec se cerró como Terminada (commit 5925db0).
- **002:**
  - Brainstorm y spec aprobados. Decisiones:
    - Servicios = `Tipo uso/conexión` como lista cerrada, separada por coma.
    - Sin resolución habilitante ni filtros por dimensiones en el MVP.
    - La tarjeta no muestra enlaces de fuente.
  - Plan de 22 tareas implementado con TDD.
  - `/mapa` muestra el mapa (MapLibre + OpenFreeMap/OSM), la tabla, los filtros en la URL, los KPI «Instalado» y «según filtros», la tarjeta accesible (mouse, toque y teclado) y la descarga CSV filtrada.
  - E2E limpio en 3 corridas: 22/26, 21/23 y 23/23. Las fallas se convirtieron en las tareas T15–T21; la observación O-8, en T22.
- **Migración 0004** (servicios como lista y conversión de 2 textos), aplicada por el usuario en **pruebas**. `datos/proyectos.csv` quedó con los mismos 2 textos convertidos; ninguna cifra cambió.
- **Pruebas:** 198 web, 28 de integración y Python en verde; validador sin errores; `npm run build` correcto. El LCP de `/mapa` en local con 4G lenta tuvo una mediana de 1,16 s.

### Hallazgos
- `npm run build` encontró un error que las pruebas unitarias no detectaban: `searchParams` fuera de `<Suspense>` en `/aportar`, que rompe el prerender con `cacheComponents`. Conviene compilar antes de cada E2E.
- El CSS de MapLibre pone `position: relative` al contenedor del mapa.
- En desarrollo, el indicador de Next.js tapa la esquina inferior izquierda y tiene su propio `aria-expanded`.
- Con el panel del navegador oculto, `requestAnimationFrame` no corre y el mapa no carga. Para revisar se usa Playwright sin interfaz.

### Pendiente
1. Corregir en la `Base de datos SAEB` los 2 textos de servicios (ya corregidos en `datos/` y en **pruebas**).
2. Observaciones menores de la 002:
   - «Data from OpenStreetMap» aparece en inglés (viene del estilo de OpenFreeMap).
   - La tarjeta se monta sobre el punto (O-9).
3. Los pendientes 2–4 y 6 de la sesión del 10-20 (secretos de Vercel, `migration repair`, Turnstile real, decisiones abiertas).
4. Publicar en Vercel (push a `main`) solo con la confirmación del usuario.
5. Siguiente: 003 · Vehículos eléctricos.

## 2026-10-21 — Filtros de /mapa como desplegables (T23)
- A pedido del usuario, cada filtro pasó a ser un desplegable de selección múltiple: muestra «Todas», el valor elegido o «N seleccionados», y al abrirlo trae la casilla «Todas», un buscador y el conteo por opción. Sin cambio de spec (RF-08 no fija la forma del control).
- TDD: 203 pruebas web en verde y build correcto. El E2E limpio adaptó sus pruebas y la cuarta corrida dio 23/23.

## 2026-10-22 — 006 · Gráficas de implementación terminada

### Hecho
- Se pidió agregar a `/mapa` gráficas como las del «Real-time Energy Storage Dashboard» del JRC.
  Brainstorm, spec y plan aprobados.
- `/mapa` muestra tres gráficas (Recharts) entre los filtros y el mapa, todas con «Ver como
  tabla» y con el mismo resultado filtrado:
  - barras por estado con pestañas Potencia [MW] | Energía [MWh] | Duración [h];
  - evolución acumulada por año de FPO, en orden, con las series «En operación y en
    construcción» y «Anunciado (proyectado)»; los proyectos inactivos no suman;
  - dona de tecnología.
- 8 tareas con TDD. E2E limpio: 11/12 en la primera corrida (la falla se corrigió en T08) y
  12/12 en la segunda.
- Pruebas: 235 en la web; build correcto; LCP de `/mapa` con una mediana de 1,41 s.

### Hallazgos
- En jsdom la animación de Recharts no avanza: el dibujo final se prueba con movimiento reducido.
- Recharts no dibuja la etiqueta de un valor nulo: la barra se dibuja en 0 y la etiqueta va aparte («—»).
- Una curva `monotone` en un acumulado inventa bajadas: se usa `linear`.
- Con 3,4 GB de RAM, Vitest necesita `testTimeout` de 20 s. Una corrida reportó 35 de 36 archivos sin ninguna falla.

### Decisiones
- RNF-04 de la 006: el decimal aplica a los valores; las marcas de los ejes de MW y MWh pueden ser enteras.
- Barras por departamento y por servicio quedan para después del MVP.


## 2026-10-22 — Publicación de la 002 y la 006 en el sitio de prueba
- Antes del push: validador sin errores, Python OK y 235 pruebas web en verde. Se hizo rebase sobre el respaldo diario del bot (`5d34798`, que solo cambió `respaldo/proyectos.csv` con los textos de servicios de la 0004) y push de `ad74205` a `main`. Vercel desplegó correctamente.
- Verificado en https://observatorio-almacenamiento.vercel.app/mapa, en escritorio y a 375 px:
  - KPI de 17,0 MW instalados, 7 puntos, 7 filas y las 3 gráficas.
  - El filtro «Anunciado» (desplegable) deja 2 filas y 2 puntos y pone `?estado=Anunciado` en la URL.
  - La tarjeta se abre con clic o toque y sigue abierta al desplazar la página.
  - «Proponer corrección» lleva a `/aportar` prellenado.
  - Sin errores de consola y sin desplazamiento horizontal.
- LCP del sitio publicado (4G lenta): `/mapa` 1,53 s y `/aportar` 1,75 s (medianas).
- Observación: `/aportar` muestra un instante el formulario sin prellenar (el de espera del `Suspense`) antes del prellenado.

## 2026-10-22 — 003 · Vehículos eléctricos terminada

### Hecho
- Brainstorm, spec y plan aprobados. Decisiones:
  - publicar por línea;
  - híbridos enchufables sin distinguir;
  - datos en Supabase;
  - contenido del tablero de Looker;
  - fuentes: ANDEMOS, RUNT y cálculos propios del Observatorio, con «Última actualización» y «Ventas hasta»;
  - solo dos KPI;
  - sin aportes.
- Datos (modelo B):
  - `scripts/convertir_vehiculos.py` convierte la hoja con control de cuadre en `datos/vehiculos_lineas.csv` (49) y `datos/vehiculos_ventas.csv` (147);
  - reglas `entero` y `min_de` y referencia venta → línea, iguales en Python, zod y SQL;
  - migración 0005 (tablas, RLS e importación atómica `reemplazar_vehiculos`), aplicada por el usuario en **pruebas**;
  - `scripts/importar_vehiculos.py` importó 49 líneas y 45.346 unidades (corte 2026-09-17);
  - los vehículos entran al respaldo diario.
- `/vehiculos`:
  - filtros desplegables (Marca, Tipo de batería, Línea) en la URL;
  - KPI: 45.346 vehículos y 2.426,5 MWh;
  - tabla de tecnología (LFP 67,5 %);
  - barras por marca y año (2026 parcial);
  - donas de marcas y de tecnología;
  - energía por tipo;
  - créditos con las dos fechas;
  - descarga CSV filtrada.
- 17 tareas con TDD. E2E limpio en 3 corridas: 13/18, 17/18 y 18/18.
- Pruebas: 274 web, 34 de integración y Python en verde; build correcto; LCP de `/vehiculos` con una mediana de 1,60 s.

### Hallazgos
- La paleta TEJ es casi toda gris. Las categorías necesitan una paleta probada con los valores reales de `colors.css`: 10 colores distintos, y los años como en Looker.
- Los porcentajes redondeados a un decimal pueden sumar 99,9 %: la spec acepta ±0,1.
- Con 3,4 GB y unos 300 MB libres, Vitest en paralelo completo fallaba al leer `node_modules` (errno -4094): `maxWorkers: 2`.
- `/vehiculos` se prerenderiza leyendo la base: **la migración y la importación van antes del push**.

### Pendiente
- Publicar la 003 (push a `main`) cuando el usuario lo pida; la 0005 y los datos ya están en **pruebas**.
- Licencia de ANDEMOS para el detalle por línea (el usuario decidió publicar con créditos).
- Observaciones menores del E2E: un elemento `g` sin nombre en el recorrido con Tab dentro de las gráficas, y el orden de foco de la región de la tabla frente al botón «Ver como gráfica».
- Siguiente según el cronograma: 004 · Evolución normativa.


## 2026-10-22 — Publicación de la 003 en el sitio de prueba
- Antes del push: validador y Python en verde, y `origin` sin commits nuevos. Push de `1d2ad74` a `main`; Vercel desplegó correctamente.
- Verificado en https://observatorio-almacenamiento.vercel.app/vehiculos (escritorio y 375 px):
  - KPI: 45.346 vehículos y 2.426,5 MWh;
  - tecnología: LFP 67,5 %;
  - créditos con «Última actualización: 22/10/2026 · Ventas hasta el 17/09/2026»;
  - el filtro Tesla da 7.760 y pone `?marca=Tesla` en la URL;
  - sin errores de consola ni desplazamiento horizontal.
  `/mapa` sigue igual después del cambio de componentes compartidos.
- **LCP de `/vehiculos` publicado (4G lenta), cuatro medianas:** 2.048, 2.520, 1.700 y 2.100 ms. Una de las cuatro supera por 20 ms el umbral de 2.500 ms; la primera carga de cada corrida (caché en frío) llega a 2,5–3,7 s. En el build local fue 1,60 s. Pendiente: averiguar qué elemento es el LCP y aligerar la página, o confirmar que es variación de la red.
- **Decisión del usuario (2026-10-22):** revisó el LCP de `/vehiculos` y lo da por bueno; no se optimiza por ahora.

## 2026-10-23 — Títulos y textos de las páginas (ajuste de diseño)
- A pedido del usuario cambiaron los títulos y las introducciones de inicio, `/mapa`, `/vehiculos`, `/normativa`, `/noticias` y `/aportar`. Están en una sola fuente, `web/src/lib/textos.ts`, que usan la página, sus metadatos y las tarjetas del inicio. Es un arreglo pequeño, sin el flujo SDD completo (CLAUDE.md).
- TDD: `textos.test.ts`, más `inicio.test.tsx` y `secciones.test.tsx` actualizados primero. Suite: 280 pruebas. También se actualizó un selector de `e2e/002-implementacion.spec.ts` que usaba el título anterior.
- En `/mapa` el texto nuevo reemplaza las instrucciones de uso del mapa («pasa el mouse, toca o enfoca un punto…»).
- Mapa de Colombia como fondo tenue en todas las páginas (`web/src/components/fondo-mapa.tsx`, en `layout.tsx`). La imagen la envió el usuario: es de uso libre y no exige créditos. Se recortó y se redujo a 800 px en PNG de 8 colores (`web/public/fondo-colombia.png`, 47 KB). Queda fijo, detrás del contenido (z -10), con opacidad 0,12, sin clics, oculto para lectores de pantalla y al imprimir. Revisado en las seis páginas en escritorio y a 375 px: sin desborde horizontal ni errores de consola.
- El nombre del sitio en el encabezado y en la pestaña sigue siendo «Observatorio de Almacenamiento de Energía», por decisión del usuario.
- Verificación: 283 pruebas de Vitest en verde, tsc sin errores, eslint sin errores (4 avisos previos). LCP local (mediana de 3): inicio 2,0 s, `/mapa` 2,4 s, `/vehiculos` 2,4 s, `/aportar` 1,8 s, `/normativa` 1,6 s, `/noticias` 1,6 s.

## 2026-10-24 · Segundo ajuste de diseño (arreglos pequeños)

- Fondo: el mapa de Colombia es un 30 % más pequeño (`min(49vw, 434px)`, antes `min(70vw, 620px)`) y de mejor calidad: tamaño nativo del recorte (781 × 1040 px) en PNG de 64 colores (100 KB; antes 8 colores y 47 KB).
- Tarjetas del inicio: vehículos dice «Tecnologías y oportunidades de almacenamiento energético en la movilidad eléctrica» y normativa «Consulta el marco regulatorio de los SAEB en Colombia».
- Los botones «Descargar CSV» de `/mapa` y `/vehiculos` ya no muestran el número de proyectos o líneas.
- La dona de tecnología de `/mapa` no tiene pestañas: muestra la potencia [MW]. Se actualizaron RF-07 y CA-07.1 de la spec 006.
- KPI de `/mapa`: «Proyectos identificados», «Potencia total proyectada» y «Capacidad energética total proyectada». El grupo sigue titulado «Según filtros (todos los estados)». Se anotó en la aclaración 5 de la spec 002. Las dos tarjetas de «Instalado» van en dos columnas para que quepa el título.
- TDD: pruebas de inicio, KPI, vistas de mapa y vehículos, dona y fondo actualizadas primero (9 en rojo). Suite: 285 pruebas en verde. E2E de 002, 003 y 006 ajustados a los rótulos nuevos y a la dona sin pestañas.
- E2E en serie (uno por uno; en paralelo chocan en la base de pruebas): 002 24 pasan (1 inestable que pasa al reintentar), 003 18 pasan, 006 16 pasan. En E2E-09 de la 006 se ajustó la lectura del centro de la dona (número y unidad en líneas distintas) y el porcentaje «100,0 - E2E en serie (uno por uno; en paralelo chocan en la base de pruebas): 002 24 pasan (1 inestable que pasa al reintentar), 003 18 pasan, 006 16 pasan. En E2E-09 de la 006 se ajustó la lectura del centro de la dona (número y unidad en líneas distintas) y el porcentaje «100,0 %».

## 2026-10-24 · 004 · Evolución normativa (implementación)

- Brainstorm, spec y plan aprobados. Interfaz hecha con TDD (T01–T10, T19): línea de tiempo, tarjeta desplegable, barra de años, filtros en la URL, conteo, CSV, documentos de referencia y página `/normativa`. Suite web 337/337, Python 77/77, tsc y lint sin errores.
- Decisiones del usuario durante la carga: fechas sin día se muestran con mes y año o solo año (columna `precision_fecha`); proyectos de resolución con consulta cerrada = «Derogada»; del CNO solo se cargan los acuerdos vigentes.
- Hallazgos: los 5 acuerdos CNO del usuario ya no rigen (1354 derogado por la CREG 101 113; 1585→1898, 1816→2231, 1849→2028, 1937→2186→2234). La CREG 101 113 de 2026 deroga la 098 de 2019. La CREG 074 de 2021 es el proyecto de la 101 023 de 2022.
- 22 propuestas en `specs/004-normativa/propuestas/`, sin enviar todavía.
- Pendientes de verificar: el enlace propio del Acuerdo CNO 2028 (se usa el índice SAEB del CNO); la fecha del Modelo de optimización de XM (portada «septiembre de 2026», control de cambios «22 noviembre de 2026»); si el procedimiento CND 020 sigue vigente con la CREG 101 113.
- Faltantes para después del MVP: UPME STR 01-2020 y 01-2021, MME 40178 de 2026, MME 40042 de 2024, CREG 070 de 2021 y 101 097 de 2026 (modifican la 098).
- **Antes de publicar:** aplicar `supabase/migrations/0006_normativa.sql` en pruebas (y en el proyecto principal); sin la columna `precision_fecha` el build de `/normativa` falla.
- 2026-10-25: el usuario aplicó la 0006 en pruebas. T02 en verde (integración 36/36). Se enviaron las 22 propuestas a `/admin` (aportes 273 a 294, pendientes). E2E limpio 24/26: F-1 (el CSV mostraba el día 1 en fechas sin día) se corrigió como T20 y la etiqueta «Proyectos» del desplegable como T21. Repetición: 27/27. Pendiente: que el usuario revise y apruebe las 22 normas en `/admin`, aplicar la 0006 en el proyecto principal antes de publicar y medir el LCP de `/normativa` publicado.
- 2026-10-25: el usuario corrigió `fuentes/normativa/` (acuerdos CNO actuales, CREG 074 y 110 de 2021, MME 40178 de 2026) y el «Gestor enlaces». Decisiones: el 2234 queda como acuerdo vigente (el PDF del 2186 dice «Sustituido por 2234»); el 1354 se carga como «Derogada». La cola de `/admin` tiene 25 aportes *Norma* pendientes: se corrigieron 6 (275, 276, 277, 286, 287, 288) y se agregaron 3 (299, 300, 301). Resuelto: enlace propio del CNO 2028 (node/290031).
- 2026-10-25: a pedido del usuario, `/normativa` ya no ofrece descargas CSV (T22, RF-11 actualizado). E2E 004: 27/27.
- 2026-10-25: el editor aprobó las 25 normas en `/admin` del sitio publicado (base pruebas), con correcciones de texto (explicaciones de Ley 2099, D-064-19, MME 40178, CND 020, grid-forming y estudios; «Aplica a» más corto). La base es ahora la fuente de verdad: las propuestas de `specs/004-normativa/propuestas/` quedan como registro de la carga inicial. `/normativa` publicado: 23 normas + 2 estudios, LCP 1,54 y 1,70 s. Para entrar a `/admin` hubo que esperar el límite de correos de Supabase (servicio incluido).
- Observación: en la explicación aprobada de la CREG 098 se perdió el salto de párrafo («…eficiencia mínima.El mecanismo…»). Se corrige desde `/admin` o con una corrección.
- LCP publicado de las demás páginas (dos corridas, mediana): inicio 3,04/2,53 s; `/aportar` 2,94/2,68 s; `/mapa` 3,02/2,55 s; `/vehiculos` 2,49/2,52 s; `/noticias` 2,21/2,25 s. Están en el límite de 2,5 s o por encima: pendiente revisar el rendimiento general del sitio.

## 2026-10-26 · 005 · Noticias

- Brainstorm, spec y plan aprobados. `/noticias`: lista sin filtros, de la más reciente a la más antigua, con fecha, medio, título, resumen propio y el texto «Si quieres saber más sobre esta noticia, haz clic en el enlace» con el enlace a la nota. Sin descargas. Suite 356/356.
- Skill `buscar-noticias`: ya proponía por la cola; se agregó el envío por carpeta, el alcance (aclaración 2) y la verificación de cada nota.
- Carga inicial: 9 noticias verificadas (sep. 2025 a oct. 2026), enviadas como aportes pendientes 303 a 311. No se hallaron más noticias de 2025 verificables.
- E2E limpio 11/13: F-1, aprobar una noticia en `/admin` exigía `publicacion` (error de la 001 que solo afectaba a noticias); corregido como T11. Repetición 14/14.
- Pendiente: que el editor apruebe las 9 noticias en `/admin` del sitio publicado y medir el LCP de `/noticias` publicado (requiere push).

## 2026-10-27 · 007 · Rediseño de la interfaz

- Maqueta aprobada (artefacto «Rediseño Observatorio SAEB», versión 21); brainstorm, spec y plan aprobados el 2026-10-26. Implementado con TDD en el worktree `rediseno-ui`: 25 tareas (T22–T25 salieron de los E2E). Suite 432/432; E2E limpio 42/42.
- Cambios: encabezado gris oscuro con acento naranja y página actual marcada; botones formales; intro al final de cada sección; una sola animación (crecimiento en el inicio); inicio con gráfica de crecimiento, tres secciones principales y últimas noticias; filtros recogidos con chips en `/mapa`, `/vehiculos` y `/normativa`; mapa con botones de zoom y pestañas «Gran escala» / «Detrás del medidor» (en construcción); línea de puntos en `/normativa` que salta a la ficha; ilustración por tema en `/noticias` (primera etiqueta).
- Decisiones del usuario (2026-10-27): pestaña activa y cabecera de la tabla en gris oscuro con texto blanco (antes 2,76:1); CA-08.1 sin búsqueda en `/mapa`.
- Entorno: el `node_modules` del worktree es una copia (Turbopack no acepta el enlace fuera de la raíz); `.env.local` copiado del checkout principal (no se versiona).
- Pendientes ajenos al rediseño: historial de aportes con fecha en UTC (001 E2E-11); el respaldo de normativa de la base de pruebas trae un texto con forma de correo (001 E2E-13, por revisar); E2E viejos que suponen datos ya cambiados (003 E2E-13, 004 escenarios de datos, 005 E2E-07). LCP publicado de `/mapa` y `/vehiculos` en el límite (2,50–2,58 s) antes del rediseño.
- Pendiente: publicar (merge a `main` y push, con confirmación del usuario), medir el LCP publicado (RNF-05) y cargar los datos de proyectos detrás del medidor (spec aparte).
- 2026-10-27: el primer despliegue del rediseño en Vercel falló en `next build` (los E2E corren con `next dev` y no lo detectan). Arreglos pequeños: `useReactTable<ProyectoMapa>` con tipo explícito (el chequeo del build daba `TableOptions<unknown>`) y el menú principal dentro de `<Suspense>` con respaldo sin página marcada (`usePathname()` no se prerenderiza fuera de `<Suspense>` con Cache Components). Build local en verde, suite 432/432. Lección: correr `npm run build` (sin `npm run dev` encendido) antes de publicar.
- 2026-10-27 (arreglo pequeño, pedido del usuario): la gráfica de crecimiento del inicio va en una tarjeta de ancho acotado (`max-w-3xl`) y centrada; a todo el ancho las barras quedaban muy separadas. Revisado en local a 1280 y 375 px; pruebas de la gráfica y del inicio en verde.
- 2026-10-27 (datos, pedido del usuario): inventario de gran escala actualizado desde la Hoja 1 de la `Base de datos SAEB`. «Canadian solar» → «UPME STR 01-2021» (promotor Canadian Solar, FPO 2023, servicio «Alivio de retrasos en proyectos de transmisión»); Bosques Solares de los Llanos 8 (Isagen, 115 kV, 81 MW / 315 MWh); Parque solar andromeda (19 MW / 75 MWh); Pradera solar (Andina Solar, Anunciado, 7 MW, servicio «Suavizar fluctuaciones…»); nuevo «Parque Solar Chenche» (Erco, En operación, 2026, Purificación, Tolima, 1 MW / 4,5 MWh; coordenadas de la Sheet). Decisiones del usuario: las fuentes de Bosques y Andromeda estaban intercambiadas en la Sheet y se corrigieron también allá; el punto de conexión de Chenche («34,5/13,2 Subestación Hilarco») se guarda como 13,2 kV (el nombre de la subestación no tiene columna); la lista cerrada de servicios queda la de la Sheet («Mercado regulado a través de los contratos de largo plazo»). Migración 0008 (lista de servicios + renombre sin duplicar); la aplica el usuario antes de `importar.py`. Pendiente: aplicar 0008 e importar también en el proyecto principal al publicar.
- 2026-10-27 (pedido del usuario): `/aportar` muestra a primera vista el correo del observatorio (obsersae_med@unal.edu.co) para cualquier comunicación o contacto, y el enlace «Descargar formulario de registro de proyectos» (`web/public/formularios/Formulario_Recoleccion_SAEB_Colombia.xlsx`, plantilla en blanco de 4 hojas, sin macros ni datos personales) con un mailto al mismo correo para enviarlo diligenciado. Componente `contacto-aportar.tsx` con su prueba (RED: no existía; GREEN 2/2). Revisado en el navegador a escritorio y 375 px (sin desplazamiento horizontal).
- 2026-10-27 (pedido del usuario): el widget de Turnstile de `/aportar` usa `data-appearance="interaction-only"`: solo se ve si Cloudflare pide una interacción, y así no aparece el aviso rojo «Solo para pruebas» de la llave de prueba (confirmado por el usuario en su navegador). Pendiente: el sitio sigue con las llaves de prueba de Turnstile (siempre pasan, sin protección real contra robots); el usuario decidirá después si crea llaves oficiales.

## 2026-12-01 · 009 · Recorrido guiado (propuesta)

- Público aclarado por Juanita Giraldo: sector eléctrico y gobierno; información técnica sin ser compleja.
- Propuesta: inicio como recorrido guiado por capítulos con GSAP (avance, dónde, datos técnicos, reglas, movilidad, hoy) y paleta C «Del sol a la noche» (ámbar, índigo, coral; Manrope), elegida por el usuario. Prototipo en `web/public/recorrido.html` para que el equipo lo vea en el preview de Vercel; brainstorm en borrador en `specs/009-recorrido-guiado/`.
- Orden de la raíz (pedido del usuario): `sitio/`, `Mapa/`, `BESS/`, `Vehiculos/`, `Obs vehiculos/`, `Propuesta.pdf` y `MAQUETACONTENIDOSv1.pdf` pasan a `archivo/` (nada del sitio dependía de ellos). Se actualizaron rutas en `CLAUDE.md`, `.gitignore` y `.claude/settings.json`.
- Trabajo en la rama `009-recorrido-guiado`; `main` no cambia.
- Pendiente: el prototipo no se adapta bien a pantallas bajas (es una maqueta); confirmar los cuatro hitos normativos; aprobar el brainstorm antes de la spec.
