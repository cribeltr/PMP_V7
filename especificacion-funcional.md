# Especificación funcional — Sistema PMP · SEC · HHHA Temuco

> Documento único de especificación funcional, redactado en español neutro y
> profesional, destinado a un programador que deba reimplementar el sistema
> desde cero o mantenerlo.

**Archivo fuente documentado:** `PMP_V3_R10.html` (archivo único entregado, 9.227
líneas, un solo documento HTML autocontenido). Al haber un único archivo en el
contexto, ese es el documentado; no hay versiones alternativas que tratar como
historia.

**Versión declarada por el sistema:** `APP_VERSION = '3.0.0-it1'` ·
`SCHEMA_VERSION = 1`.

---

## 0. Cómo leer este documento

Tengo un sistema de escritorio web —un único archivo HTML que se abre en el
navegador— para gestionar el Programa de Mantenimiento Preventivo (PMP) del
equipamiento clínico de un hospital. Este documento describe **qué hace** y
**por qué**, con el detalle suficiente para reconstruirlo.

Rutas de lectura sugeridas:

- **Si eres el desarrollador que va a implementarlo:** lee todo el documento.
  Presta especial atención a las secciones **4** (pantallas y vistas), **5**
  (flujos completos), **6** (reglas de negocio), **7** (datos y persistencia) y
  **11** (anexo técnico).
- **Si estás cotizando el trabajo:** lee las secciones **1** (resumen
  ejecutivo), **4** (pantallas, con la clasificación MoSCoW de cada una), **9**
  (no negociables) y **11** (anexo técnico).
- **Si eres usuario nuevo del sistema:** lee las secciones **2** (cómo se usa
  día a día) y **3** (glosario).

Convenciones:

- Los **términos del negocio** (PMP, SEC, MP, ciclo, causal, maestro, folio
  SIGEM, grilla) se mantienen tal cual los usa el sistema.
- Los **textos visibles al usuario** (botones, mensajes, errores) se reproducen
  entre comillas y de forma literal. Cuando un mensaje interpola variables, la
  variable se marca con llaves, por ejemplo `{nombre}`.
- Las **referencias cruzadas** apuntan a la sección temática correspondiente
  (por ejemplo "ver R12" o "ver 7.3") para no repetir contenido.
- Las **reglas de negocio** se numeran R1, R2, …; las **pantallas** se numeran
  4.1, 4.2, …; los **flujos** 5.1, 5.2, …

Universo de ejemplo usado a lo largo del documento (datos ficticios pero
coherentes con las reglas del sistema):

- **Técnicos** (tomados de la lista oficial real del sistema, ver 7.1): Ricardo
  Matus Aroca, Daniel Díaz Neira, Cristina Rozas Urrutia, Ignacio Berner
  Bergara.
- **Servicios clínicos:** UCI Adultos, Pabellón Central, Neonatología.
- **Equipos:**
  - "Ventilador mecánico Hamilton C6" — serie `HC6-2207`, inventario
    `INV-4471`, servicio UCI Adultos, familia "Ventilación", frecuencia
    Trimestral.
  - "Monitor de signos vitales Mindray uMEC12" — serie `UM12-8830`, inventario
    `INV-3392`, servicio UCI Adultos, familia "Monitores", frecuencia Semestral.
  - "Bomba de infusión BBraun Infusomat" — serie `BI-1029`, inventario
    `INV-5567`, servicio Pabellón Central, familia "Bombas de infusión",
    frecuencia Anual.
  - "Incubadora neonatal Dräger 8000" — serie `DR8-4410`, inventario
    `INV-2210`, servicio Neonatología, familia "Incubadoras", frecuencia
    Mensual.

---

## 1. Resumen ejecutivo

Tengo un sistema que ayuda al **Subdepartamento de Equipamiento Clínico (SEC)**
del **Hospital Dr. Hernán Henríquez Aravena (HHHA) de Temuco** a planificar,
ejecutar y dejar trazabilidad del **mantenimiento preventivo (MP)** de su parque
de equipos médicos, y a hacer seguimiento de las **reparaciones correctivas**
cuando un equipo falla.

El sistema es una aplicación de un solo archivo HTML. Funciona enteramente en el
navegador del computador, sin servidor: todos los datos viven en el
`localStorage` del navegador (la memoria local del propio navegador). No hay
inicio de sesión con contraseña; el usuario solo se "identifica" eligiendo su
nombre de una lista para personalizar la experiencia.

El insumo principal del sistema es un **archivo Excel maestro** que el hospital
ya mantiene: contiene el inventario de equipos y la grilla anual de los doce
meses con marcas que indican cuándo está programada la MP de cada equipo. El
sistema importa ese maestro, detecta diferencias respecto de lo que ya tenía
cargado, y a partir de ahí permite:

- Consultar el inventario con filtros, columnas configurables y vistas rápidas.
- Registrar cada MP que se ejecuta en terreno, con su resultado (ejecutada, no
  ejecutada, fuera de servicio, dada de baja, o una de ocho causales que
  justifican por qué no se hizo).
- Llevar el **ciclo correctivo** de un equipo que falla: solicitud de trabajo
  con folio SIGEM, envíos a servicio técnico, recepciones y reparación final.
- Asignar mensualmente un técnico responsable a cada equipo programado,
  generando para ello una plantilla Excel con lista desplegable bloqueada.
- Gestionar **pendientes** administrativos, algunos creados a mano y otros
  generados automáticamente por el propio sistema.
- Emitir reportes Excel y anexos imprimibles (ficha técnica, reprogramación,
  retiro por seguridad, puesta en marcha).
- Mantener una agenda de contactos por servicio clínico.

El propósito central es el **cumplimiento del plan anual de MP** y la
**trazabilidad** de cada equipo: en qué estado está, desde cuándo, qué se le
hizo, quién lo hizo, y qué pendientes administrativos arrastra.

Distribución MoSCoW global (ver detalle por pantalla en la sección 4 y resumen
en la sección 9): la mayoría de las funcionalidades del ciclo MP y del ciclo
correctivo son **Debe**; las vistas auxiliares (Agenda, calendario de
pendientes, vistas rápidas del inventario) son **Debería** o **Podría**; la
grabación de sesión y algunas funciones internas no invocadas son **No por
ahora**.

---

## 2. Cómo se usa día a día

Un día típico de trabajo con el sistema:

1. **Abrir el sistema.** Al cargar por primera vez en el computador, el sistema
   pide identificarte: eliges tu nombre de la lista oficial de técnicos del SEC.
   Esa identificación se guarda y se reutiliza.
2. **Pantalla de bienvenida.** La primera vez que abres el sistema cada día,
   aparece un saludo ("Buenos días", "Buenas tardes" o "Buenas noches" según la
   hora) con un resumen del día: tus pendientes para hoy, pendientes vencidos,
   equipos con más de 30 días en estado crítico, ciclos correctivos abiertos, y
   un recordatorio para revisar el maestro del día.
3. **Revisar el maestro.** Si el hospital actualizó el Excel maestro, lo importas
   desde el Dashboard o desde Configuración. El sistema compara contra lo que ya
   tenía y te muestra las diferencias (equipos nuevos, equipos ausentes, cambios
   de datos, cambios de grilla). Decides qué hacer con cada diferencia.
4. **Trabajar el día.** Durante la jornada registras lo que va pasando:
   - Si ejecutas una MP, abres la ficha del equipo y registras la MP con su
     resultado.
   - Si un equipo falla, abres una "Solicitud de trabajo" (con su folio SIGEM)
     que arranca un ciclo correctivo.
   - Si envías un equipo a servicio técnico, registras el envío; cuando vuelve,
     la recepción; cuando queda reparado, la reparación, que cierra el ciclo.
5. **Pendientes.** Revisas la lista de pendientes —algunos los creaste tú, otros
   los generó el sistema automáticamente— y los vas gestionando: cambias su
   estado, agregas subtareas, dejas notas en el log.
6. **Asignación mensual.** Una vez al mes exportas la plantilla de asignación,
   la repartes para que se asigne un técnico responsable a cada equipo
   programado, y luego importas la planilla completada.
7. **Reportes.** Para jefatura, generas el reporte general en Excel, el informe
   mensual por servicio, o imprimes los anexos que correspondan.

Todo el trabajo queda guardado automáticamente en el navegador. Para mover los
datos a otro computador o respaldarlos, usas la función de backup en JSON.

---

## 3. Glosario de conceptos del negocio

- **PMP** — Programa de Mantenimiento Preventivo. El plan anual de mantenciones
  preventivas del equipamiento clínico.
- **SEC** — Subdepartamento de Equipamiento Clínico. El área del hospital
  responsable del PMP. Es el nombre que aparece en la marca del sistema
  ("PMP · SEC").
- **HHHA** — Hospital Dr. Hernán Henríquez Aravena, de Temuco. La institución.
- **MP** — Mantenimiento Preventivo / Mantención Preventiva. Cada intervención
  programada sobre un equipo. En el sistema, "registrar una MP" significa dejar
  constancia de una mantención (o de por qué no se hizo).
- **Maestro** — El archivo Excel institucional con el inventario completo de
  equipos y la grilla anual. Es la fuente de los datos de cada equipo.
- **Grilla anual / grilla** — La franja de doce meses (uno por columna) que para
  cada equipo indica con un marcador (X, R, RA, PM) en qué meses tiene MP
  programada. Ver 7.6.
- **Marcador de grilla** — El símbolo que ocupa una celda mes de la grilla: `X`
  (programada), `R` (reprogramada), `RA` (reprogramación de legado), `PM`
  (puesta en marcha). Una celda puede estar vacía (sin programar).
- **Causal** — Una de ocho razones codificadas (C1 a C8) que justifican por qué
  una MP programada no se pudo ejecutar. Se agrupan en Grupo A y Grupo B. Ver
  7.4.
- **Ciclo correctivo / ciclo** — La secuencia de eventos por la que pasa un
  equipo que falló: solicitud de trabajo, uno o varios envíos a servicio
  técnico, una o varias recepciones, y la reparación que cierra el ciclo.
- **Folio SIGEM** — El número de folio del sistema de gestión de mantenimiento
  del hospital (SIGEM) que identifica una solicitud de trabajo. Es obligatorio
  para abrir un ciclo correctivo vía solicitud.
- **ST** — Servicio Técnico. La empresa externa (o taller) a la que se envía un
  equipo para reparación.
- **Pendiente** — Una tarea administrativa con estado, responsable y fecha de
  compromiso. Algunos se crean a mano; otros los genera el sistema.
- **Período** — Un mes-año concreto, en formato `AAAA-MM` (por ejemplo
  `2026-05`). La asignación de responsables se hace por período.
- **Asignación mensual** — El archivo Excel que, para un período, dice qué
  técnico es responsable de cada equipo programado.
- **Responsable del período** — El técnico asignado a un equipo en un período,
  según el archivo de asignación mensual de ese período.
- **Maestro (responsable del maestro)** — El campo "Responsable" que viene en el
  Excel maestro. Es **referencial**: el sistema lo guarda pero no lo usa como
  fuente de verdad del responsable (ver R24).
- **Técnico oficial** — Uno de los once nombres de la lista cerrada de técnicos
  del SEC. Ver 7.1.
- **Slot / Slot disponible** — Una posición de inventario sin equipo asignado.
  Es uno de los estados posibles de un registro (ver 7.3).
- **Equipo de baja** — Un equipo retirado del PMP. Estado `DeBaja`.
- **Estado crítico** — Cualquiera de los tres estados no operativos:
  `NoOperativo`, `ServicioTecnico`, `Recepcionado` (ver R25).
- **Ficha 360 / ficha** — La ventana modal que muestra toda la información de un
  equipo en pestañas.
- **Anexo** — Documento imprimible institucional (Anexo 1, 3, 4 y 5). Ver 4.7.

---

## 4. Pantallas y vistas

El sistema tiene una **barra lateral** fija a la izquierda con nueve secciones de
navegación, una **barra superior** con el título de la vista y el acceso a la
búsqueda (Ctrl+K), y un **área de contenido** que cambia según la sección
elegida.

### Disposición general (shell)

```
+----------------------------------------------------------------------+
| [P] PMP . SEC          | Dashboard  .  (breadcrumb)        [Buscar K] |
|     HHHA Temuco        +---------------------------------------------+
|                        |                                             |
| NAVEGACION             |  Contenido de la vista activa               |
|  [#] Dashboard         |                                             |
|  [#] Inventario        |                                             |
|  [#] PMP anual         |                                             |
|  [#] Ciclos correctivos|                                             |
|  [#] Entregas          |                                             |
|  [#] Pendientes  (12)  |   <- badges de pendientes                   |
|  [#] Reportes          |                                             |
|  [#] Agenda            |                                             |
|  [#] Configuracion     |                                             |
|                        |                                             |
| Maestro: ...           |                                             |
| [.] Compactar          |                                             |
| [.] Tema oscuro        |                                             |
+------------------------+---------------------------------------------+
```

Comportamientos del shell que el layout no captura:

- La barra lateral se puede **compactar** a modo solo-iconos (~60 px) con el
  botón "Compactar" / "Expandir" del pie. La preferencia se guarda.
- El botón "Tema oscuro" / "Tema claro" alterna el tema. El tema arranca en
  **oscuro** por defecto y la preferencia se guarda.
- El pie de la barra lateral muestra un "chip de sesión" con el nombre del
  maestro cargado, hace cuánto se cargó, si hubo migración desde el sistema
  anterior, y la versión de la aplicación.
- Cuando hay grabación de sesión activa, aparece un indicador rojo "REC · N" en
  el pie.
- La barra superior tiene el botón "Buscar" con el atajo `Ctrl K` que abre la
  paleta de comandos (ver 4.10.20).
- Por debajo de 900 px de ancho de pantalla la barra lateral se oculta y el
  contenido ocupa todo el ancho.
- Antes de que el sistema termine de cargar se muestra una pantalla de arranque
  con el texto "PMP · SEC" y "Cargando sistema…".

Las nueve secciones de navegación, en orden (constante `NAV_ITEMS`):

| Orden | id | Etiqueta | Icono |
|-------|------|-------------------|-------------------|
| 1 | `dash` | Dashboard | ti-layout-dashboard |
| 2 | `inv` | Inventario | ti-stethoscope |
| 3 | `pmp` | PMP anual | ti-calendar-month |
| 4 | `ciclos` | Ciclos correctivos | ti-tools |
| 5 | `entregas` | Entregas | ti-clipboard-list |
| 6 | `tareas` | Pendientes | ti-checks |
| 7 | `reportes` | Reportes | ti-report |
| 8 | `agenda` | Agenda | ti-address-book |
| 9 | `config` | Configuración | ti-settings |

El elemento de navegación "Pendientes" muestra hasta dos badges: el total de
pendientes abiertos (badge azul) y, si los hay, los pendientes vencidos
asignados al usuario actual (badge rojo). Ver R32.

---

### 4.1. Dashboard

**Qué es y para qué sirve.** Es la pantalla de inicio. Da una foto del estado
del parque de equipos, las atenciones críticas, la distribución del parque y un
resumen ejecutivo pensado para jefatura.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Dashboard . Ricardo                       [Importar maestro] [Ver    |
| 1.240 equipos . 82% disponibilidad         bienvenida]               |
+----------------------------------------------------------------------+
| [!] 3 pendientes sin responsable asignado - hacer seguimiento [Revisar]|
+----------------------------------------------------------------------+
| ESTADO OPERACIONAL                                                   |
| +----------+----------+----------+----------+----------+             |
| |Operativos|Fuera de  |Ciclos    |Mis pend. |Pendientes|             |
| |1018 . 82%|operacion |correctivo|hoy       |vencidos  |             |
| |          |  142     |   17     |   4      |   9      |             |
| +----------+----------+----------+----------+----------+             |
| ATENCIONES CRITICAS                                                  |
| +-------------------+-------------------+-------------------+        |
| | Equipos >30 dias  | Ciclos sin avance | MP pendientes May |        |
| | en estado critico | >7 dias           |                   |        |
| |  Equipo A   45d   |  Equipo X   12d   |       38          |        |
| |  Equipo B   38d   |  Equipo Y    9d   | de 120 programadas|        |
| +-------------------+-------------------+-------------------+        |
| DISTRIBUCION DEL PARQUE                                              |
| +---------------------------+---------------------------+            |
| | Por estado                | Top familias con mas      |            |
| |  Operativo    [####] 1018 | equipos no-operativos     |            |
| |  No operativo [#]     58  |  Ventilacion  [####]  12  |            |
| +---------------------------+---------------------------+            |
| +------------------------------------------------------------------+ |
| | [#] Resumen ejecutivo (para jefatura)            [Copiar texto]  | |
| | En este momento hay N equipos en servicio tecnico, ...           | |
| +------------------------------------------------------------------+ |
| ULTIMOS REGISTROS MP                                                 |
| | Fecha | Equipo | Mes | Resultado | Ejecutor |                      |
+----------------------------------------------------------------------+
```

**Información que muestra.**

- **Encabezado:** si el usuario está identificado, el título es "Dashboard ·
  {primer nombre}"; si no, "Dashboard". La descripción muestra "{total} equipos
  · {pct}% disponibilidad" o, si no hay equipos, "Sin equipos cargados. Importá
  el maestro Excel para empezar."
- **Banner de pendientes sin asignar:** si hay pendientes abiertos sin
  responsable, aparece un banner ámbar: "{N} pendiente(s) sin responsable
  asignado — hacer seguimiento." con un botón "Revisar" que lleva a Pendientes
  filtrado por sin asignar.
- **Fila 1 — Estado operacional (5 KPIs clicables):**
  1. "Operativos / {total}" — valor "{n} · {pct}%". Color: verde si pct ≥ 80,
     ámbar si ≥ 50, rojo si menor. Lleva al Inventario filtrado por estado
     Operativo.
  2. "Fuera de operación" — suma de los tres estados no operativos. Lleva al
     Inventario con el filtro "No operativos (todos)".
  3. "Ciclos correctivos" — cantidad de ciclos abiertos. Lleva a Ciclos.
  4. "Mis pendientes hoy" — pendientes abiertos asignados al usuario que vencen
     hoy o antes. Lleva a Pendientes filtrado.
  5. "Pendientes vencidos" — pendientes abiertos cuya fecha de compromiso ya
     pasó. Lleva a Pendientes filtrado.
- **Fila 2 — Atenciones críticas (3 tarjetas):**
  1. "Equipos >30 días en estado crítico" — hasta 5 equipos no operativos con
     más de 30 días en su estado actual, ordenados de mayor a menor. Empty:
     "Sin equipos en alerta."
  2. "Ciclos sin avance >7 días" — hasta 5 ciclos abiertos cuya última
     actividad es de hace más de 7 días. Empty: "Todos los ciclos con avance
     reciente."
  3. "MP pendientes {mes}" — número grande de MP programadas y no ejecutadas
     del mes, con "de {N} programadas · {pct}% cumplimiento" y un botón "Ver
     lista" hacia PMP anual.
- **Fila 3 — Distribución del parque (2 tarjetas):**
  1. "Por estado" — barra por cada estado con conteo y porcentaje; cada fila
     lleva al Inventario filtrado por ese estado.
  2. "Top familias con más equipos no-operativos" — top 10 familias por cantidad
     de equipos no operativos. Empty: "Sin equipos no operativos."
- **Resumen ejecutivo (para jefatura):** un párrafo redactado automáticamente
  con la cantidad de equipos en servicio técnico, recepcionados y no operativos,
  el equipo con más días en estado crítico y la empresa con más equipos en ST.
  Tiene un botón "Copiar texto" que copia el párrafo al portapapeles.
- **Últimos registros MP:** tabla con los últimos 8 registros de MP de todo el
  parque (Fecha, Equipo, Mes, Resultado, Ejecutor). Empty: "Aún no hay registros
  de mantenciones."

**Empty state (sin equipos).** Si no hay equipos cargados, el cuerpo muestra una
tarjeta vacía: icono de estetoscopio, título "Aún no hay inventario", texto
"Cargá el Excel maestro mensual o restaurá un backup JSON para comenzar.", y dos
botones: "Importar maestro" (primario) y "Restaurar backup".

**Acciones del encabezado.** Con equipos cargados: "Importar maestro" y "Ver
bienvenida" (reabre el modal de bienvenida). Sin equipos: "Importar maestro"
(primario) y "Restaurar backup".

**Conexiones.** Cada KPI y cada fila clicable navega a Inventario (4.2), Ciclos
(4.4) o Pendientes (4.6). El botón "MP pendientes" lleva a PMP anual (4.3).

**Criterios de aceptación.**
- Los cinco KPIs reflejan números consistentes con el estado real (ver fórmulas
  en 7.14 y R18b).
- El banner de sin asignar solo aparece si hay al menos un pendiente abierto sin
  responsable.
- "Copiar texto" copia exactamente el párrafo mostrado.

**MoSCoW:** Debe.

---

### 4.2. Inventario

**Qué es y para qué sirve.** Es la tabla maestra de equipos con búsqueda,
filtros avanzados, columnas configurables, vistas rápidas y exportación. Es la
puerta de entrada a la ficha 360 de cada equipo.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Inventario                                       [Exportar filtrado] |
| 1.240 equipos cargados . slots disponibles ocultos                   |
+----------------------------------------------------------------------+
| [Vistas rapidas v] [Columnas v]  (chip de vista activa) [x]           |
+----------------------------------------------------------------------+
| [busqueda...........] [Servicio v][Familia v][Estado v][Empresa ST v] |
|                       [Resp. May 2026 v][Garantia v][Tiempo v][Pend v]|
|                       MP desde [..] hasta [..] x  Gestion [..][..] x  |
|                       [x] Mostrar slots   [x Limpiar]                 |
+----------------------------------------------------------------------+
| 318 equipos coinciden con los filtros . 22 slots ocultos              |
+----------------------------------------------------------------------+
| N Inv | Servicio | Equipo | Familia | Marca | Modelo | Estado | Dias  |
| INV.. | UCI Ad.. | Vent.. | Ventil. | Hamil.| C6     | Operat | 12d   |
| ...                                                                   |
| Cargando mas...                                                       |
+----------------------------------------------------------------------+
```

**Cómo se usa.**

- **Búsqueda libre:** un campo que busca en nombre, marca, modelo, serie,
  inventario, servicio, ubicación y familia. La búsqueda ignora tildes y
  mayúsculas/minúsculas.
- **Filtros (selectores):** Servicio, Familia, Estado, Empresa ST, Responsable
  del período, Garantía, Tiempo en estado, Pendientes. Más dos rangos de fecha:
  "MP desde/hasta" (filtra por fecha de la última MP) y "Gestión desde/hasta"
  (filtra por fecha de la última gestión). Cada rango tiene su botón ✕ para
  limpiarlo. El botón "Limpiar" general reinicia todo.
  - El selector **Estado** ofrece los siete estados más una opción extra
    "No operativos (todos)" que aplica un OR sobre los tres estados críticos.
  - El selector **Tiempo en estado** ofrece ">7 días", ">15 días", ">30 días" y
    solo cuenta equipos en estado crítico.
  - El selector **Pendientes** ofrece "Con pendientes abiertos" / "Sin
    pendientes abiertos".
  - El selector **Garantía** ofrece "En garantía" / "Sin garantía".
- **Mostrar slots:** una casilla que muestra u oculta los slots disponibles. Por
  defecto los slots están **ocultos**. La preferencia se guarda.
- **Columnas configurables:** el botón "Columnas ▾" abre un popover con las 18
  columnas disponibles; se marcan/desmarcan y hay un botón "Restaurar default".
  Ver 7.8 para el catálogo de columnas y las columnas por defecto.
- **Vistas rápidas:** el botón "Vistas rápidas ▾" abre un popover con 8 presets
  (ver 7.9). Cada preset aplica filtros y un conjunto de columnas. Al aplicar un
  preset aparece un chip con su nombre y un ✕ para volver a "Todos activos". Si
  cambias un filtro a mano, el chip pasa a "Vista personalizada".
- **Paginación incremental:** la tabla carga de a 80 filas; al hacer scroll se
  cargan más automáticamente (fila "Cargando más…").
- **Click en una fila:** abre la ficha 360 del equipo (ver 4.10.1).
- **Exportar filtrado:** el botón "Exportar filtrado" del encabezado descarga un
  Excel con los equipos actualmente filtrados, usando las columnas visibles. El
  archivo tiene tres hojas: "Equipos", "Resumen" y "Filtros aplicados". Si la
  lista supera 500 equipos, pide confirmación con el diálogo "Exportar
  Inventario".

**Información que muestra.** La tabla muestra las columnas visibles del catálogo
(ver 7.8). El conteo de resultados aparece arriba de la tabla:
"{N} equipos coinciden con los filtros" más, si los slots están ocultos,
" · {N} slots ocultos".

**Valores por defecto.** Sin filtros aplicados; slots ocultos; columnas por
defecto (ver 7.8); vista "Todos activos". El filtro de Responsable se calcula
sobre el período actual.

**Empty state.** Si no hay equipos cargados: tarjeta con icono de estetoscopio,
título "Sin inventario", texto "Importá el Excel maestro o restaurá un backup
JSON.", botones "Importar maestro" (primario) y "Restaurar backup".

**Conexiones.** Cada fila abre la ficha 360 (4.10.1). El Dashboard (4.1) navega
a esta vista con filtros preaplicados.

**Criterios de aceptación.**
- La búsqueda y los filtros se combinan con AND (todos deben cumplirse).
- "No operativos (todos)" devuelve exactamente la unión de NoOperativo,
  ServicioTecnico y Recepcionado.
- El export refleja exactamente la lista filtrada y las columnas visibles.

**MoSCoW:** Debe (la tabla y los filtros básicos). Las vistas rápidas y las
columnas configurables: Debería.

---

### 4.3. PMP anual

**Qué es y para qué sirve.** Muestra la ejecución y el cumplimiento del plan
anual. Tiene dos modos: vista por mes (con detalle de actividad de un mes) y
vista anual (la grilla de 12 meses por equipo).

**Wireframe (modo mes):**

```
+----------------------------------------------------------------------+
| PMP . grilla                                                         |
| Ejecucion y cumplimiento del plan anual.                             |
+----------------------------------------------------------------------+
| [busqueda...] [Vista por mes v][Mayo v][Servicio v][Familia v][Frec v]|
+----------------------------------------------------------------------+
| Mayo . 120 equipos con actividad                                     |
+----------------------------------------------------------------------+
| Servicio | Equipo | Frec | Programado | Resultado | Fecha | Ejec |   |
| UCI Ad.. | Vent.. | Trim | X          | SI        | 03-05 | Daniel|[Registrar]|
+----------------------------------------------------------------------+
| +----------+----------+----------+----------+                        |
| |Mayo .    |Ejecutadas|Causaliz. |Pendientes|   <- KPIs cumplimiento  |
| |program.  |  (SI)    |          |          |                        |
| |  120     | 96 (80%) |   12     |   12     |                        |
| +----------+----------+----------+----------+                        |
+----------------------------------------------------------------------+
```

**Wireframe (modo anual):**

```
| Servicio | Equipo | Ene Feb Mar Abr May Jun Jul Ago Sep Oct Nov Dic |
| UCI Ad.. | Vent.. |  X       v        X                R           |
```

**Cómo se usa.**

- **Selector de modo:** "Vista por mes" o "Vista anual (12 meses)".
- **Modo mes:** se elige el mes; la tabla lista los equipos con actividad en ese
  mes (los que tienen marcador en la grilla o registro de MP). Columnas:
  Servicio, Equipo, Frecuencia, Programado (marcador), Resultado, Fecha,
  Ejecutor, y un botón "Registrar" por fila. Las filas se ordenan poniendo
  primero los pendientes, luego los causalizados, luego los ejecutados. Click en
  la fila abre la ficha; el botón "Registrar" abre el modal de registrar MP con
  el mes preseleccionado.
- **Modo anual:** una grilla de 12 columnas-mes por equipo. Cada celda muestra
  el marcador (X/R/RA/PM) o un "✓" si esa MP ya se ejecutó. Click en una celda
  abre el modal de edición de celda de grilla (ver 4.10.9). El modo anual limita
  la salida a 300 equipos y avisa "Mostrando 300 de {N} — afina los filtros."
- **Filtros:** búsqueda libre, Servicio, Familia, Frecuencia. El modo anual y el
  modo mes comparten estos filtros. Solo se muestran equipos que no son slot y
  que no están de baja.
- **KPIs de cumplimiento:** cuatro tarjetas calculadas sobre el **mes actual**
  (no sobre el mes elegido en el selector): "{mes} · programadas", "Ejecutadas
  (SI)" con porcentaje, "Causalizadas", "Pendientes". Ver fórmula en R18b y 7.14.

**Empty state.** Sin inventario: tarjeta "Sin inventario", texto "Cargá el
maestro Excel desde Dashboard o Configuración." En modo mes sin actividad: "Sin
actividad programada para este mes". En modo anual sin equipos con los filtros:
"Sin equipos con los filtros actuales".

**Conexiones.** Abre la ficha 360 (4.10.1) y los modales de registrar MP
(4.10.2) y editar celda de grilla (4.10.9).

**Criterios de aceptación.**
- En modo anual, una celda con MP ejecutada muestra "✓" aunque tenga marcador.
- Los KPIs de cumplimiento usan siempre el mes calendario actual.

**MoSCoW:** Debe.

---

### 4.4. Ciclos correctivos

**Qué es y para qué sirve.** Vista global de los ciclos correctivos: todos los
abiertos más los cerrados en los últimos 60 días.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Ciclos correctivos                                                   |
| Vista global de ciclos abiertos y cerrados (ultimos 60 dias).        |
+----------------------------------------------------------------------+
| Filtrar: [Todos los estados v] [Todas las empresas v] [Todos resp. v]|
+----------------------------------------------------------------------+
| 17 ciclos                                                            |
| Equipo | Estado | Solicitud | Ultimo envio | Recepcion | Reparac | Pend|
| Vent.. | abierto|19-5988    | Mindray      |  --       | abierto | 2   |
|        | 12d    |03-05      |  05-05 . 7d  |           | hace12d |     |
+----------------------------------------------------------------------+
```

**Cómo se usa.**

- **Filtros:** estado ("Todos los estados" / "Solo abiertos" / "Solo
  cerrados"), empresa de ST, responsable. El filtro de responsable considera los
  responsables de la solicitud, los envíos, las recepciones y la reparación.
- **Tabla:** una fila por ciclo, con columnas Equipo, Estado, Solicitud (folio y
  fecha), Último envío (empresa, fecha y días en ST), Recepción (fecha y días),
  Reparación, y Pendientes (pendientes abiertos vinculados al ciclo). El estado
  de un ciclo abierto se muestra con color según los días transcurridos: rojo
  >30 días, ámbar >14 días, azul el resto. Un ciclo cancelado se muestra como
  "cancelado".
- Las filas se ordenan por fecha del primer evento del ciclo, descendente.
- Click en una fila abre la ficha 360 del equipo.

**Empty state.** Sin ciclos activos: tarjeta con icono de herramientas, título
"Sin ciclos activos", texto "Los ciclos se crean desde la ficha del equipo con
los botones + Solicitud / + Envío / + Recepción / + Reparación."

**Conexiones.** Abre la ficha 360 (4.10.1). Los ciclos se crean desde los
modales 4.10.10 a 4.10.13.

**MoSCoW:** Debe.

---

### 4.5. Entregas

**Qué es y para qué sirve.** Gestiona la asignación mensual de responsables. Por
cada período muestra los KPIs del mes, los KPIs de asignación, y una tarjeta
expandible por cada técnico con sus equipos.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Entregas                          [Importar asignacion][Exportar     |
| Mayo 2026 . archivo asig_mayo.xlsx cargado hace 2 dias . 280 de 295   |
| equipos . 15 sin match              plantilla]                       |
+----------------------------------------------------------------------+
| Periodo: [Mayo 2026 v]  [! 15 sin match]                             |
+----------------------------------------------------------------------+
| MES MAYO 2026                                                        |
| +----------+----------+----------+----------+----------+             |
| |Con marca |Programad.|Ejecutadas|Causaliz. |Pendientes|             |
| |en grilla |  (X/R)   |   (SI)   |          |          |             |
| +----------+----------+----------+----------+----------+             |
| ASIGNACION DE RESPONSABLES                                           |
| +----------+----------+----------+                                   |
| |Tecnicos  |Equipos   |Sin       |                                   |
| |activos   |asignados |asignar   |                                   |
| +----------+----------+----------+                                   |
| > Daniel Diaz Neira    42 equipos . 18 programados Mayo . cumpl 78%  |
| > Cristina Rozas...    38 equipos ...                                |
| > (sin asignar)        15 equipos                                    |
+----------------------------------------------------------------------+
```

**Cómo se usa.**

- **Selector de período:** elige el período (mes-año). Si no hay períodos
  cargados, se muestra el período actual.
- **Acciones del encabezado:** "Importar asignación" (carga un Excel de
  asignación mensual) y "Exportar plantilla" (genera la plantilla Excel para
  repartir, ver 5.6 y R33).
- **Botón de sin match:** si el archivo de asignación tiene filas que no
  coincidieron con ningún equipo, aparece un botón "{N} sin match" que abre un
  modal con esas filas (ver 4.10.16).
- **Sección "Mes":** cinco KPIs clicables — "Con marca en grilla", "Programadas
  (X/R)", "Ejecutadas (SI)" con porcentaje, "Causalizadas", "Pendientes". Cada
  KPI con valor abre un modal con la lista de equipos que lo componen (ver
  4.10.17); algunos modales permiten exportar a Excel.
- **Sección "Asignación de responsables":** tres KPIs — "Técnicos activos"
  (abre el modal de técnicos del período, 4.10.18), "Equipos asignados" (abre la
  lista), "Sin asignar" (recarga la vista enfocando al grupo "(sin asignar)").
- **Tarjetas por técnico:** una tarjeta expandible por responsable, con el
  conteo de equipos, programados del mes y porcentaje de cumplimiento, más pills
  de programadas/ejecutadas/causalizadas/pendientes. Al expandir, muestra la
  tabla de equipos de ese técnico ordenada poniendo primero los pendientes. El
  grupo "(sin asignar)" siempre va al final.

**Información clave.** Si el período tiene archivo de asignación cargado, la
descripción del encabezado muestra el archivo, hace cuánto se cargó, cuántos
equipos se matchearon y cuántos quedaron sin match. Si no hay archivo: "{período}
· sin archivo de asignación — todos los equipos quedan en (sin asignar)".

**Empty state.** Sin inventario: tarjeta "Sin inventario", texto "Cargá el
maestro primero."

**Conexiones.** Importa/exporta asignación (5.6). Abre la ficha 360 y modales de
equipos del KPI y técnicos del período.

**MoSCoW:** Debe.

---

### 4.6. Pendientes

**Qué es y para qué sirve.** Gestiona los pendientes administrativos del SEC.
Tiene dos modos: lista (agrupada por urgencia) y calendario (grid mensual por
fecha de compromiso).

**Wireframe (modo lista):**

```
+----------------------------------------------------------------------+
| Pendientes                                          [+ Nuevo pendiente]|
| Pendientes administrativos del SEC (folios SIGEM, ...).              |
+----------------------------------------------------------------------+
| [Lista] [Calendario]                                                 |
| Filtrar: [Estado v] [Responsable v]  Compromiso: desde[..] hasta[..] x|
+----------------------------------------------------------------------+
| VENCIDOS (3)                                                         |
| +------------------------------------------------------------------+ |
| | Avanzar ciclo correctivo del equipo Ventilador... [ciclo-correc.]| |
| | [Abierto] [vencido hace 4d]                                      | |
| | Ventilador mecanico . Asignado: Daniel . Vence 18-05 (hace 4d)   | |
| | [v Gestionar]                                                    | |
| +------------------------------------------------------------------+ |
| POR VENCER (<=3d) (2)  ...                                           |
| ABIERTOS (5)  ...                                                    |
| CERRADOS RECIENTES (20)  ...                                         |
+----------------------------------------------------------------------+
```

**Cómo se usa.**

- **Modos:** "Lista" y "Calendario".
- **Filtros:** Estado del pendiente, Responsable (incluye "(sin asignar)" y la
  lista oficial de técnicos), y un rango de fechas de compromiso (no aplica en
  modo calendario).
- **Modo lista — agrupación por urgencia:** los pendientes se agrupan en seis
  secciones, en orden: "Vencidos", "Por vencer (≤3d)", "Abiertos", "En curso",
  "Esperando", "Cerrados recientes". Cada sección muestra su conteo. Los
  cerrados se limitan a los últimos 20.
- **Tarjeta de pendiente:** colapsada por defecto. Muestra descripción, tipo,
  estado, "vencido hace {N}d" si corresponde y el avance de subtareas. El botón
  "Gestionar" la expande. Si el pendiente es de tipo `diferencias-maestro`,
  aparece además el botón "Revisar diferencias".
- **Tarjeta expandida:** permite cambiar el estado del pendiente, editarlo,
  reabrirlo (si está cerrado), gestionar subtareas (agregar, marcar, eliminar) y
  agregar notas al log. El log se muestra en orden cronológico descendente.
- **Modo calendario:** un grid mensual (semana de lunes a domingo) que ubica
  cada pendiente en el día de su fecha de compromiso. Hasta 3 por celda; si hay
  más, aparece "+ N más". Navegación de mes con flechas y botón "Hoy". Los
  pendientes sin fecha de compromiso aparecen en un pie: "{N} pendiente(s) sin
  fecha de compromiso — solo visibles en modo Lista".
- **Foco al navegar:** cuando se llega a esta vista desde la ficha de un equipo,
  el pendiente objetivo se expande, se resalta con una animación y se hace
  scroll hacia él.

**Valores por defecto.** Modo lista; sin filtros. El nuevo pendiente trae fecha
de compromiso a 3 días hábiles y asignado al usuario actual.

**Empty state.** Sin pendientes: tarjeta "Sin pendientes", texto "Se generan
automáticamente desde el flujo de causales C3 / SIGEM, o podés crearlos
manualmente.", botón "Nuevo pendiente". Con filtros sin resultados: "Sin
pendientes con el filtro actual".

**Conexiones.** Abre la ficha del equipo vinculado, el modal de diferencias del
maestro (4.10.4) y los modales de nuevo/editar pendiente (4.10.14/4.10.15).

**MoSCoW:** Debe (lista y gestión). Modo calendario: Podría.

---

### 4.7. Reportes

**Qué es y para qué sirve.** Centraliza los exportes Excel, el informe mensual
por servicio y los anexos imprimibles.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Reportes                                                             |
| Exportes Excel, informe mensual por servicio y anexos imprimibles.   |
+----------------------------------------------------------------------+
| EXPORTES EXCEL                                                       |
| +----------------+----------------+----------------+                 |
| | Reporte general| MP pendientes  | Historial      |                 |
| | (multi-hoja)   | (mes actual)   | completo       |                 |
| |       [Generar]|       [Generar]|       [Generar]|                 |
| +----------------+----------------+----------------+                 |
| INFORME MENSUAL POR SERVICIO                                         |
| [Servicio v] [Mes v] [Anio]                                          |
| KPIs: Equipos, Programadas, Ejecutadas, Causalizadas, Pendientes     |
| [Excel] [Imprimir]                                                   |
| ANEXOS IMPRIMIBLES                                                   |
| [busqueda equipo...]                                                 |
| Anexo 1 . Anexo 3 . Anexo 4 . Anexo 5                                |
+----------------------------------------------------------------------+
```

**Cómo se usa.**

- **Exportes Excel:** tres tarjetas clicables:
  - "Reporte general" — Excel multi-hoja: Resumen, Inventario, En ST · NoOp ·
    Recep, MP pendientes del mes, Historial del año, Por servicio.
  - "MP pendientes (mes actual)" — listado de equipos con MP programada y sin
    ejecutar este mes.
  - "Historial completo" — todas las MP registradas, de todos los años.
- **Informe mensual por servicio:** se elige servicio, mes y año; la pantalla
  muestra una previsualización con cinco KPIs (Equipos, Programadas, Ejecutadas,
  Causalizadas, Pendientes) y dos botones "Excel" e "Imprimir".
- **Anexos imprimibles:** se busca un equipo; al elegirlo se habilitan las
  tarjetas de anexos:
  - **Anexo 1 — Ficha técnica del equipo.** Siempre disponible.
  - **Anexo 3 — Reprogramación de MP.** Requiere que el equipo tenga al menos
    una causal registrada; se elige cuál. Si no hay: "Sin causales registradas".
  - **Anexo 4 — Retiro por seguridad.** Solo disponible si el equipo tiene una
    causal de Grupo A con más de 30 días sin resolver. Si no: "No corresponde —
    sin causal Grupo A >30d".
  - **Anexo 5 — Puesta en marcha.** Requiere al menos un registro SI con estado
    final Operativo. Si no: "Sin registros SI · Operativo".

> No existe Anexo 2 en el sistema.

**Empty state.** Sin datos: tarjeta "Sin datos", texto "Cargá el maestro Excel
primero."

**Conexiones.** Los anexos se imprimen abriendo una ventana de impresión del
navegador (ver 11.6).

**MoSCoW:** Debe (reporte general, informe por servicio). Anexos imprimibles:
Debería.

---

### 4.8. Agenda

**Qué es y para qué sirve.** Mantiene una agenda de contactos por servicio
clínico. Por cada servicio se guardan tres personas de contacto.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Agenda . contactos por servicio                                      |
| 32 servicios . 8 con contactos completos . 14 sin contactos ...      |
+----------------------------------------------------------------------+
| [busqueda...] [Todos][Sin contactos][Con contactos] [Orden v]        |
+----------------------------------------------------------------------+
| 32 servicios coinciden con los filtros                               |
| +---------------------------+---------------------------+            |
| | UCI Adultos          (48) | Pabellon Central     (60) |            |
| | Supervisor   Juan Perez   | Supervisor  + Agregar...  |            |
| |   correo . celular . anexo|                           |            |
| | Encargado eq + Agregar... | ...                       |            |
| | Jefe del CR  + Agregar... |                           |            |
| +---------------------------+---------------------------+            |
+----------------------------------------------------------------------+
```

**Cómo se usa.**

- **Búsqueda y filtros:** búsqueda por servicio o persona (nombre o correo);
  chips "Todos" / "Sin contactos" / "Con contactos"; selector de orden ("Sin
  contactos primero", "A–Z", "Más equipos primero").
- **Tarjeta por servicio:** muestra el nombre del servicio, la cantidad de
  equipos, y una mini-fila por cada uno de los tres tipos de contacto. Cada
  contacto cargado muestra nombre, correo (enlace `mailto:`), celular (enlace
  `tel:`) y anexo. Los contactos vacíos muestran un botón "Agregar {tipo}".
- **Edición rápida:** el lápiz de cada contacto abre un modal pequeño para
  agregar/editar/borrar esa persona.
- **Edición completa:** el lápiz del encabezado de la tarjeta abre un panel
  lateral (drawer) con los tres contactos y un campo de notas.

Los tres tipos de contacto son: **Supervisor**, **Encargado de equipos**, **Jefe
del CR** (constante `CONTACTO_TIPOS`). Cada persona tiene los campos: nombre
completo, correo, anexo, celular (constante `PERSONA_CAMPOS`).

**Empty state.** Sin servicios: tarjeta "Sin servicios", texto "Cargá el
inventario maestro primero." Sin coincidencias de filtro: "Sin coincidencias."

**MoSCoW:** Debería.

---

### 4.9. Configuración

**Qué es y para qué sirve.** Concentra la persistencia, las importaciones, la
lista de técnicos oficiales, las diferencias ignoradas, la identificación del
usuario, la grabación de sesión y el mantenimiento destructivo.

**Wireframe:**

```
+----------------------------------------------------------------------+
| Configuracion                                                        |
| Persistencia, importaciones y mantenimiento del sistema.             |
+----------------------------------------------------------------------+
| Datos                              1.240 equipos . 36 pendientes     |
|  Version app / Schema / Maestro cargado / Fecha de carga / Migrado   |
|  [Importar maestro][Descargar backup][Restaurar backup]              |
+----------------------------------------------------------------------+
| Tecnicos oficiales del SEC                            11 cargados    |
|  [pill x][pill x]...   [nombre.....] [+ Agregar]                     |
+----------------------------------------------------------------------+
| Diferencias del maestro ignoradas                  N decisiones      |
+----------------------------------------------------------------------+
| Mi usuario                                                           |
|  Identificado como: Ricardo Matus Aroca       [Cambiar usuario]      |
+----------------------------------------------------------------------+
| Grabacion de sesion           [Iniciar grabacion]                    |
+----------------------------------------------------------------------+
| Mantenimiento                                                        |
|  [Borrar todos los datos]                                            |
+----------------------------------------------------------------------+
```

**Tarjetas (en orden):**

1. **Datos.** Muestra versión de la app, versión de esquema, maestro cargado,
   fecha de carga y si hubo migración desde legacy. Botones: "Importar maestro",
   "Descargar backup", "Restaurar backup".
2. **Técnicos oficiales del SEC.** Lista editable de técnicos: cada uno se
   muestra como pill con una ✕ para quitarlo; un campo de texto y el botón
   "Agregar" suman uno nuevo (la lista se ordena alfabéticamente al agregar).
   Esta lista (`STATE.tecnicosOficiales`) es distinta de la constante
   `TECNICOS_OFICIALES` — ver 7.1 y nota en 11.4.
3. **Diferencias del maestro ignoradas.** Tabla con las decisiones de "ignorar"
   persistidas; cada fila tiene un botón "Revertir". Hay un botón "Olvidar todas
   las decisiones". Si no hay decisiones: "No hay decisiones de "ignorar"
   registradas."
4. **Mi usuario.** Muestra el usuario identificado y un botón "Cambiar usuario".
5. **Grabación de sesión.** Botón "Iniciar grabación" / "Detener grabación".
6. **Mantenimiento.** Botón rojo "Borrar todos los datos" (operación
   destructiva con confirmación).

**MoSCoW:** Debe (datos, técnicos, usuario, mantenimiento). Diferencias
ignoradas: Debería. Grabación de sesión: Podría.

---

### 4.10. Modales, drawers y popovers

El sistema usa modales centrados, un drawer lateral, popovers anclados, toasts
(avisos efímeros abajo a la derecha) y diálogos de confirmación. Los modales se
pueden apilar; se cierran con Esc, con clic fuera (salvo los críticos) o con la
✕. La navegación por teclado queda atrapada dentro del modal activo.

#### 4.10.1. Ficha 360 del equipo

Modal grande con el nombre del equipo como título y un subtítulo con familia,
servicio, serie e inventario. Arriba muestra banners de alerta (ver R9 y
alertas), una franja de pills (estado, garantía, frecuencia, "Desde {relativo}",
ciclos abiertos) y siete pestañas:

| Pestaña | Contenido |
|--------------|-----------|
| Datos | Lista de todos los campos del equipo (solo lectura). |
| Garantía | Estado de garantía, proveedor y vigencia. |
| Grilla anual | Las 12 celdas-mes; click en una abre el editor de celda. |
| Historial MP | Tabla de registros de MP; click en una fila la edita. |
| Eventos | Línea de tiempo de eventos del equipo. |
| Ciclos | Tarjetas con el árbol de cada ciclo correctivo. |
| Pendientes | Tarjetas de los pendientes vinculados al equipo. |

El pie del modal tiene los botones: "Cerrar", "Registrar MP", "+ Solicitud",
"+ Envío ST", "+ Recepción", "+ Reparación" (primario). Los cuatro últimos están
deshabilitados si el equipo es slot o está de baja, con el tooltip "No disponible
para slots o equipos de baja".

La leyenda de la pestaña Grilla anual es, literal: "X = programada · R =
reprogramada · RA = legado · PM = puesta en marcha · ✓ = MP ejecutada."

Empty states de pestañas: "Sin registros de MP todavía.", "Aún no hay eventos en
el timeline.", "No hay ciclos correctivos para este equipo. Usá los botones del
footer para crear una solicitud, envío, recepción o reparación.", "Sin
pendientes administrativos vinculados.", "Sin garantía activa".

**MoSCoW:** Debe.

#### 4.10.2. Registrar MP

Ver flujo completo en 5.1. Modal mediano titulado "Registrar MP" (o "Editar
registro MP" al editar). Campos: fecha real del evento, mes computable
(autodetectado de la fecha, sobrescribible), resultado, campos condicionales
según resultado, ejecutor (obligatorio, de la lista oficial), observación, y —al
editar y cambiar el ejecutor— motivo del cambio de ejecutor (obligatorio). Un
panel de contexto arriba muestra la programación del mes, el último registro y
los meses desde la última MP exitosa. **MoSCoW:** Debe.

#### 4.10.3. Vinculación de causales (C2, C3, SI con estado No Operativo)

Tres variantes: vinculación C2 (4.10.7), vinculación C3 y vinculación de MP
ejecutada con estado No Operativo (ambas en el mismo modal, 4.10.8). Ver 5.2.

#### 4.10.4. Diferencias detectadas en el maestro

Modal grande que aparece tras importar el maestro si hay diferencias. Ver 5.5.
Cuatro KPIs arriba (Equipos nuevos, Ausentes, Con cambios, Cambios en grilla),
acciones globales ("Marcar todo como ignorado", "Marcar todo como pendiente") y
cuatro pestañas (Nuevos, Ausentes, Datos, Grilla). El pie ofrece "Crear pendiente
consolidado". En modo revisión (abierto desde un pendiente), el pie ofrece
"Marcar revisado". **MoSCoW:** Debería.

#### 4.10.5. Identificar usuario

Modal pequeño "¿Quién sos?" con un selector de la lista oficial de técnicos. Es
crítico (no se cierra con clic fuera) la primera vez. Al confirmar, guarda el
usuario y muestra el toast "Identificado como {nombre}." **MoSCoW:** Debería.

#### 4.10.6. Bienvenida diaria

Modal mediano crítico con el saludo, el resumen del día y recordatorios. Ver 2 y
5.7. **MoSCoW:** Podría.

#### 4.10.7. Vincular causal C2

Ver 5.2. **MoSCoW:** Debe (con la salvedad técnica de 11.4).

#### 4.10.8. Vincular causal C3 / Vincular MP con estado No Operativo

Ver 5.2. **MoSCoW:** Debe.

#### 4.10.9. Editar celda de grilla

Modal pequeño "Grilla · {mes}". Permite cambiar el marcador del mes entre las
cinco opciones (ver 7.6) y ofrece un botón "Registrar MP en este mes". Al guardar
registra un evento de tipo GRILLA. **MoSCoW:** Debería.

#### 4.10.10. + Solicitud de trabajo

Ver 5.3. **MoSCoW:** Debe.

#### 4.10.11. + Envío a Servicio Técnico

Ver 5.3. **MoSCoW:** Debe.

#### 4.10.12. + Recepción

Ver 5.3. **MoSCoW:** Debe.

#### 4.10.13. + Reparación

Ver 5.3. **MoSCoW:** Debe.

#### 4.10.14. Nuevo pendiente / 4.10.15. Editar pendiente

Modales pequeños para crear o editar un pendiente. Ver 5.4. **MoSCoW:** Debe.

#### 4.10.16. Filas sin match

Modal con la tabla de filas del archivo de asignación que no coincidieron con
ningún equipo. **MoSCoW:** Debería.

#### 4.10.17. Equipos del KPI

Modal con la lista de equipos que componen un KPI de Entregas, con opción de
exportar a Excel en algunos casos. **MoSCoW:** Podría.

#### 4.10.18. Técnicos del período

Modal con la lista de técnicos activos del período y su conteo de equipos.
**MoSCoW:** Podría.

#### 4.10.19. Detalle de pendiente / Pendientes del día

Modales del modo calendario de Pendientes. **MoSCoW:** Podría.

#### 4.10.20. Paleta de comandos

Se abre con `Ctrl+K` o el botón "Buscar". Permite ir a una vista, ejecutar una
acción o abrir la ficha de un equipo. Tres grupos: "Ir a", "Acciones",
"Equipos". Las acciones disponibles son: "Importar maestro", "Importar
asignación mensual", "Descargar backup", "Restaurar backup", "Alternar tema
claro/oscuro", "Iniciar/Detener grabación de sesión". Navegación con flechas y
Enter. **MoSCoW:** Debería.

#### 4.10.21. Confirmar período

Modal pequeño que aparece al importar una asignación cuyo nombre de archivo no
trae mes/año detectables. Pide mes y año. **MoSCoW:** Debería.

#### 4.10.22. Elegir registro para anexo / Drawer de contacto / Quick contacto

Modales auxiliares de Reportes y Agenda, descritos en 4.7 y 4.8. **MoSCoW:**
Debería / Podría.

---

## 5. Flujos completos

### 5.1. Registrar una MP

**Quién y cuándo.** Un técnico, después de ejecutar (o de constatar que no pudo
ejecutar) una mantención preventiva en terreno.

**Pasos.**

1. Desde la ficha del equipo (botón "Registrar MP"), desde PMP anual (botón
   "Registrar" de la fila o "Registrar MP en este mes" del editor de celda) o
   desde Entregas (botón "MP" de la fila del técnico), se abre el modal
   "Registrar MP".
2. El modal muestra un **panel de contexto** del mes elegido: si hay algo
   programado en la grilla, si ya existe un registro SI del mes (con aviso "Ya
   hay un registro SI en {mes}…"), si hay una causal previa, y hace cuántos
   meses fue la última MP exitosa.
3. El usuario completa:
   - **Fecha real del evento** (admite registro retroactivo). Al cambiarla, el
     mes computable se autodetecta.
   - **Mes computable** (autodetectado, sobrescribible).
   - **Resultado**: uno de los 12 valores de `RESULTADOS_MP` (ver 7.5).
   - **Campos condicionales según resultado:**
     - Si el resultado es **SI**: aparece "Estado final" con tres opciones —
       Operativo, No operativo, Fuera de servicio.
     - Si el resultado es **BAJA**: aparece "Tipo de baja" con los cinco valores
       de `TIPOS_BAJA` (ver 7.7).
     - Si el resultado es una **causal C1–C8**: aparece un banner explicativo
       del grupo de la causal y, para C2/C3, qué pasará al guardar.
   - **Ejecutor responsable** (obligatorio, de la lista oficial del SEC).
   - **Observación**.
4. Al guardar, el sistema valida: fecha válida, ejecutor obligatorio, y —si se
   edita y se cambió el ejecutor— motivo del cambio obligatorio.
5. El sistema registra la MP en el historial del equipo y aplica la transición
   de estado (ver R2–R7):
   - **SI** → el equipo queda en el estado final elegido.
   - **FS** → el equipo queda Fuera de servicio.
   - **BAJA** → el equipo queda De baja.
   - **NO, C1, C4, C5, C6, C7, C8** → el estado del equipo no cambia.
   - **C2** → al cerrar el modal se abre la vinculación C2.
   - **C3** → al cerrar el modal se abre la vinculación C3.
   - **SI con estado final No operativo** → se abre la vinculación
     "MP con estado No Operativo".
6. Si no hubo vinculación, se muestra el toast "MP registrada." (o "MP
   actualizada." al editar).

**Edición retroactiva.** Desde la pestaña Historial MP de la ficha se puede
abrir un registro existente para editarlo. Al editar, el selector de ejecutor
incluye también ejecutores históricos. Si se cambia el ejecutor, es obligatorio
indicar el motivo del cambio.

### 5.2. Vincular una causal a un ciclo correctivo

**Cuándo.** Al guardar una MP con resultado C2, C3, o SI con estado final No
operativo. También desde el banner de alerta de la ficha ("Vincular ahora").

**Causal C2 (equipo ya en servicio técnico).** El modal "Vincular causal C2"
("El equipo pasa a En Servicio Técnico al confirmar.") ofrece dos opciones:
"Vincular a envío existente de un ciclo abierto" y "Crear ciclo con envío ya
hecho". Al confirmar la vinculación a un envío existente, el equipo pasa a En
Servicio Técnico. Si se cancela, el toast es "Causal C2 sin vincular — el equipo
no cambia de estado. Aparecerá aviso en la ficha." (Ver la limitación técnica de
este modal en 11.4.)

**Causal C3 (equipo a la espera de repuestos) y MP con estado No Operativo.**
Ambas usan el mismo modal, con textos distintos. Ofrece tres opciones:

1. **Vincular a ciclo correctivo existente** — se elige uno de los ciclos
   abiertos del equipo. El equipo pasa a No Operativo.
2. **Crear ciclo con solicitud ya generada por el servicio clínico** — se piden
   fecha real del problema, detección, folio SIGEM y responsable. El folio SIGEM
   es obligatorio. Se crea un ciclo correctivo (mediante el mismo mecanismo de
   "Solicitud de trabajo").
3. **Crear pendiente "Solicitar a servicio clínico"** — cuando aún no hay folio
   SIGEM. Se crea un pendiente de tipo `solicitud-clinico` con vencimiento en
   días hábiles (configurable, por defecto 3). El equipo pasa a No Operativo.

Si se cierra con "Vincular después", la MP se marca como "sin vincular" y la
ficha del equipo muestra un banner de alerta hasta que se vincule. El toast de
cancelación es, para C3: "Causal C3 registrada — equipo No Operativo sin vincular
a ciclo. Aparecerá un aviso en la ficha hasta que vincules.", y para el caso de
MP con estado No Operativo: "MP registrada — equipo No Operativo sin vincular a
ciclo. Aparecerá un aviso en la ficha hasta que vincules."

### 5.3. Ciclo correctivo completo

El ciclo correctivo es una secuencia de cuatro tipos de evento, todos
registrados desde el pie de la ficha del equipo. Modelo de datos en 11.2.

**Paso 1 — Solicitud de trabajo (modal "+ Solicitud de trabajo").**

- Se piden: folio SIGEM (obligatorio), fecha real de la solicitud (admite
  retroactivo, no puede ser futura), responsable (obligatorio, lista oficial),
  observaciones.
- Al crear: se abre un ciclo correctivo, el equipo pasa a **No Operativo** con la
  fecha real, y se genera automáticamente un pendiente de tipo `ciclo-correctivo`
  con descripción "Avanzar ciclo correctivo del equipo {nombre} (folio {folio})"
  y vencimiento a 5 días hábiles.
- Toast: "Solicitud creada · ciclo correctivo abierto · pendiente generado
  (vence {fecha})."

**Paso 2 — Envío a Servicio Técnico (modal "+ Envío a Servicio Técnico").**

- Se elige a qué solicitud abierta sin envío vincular, o "Iniciar el ciclo desde
  el envío (sin solicitud previa)".
- Se piden: número de envío (obligatorio), fecha del envío, empresa ST
  (obligatoria, con autocompletado de empresas ya usadas), responsable
  (obligatorio), observaciones.
- Al crear: el equipo pasa a **En Servicio Técnico**.
- Toast: "Envío registrado · equipo en Servicio Técnico."

**Paso 3 — Recepción (modal "+ Recepción").**

- Se elige a qué envío sin recepción vincular, o "Iniciar el flujo desde la
  recepción (sin envío previo)".
- Se piden: fecha de recepción, guía de despacho, responsable (obligatorio),
  observaciones.
- Al crear: el equipo pasa a **Recepcionado** y se genera automáticamente un
  pendiente de tipo `reparacion-pendiente` con vencimiento a 5 días hábiles.
- Toast: "Recepción registrada · pendiente de reparación creado (vence
  {fecha})."

**Paso 4 — Reparación (modal "+ Reparación").**

- Se elige el ciclo abierto a cerrar, o "Reparación in-situ sin envío previo
  (crear ciclo cerrado)".
- Se piden: fecha de reparación, responsable (obligatorio), observaciones.
- Al guardar: el ciclo se **cierra**, el equipo vuelve a **Operativo**, se
  calcula el tiempo total del ciclo, y se cierran automáticamente los pendientes
  vinculados al ciclo.
- Toast: "Reparación registrada · ciclo cerrado · equipo Operativo · {N}
  pendiente(s) cerrado(s)."

Los cuatro pasos son independientes pero relacionados: un ciclo puede arrancar
en cualquiera de ellos. La ficha, pestaña Ciclos, muestra cada ciclo como un
árbol de eventos con tarjetas de tiempos (tiempo total del ciclo, días
acumulados en No Operativo, en Servicio Técnico y en Recepcionado).

### 5.4. Gestionar pendientes

**Crear un pendiente a mano.** Botón "Nuevo pendiente" en la vista Pendientes:
se piden descripción (obligatoria), asignado, fecha de compromiso y equipo
opcional. Toast: "Pendiente creado."

**Gestionar un pendiente.** En la tarjeta expandida:

- **Cambiar estado** entre Abierto, En curso, Esperando, Cerrado. Cerrar pide
  confirmación. Cambiar de Cerrado a otro estado lo reabre.
- **Editar** descripción, asignado, equipo y fecha de compromiso (los cambios
  quedan registrados en el log).
- **Reabrir** un pendiente cerrado.
- **Subtareas:** agregar, marcar como completadas, eliminar.
- **Notas:** agregar entradas al log; el log también recibe automáticamente las
  entradas de creación, cambio de estado y edición.

### 5.5. Importar el maestro y revisar diferencias

1. Desde Dashboard o Configuración, "Importar maestro" abre el selector de
   archivos (`.xlsx`, `.xlsm`).
2. El sistema lee la hoja (prefiere una hoja llamada `pmp20XX`/`pmp_20XX`; si no,
   la primera), detecta la fila de encabezados (debe contener columnas de
   Familia, Equipo/Nombre y Serie), e indexa las columnas conocidas.
3. Cada fila se convierte en un equipo y se cruza con el inventario actual por
   **clave de match** (ver R20): serie primero, inventario después.
4. Resultado del cruce: equipos **nuevos** (no existían), equipos **ausentes**
   (estaban y no vienen en el archivo), equipos con **cambios** (datos planos o
   grilla distintos).
5. Toast de resumen: "Hoja "{nombre}": {N} nuevos · {N} actualizados · {N}
   preservados."
6. Si hay diferencias, se abre el modal "Diferencias detectadas en el maestro"
   (ver 4.10.4). Por cada diferencia el usuario puede: ignorarla (la decisión se
   persiste y no vuelve a aparecer), crear un pendiente individual, o dejarla
   pasar. También puede crear un pendiente consolidado de tipo
   `diferencias-maestro` que luego se revisa desde Pendientes.

Detalle importante: al actualizar un equipo desde el maestro, la grilla se
fusiona de forma que un marcador `X` entrante **no pisa** un `R`, `RA` o `PM`
existente (ver R19). El historial, los ciclos, los eventos y los pendientes del
equipo nunca se tocan al reimportar.

### 5.6. Asignación mensual

1. **Exportar plantilla.** Desde Entregas, "Exportar plantilla" genera un Excel
   con la hoja "Asignación" (los equipos programados del mes, 13 columnas) y la
   hoja "Responsables_oficiales" (la lista oficial de técnicos). La columna
   Responsable tiene una validación de lista desplegable bloqueada apuntando a
   esa segunda hoja, con el título de aviso "Asignar responsable", el mensaje
   "Elegí un técnico de la lista desplegable.", y, ante un valor inválido, el
   error "Responsable no válido" con el texto "Elegí un técnico de la lista
   oficial." El archivo se llama `Plantilla_Asignacion_{mes}_{año}.xlsx`. Solo se
   incluyen equipos con marcador X/R/PM/RA en el mes, que no sean slot ni estén
   de baja. Ver R33.
2. La plantilla se reparte y se completa con un responsable por equipo.
3. **Importar asignación.** "Importar asignación" carga el Excel completado. El
   sistema detecta el período del nombre del archivo (o lo pide), cruza cada
   fila por serie/inventario, y guarda la asignación del período. Las filas que
   no matchean quedan registradas como "sin match".
4. La vista Entregas pasa a mostrar los equipos agrupados por el responsable de
   ese período.

### 5.7. Arranque diario

Al cargar el sistema:

1. Se ejecutan las migraciones (legacy, pendientes v33, ciclos v34 — ver 11.3).
2. Si el usuario nunca se identificó, se abre el modal "¿Quién sos?".
3. Si ya está identificado y aún no se mostró hoy, se abre la bienvenida diaria.
4. Se ejecuta `revisarEquiposVencidos`: por cada equipo con más de 30 días en
   estado crítico se crea (si no existe ya) un pendiente de tipo
   `equipo-vencido-30d` (ver R17).
5. Se actualizan los badges de Pendientes en la barra lateral.

---

## 6. Reglas de negocio

Las reglas se agrupan por área. Cuando una regla involucra un mensaje literal o
una lista, la fuente completa está en la sección 7.

### Estados de equipo y transiciones

- **R1 — Estados de equipo.** Un equipo tiene exactamente uno de siete estados:
  `Operativo`, `NoOperativo`, `ServicioTecnico`, `Recepcionado`,
  `FueraDeServicio`, `DeBaja`, `Slot`. Lista completa con etiquetas en 7.3.
  Cada cambio de estado registra la fecha en `estadoDesde`.
- **R2 — MP con resultado SI.** El equipo queda en el estado final elegido en el
  modal (Operativo, No operativo o Fuera de servicio). `estadoDesde` toma la
  fecha del evento.
- **R3 — MP con resultado FS.** El equipo queda en `FueraDeServicio`.
- **R4 — MP con resultado BAJA.** El equipo queda en `DeBaja`. El modal exige
  elegir un tipo de baja (uno de los cinco de 7.7).
- **R5 — MP con resultado C2.** No cambia el estado al registrar la MP; el
  cambio a `ServicioTecnico` ocurre en la vinculación C2 (ver 5.2).
- **R6 — MP con resultado C3.** No cambia el estado al registrar la MP; el
  cambio a `NoOperativo` ocurre en la vinculación C3.
- **R7 — MP con resultado SI y estado final No operativo.** Se dispara la
  vinculación "MP con estado No Operativo" para no perder la trazabilidad.
- **R8 — Resultados NO, C1, C4–C8.** No cambian el estado del equipo.
- **R25 — Estados no operativos / críticos.** Los estados `NoOperativo`,
  `ServicioTecnico` y `Recepcionado` se consideran "no operativos" o "críticos"
  (constante `ESTADOS_NO_OPERATIVOS`). Las alertas de tiempo y varios filtros
  operan sobre este conjunto.
- **R26 — Restricciones para slots y equipos de baja.** Para un equipo slot o de
  baja, los botones "+ Solicitud", "+ Envío ST", "+ Recepción" y "+ Reparación"
  de la ficha están deshabilitados. Los equipos de baja y los slots se excluyen
  de la plantilla de asignación, de la vista PMP anual y del informe por
  servicio.

### Causales y alertas

- **R8b — Grupos de causales.** Las ocho causales se reparten en Grupo A (C1, C5,
  C6, C7, C8) y Grupo B (C2, C3, C4). Lista completa con textos en 7.4.
- **R9 — Alerta de causal Grupo A no resuelta.** Si la última causal de Grupo A
  de un equipo lleva más de **30 días** (constante `CAUSAL_GRUPO_A_DIAS`) sin un
  registro SI posterior, la ficha muestra un banner ámbar: "Causal {resultado}
  sin resolver hace {días} días — corresponde Anexo 4 (retiro por seguridad)."
- **R10 — Alerta de MP sin vincular.** La ficha muestra un banner ámbar con un
  botón "Vincular ahora" para una MP de menos de 60 días que no esté vinculada a
  un ciclo (`correctivoUuid` vacío), cuando: el resultado es C2 o C3 (basta con
  que no tenga ciclo vinculado), o el resultado es SI con estado final No
  Operativo y además la MP está marcada como "sin vincular".
- **R11 — Alerta de equipo mucho tiempo en estado crítico.** Si un equipo lleva
  más de 30 días en un estado no operativo, la ficha muestra un banner rojo:
  "Equipo lleva {días} días en estado {estado}. Revisar avance del ciclo."

### Registro de MP

- **R12 — Ejecutor obligatorio.** Toda MP exige un ejecutor de la lista oficial
  del SEC. Si falta: "Elegí un ejecutor de la lista oficial del SEC."
- **R13 — Motivo de cambio de ejecutor.** Al editar una MP existente, si se
  cambia el ejecutor es obligatorio indicar el motivo del cambio. Si falta:
  "Indicá el motivo del cambio de ejecutor."
- **R14 — Mes computable.** El mes se autodetecta de la fecha del evento, pero el
  usuario puede sobrescribirlo. Debe estar entre 1 y 12.
- **R15 — Registro retroactivo.** La fecha del evento admite fechas pasadas. En
  la solicitud de trabajo y los eventos del ciclo, la fecha no puede ser futura
  (los selectores tienen `max` = hoy).

### Ciclo correctivo

- **R16 — Folio SIGEM obligatorio en la solicitud.** Crear una solicitud de
  trabajo exige el folio SIGEM. Si falta: "El folio SIGEM es obligatorio."
- **R17 — Responsable obligatorio en todo evento de ciclo.** Solicitud, envío,
  recepción y reparación exigen un responsable de la lista oficial. Si falta:
  "Elegí un responsable de la lista oficial."
- **R18 — Datos obligatorios del envío.** El envío exige número de envío y
  empresa ST. Si faltan: "El número de envío es obligatorio." / "La empresa de
  servicio técnico es obligatoria."
- **R19 — Transiciones del ciclo.** Solicitud → equipo No Operativo. Envío →
  equipo En Servicio Técnico. Recepción → equipo Recepcionado. Reparación →
  ciclo cerrado y equipo Operativo.
- **R20 — Pendiente automático de la solicitud.** Al crear una solicitud se crea
  un pendiente `ciclo-correctivo` "Avanzar ciclo correctivo del equipo {nombre}
  (folio {folio})", asignado al responsable de la solicitud, con vencimiento a 5
  días hábiles.
- **R21 — Pendiente automático de la recepción.** Al registrar una recepción se
  crea un pendiente `reparacion-pendiente` "Reparación pendiente para equipo
  {nombre} recepcionado el {fecha}", asignado al responsable de la recepción,
  con vencimiento a 5 días hábiles.
- **R22 — Cierre automático de pendientes al reparar.** Al registrar la
  reparación, todos los pendientes no cerrados cuyo `meta.cicloUuid` apunta a ese
  ciclo se cierran automáticamente con la nota "Cerrado automáticamente: ciclo
  correctivo finalizado."
- **R23 — Tiempo total del ciclo.** Al cerrar el ciclo se calcula
  `tiempoTotalDias` como la diferencia, en días con un decimal, entre la fecha de
  reparación y la fecha del primer evento del ciclo (no puede ser negativo).
- **R24 — No se puede agregar a un ciclo cerrado.** Agregar un envío o una
  recepción a un ciclo cerrado produce error ("No se puede agregar envío a un
  ciclo cerrado." / "Ciclo cerrado.").

### Pendientes y triggers automáticos

- **R30 — Estados de pendiente.** Un pendiente tiene uno de cuatro estados:
  `Abierto`, `EnCurso`, `Esperando`, `Cerrado`. Etiquetas en 7.10.
- **R31 — Pendiente automático por equipo vencido.** Al arrancar el sistema, por
  cada equipo con más de 30 días en estado crítico se crea (si no existe ya, con
  deduplicación por `equipoUuid` + `estadoDesde`) un pendiente
  `equipo-vencido-30d` "Equipo {nombre} lleva {días} días en estado {estado}.
  Revisar avance.", con vencimiento a 5 días hábiles.
- **R32 — Badges de la barra lateral.** El ítem "Pendientes" muestra un badge
  azul con el total de pendientes abiertos y un badge rojo con los pendientes
  vencidos asignados al usuario actual.
- **R34 — Pendiente consolidado de diferencias.** Tras importar el maestro con
  diferencias, se puede crear un pendiente `diferencias-maestro` con vencimiento
  a 2 días hábiles. También se pueden crear pendientes individuales
  `diferencia-item` con vencimiento a 3 días hábiles.

### Importación y datos del maestro

- **R20b — Clave de match.** Dos registros son el mismo equipo si comparten
  serie (normalizada y distinta de "n/a"); si no hay serie válida, si comparten
  inventario.
- **R19b — Fusión de grilla.** Al actualizar un equipo desde el maestro, un
  marcador `X` entrante no reemplaza un `R`, `RA` o `PM` existente; cualquier
  otro marcador entrante sí reemplaza.
- **R35 — Campos seguidos en el diff.** El diff sigue 17 campos del equipo (lista
  en 7.12). El campo `responsableMaster` **no** se sigue en el diff.
- **R24b — El responsable del maestro es referencial.** El campo "Responsable"
  del Excel maestro (`responsableMaster`) se guarda pero **no** es la fuente de
  verdad del responsable. La fuente de verdad es la asignación mensual del
  período. La ficha lo etiqueta "Responsable (maestro, referencial)".
- **R36 — Equipos ausentes que están de baja.** Un equipo que estaba cargado y no
  aparece en el maestro nuevo se conserva; se reporta como "ausente" salvo que ya
  estuviera De baja (en ese caso la ausencia es esperada y no se reporta).
- **R37 — Diferencias ignoradas persistentes.** Cuando el usuario ignora una
  diferencia, la decisión se persiste por ítem; esa diferencia no vuelve a
  aparecer en futuras importaciones mientras la decisión no se revierta.

### Asignación mensual

- **R23b — Match de la asignación.** Cada fila del archivo de asignación se cruza
  con el inventario por serie o inventario normalizados. Las filas sin match se
  registran en `__meta.sinMatch`.
- **R38 — Agrupación por técnico.** En Entregas, si el período tiene archivo de
  asignación, los equipos activos (no slot, no de baja) se agrupan por el
  responsable de ese período; los equipos sin entrada quedan en "(sin asignar)".
  Si no hay archivo, todos los equipos activos quedan en "(sin asignar)".
- **R33 — Contenido de la plantilla de asignación.** La plantilla solo incluye
  equipos con marcador X/R/PM/RA en el mes, que no sean slot ni estén de baja. Si
  no hay equipos así: "No hay equipos con MP programada (X/R/PM/RA) en {período}.
  Revisá la grilla anual antes de exportar."

### Cálculos y fórmulas

- **R18b — Cumplimiento mensual (PMP anual y Entregas).** Ver fórmula exacta en
  7.14. Numerador: equipos programados con marcador `X` o `R` en el mes que
  tienen al menos un registro de historial con `mes` = mes y `resultado` = `SI`.
  Denominador: equipos programados con marcador `X` o `R` en el mes. Los
  marcadores `PM` y `RA` **no** cuentan como programados. Los slots y los equipos
  de baja se excluyen.
- **R29 — Días hábiles.** Los vencimientos de pendientes se calculan sumando días
  hábiles (de lunes a viernes) a la fecha de partida.
- **R39 — Días en estado / tiempos.** "Días en estado actual" es la diferencia
  entre ahora y `estadoDesde`, en días con un decimal. "Tiempo en estado" suma
  todos los tramos en que el equipo estuvo en ese estado, reconstruidos de los
  eventos de tipo ESTADO.

### Migraciones

- **R27 — Migración de datos.** Al arrancar, el sistema migra: datos del sistema
  anterior (claves `localStorage` legacy), pendientes al esquema vigente, y
  ciclos correctivos al modelo v34. Detalle en 11.3.

---

## 7. Datos y persistencia

### 7.1. Técnicos oficiales

El sistema tiene **dos** listas de técnicos que conviene no confundir:

**(a) Constante `TECNICOS_OFICIALES`** — lista cerrada de **11 nombres**, en
orden institucional (no alfabético). Es la que llena todos los selectores de
técnico bloqueados (campos "responsable" y "ejecutor") y la hoja
"Responsables_oficiales" de la plantilla de asignación. Lista completa, en su
orden de definición en el código:

1. Ricardo Matus Aroca
2. Ignacio Berner Bergara
3. Matías Soazo Garrido
4. Daniel Díaz Neira
5. Tito Millapán Riquelme
6. Carlos Bahamondes Seguel
7. Cristián Beltrán Oviedo
8. Cristina Rozas Urrutia
9. Macarena Toledo
10. Marco Ulloa
11. Personal externo

**(b) `STATE.tecnicosOficiales`** — lista gestionada por el usuario desde
Configuración. Arranca vacía. Se combina con los responsables de las asignaciones
mensuales y con los ejecutores históricos para sugerir nombres en plantillas y
filtros. No es la lista que llena los selectores bloqueados (esa es la constante
(a)). Ver nota en 11.4.

### 7.2. Persistencia: dónde y bajo qué claves

Todos los datos viven en el `localStorage` del navegador. No hay servidor ni base
de datos. Las claves con datos del negocio usan el prefijo `pmp.v3.`:

| Clave | Contenido |
|-------|-----------|
| `pmp.v3.equipos` | Arreglo de equipos. |
| `pmp.v3.pendientes` | Arreglo de pendientes. |
| `pmp.v3.asignaciones` | Asignaciones por período. |
| `pmp.v3.contactos` | Contactos por servicio. |
| `pmp.v3.session` | Datos de sesión (maestro cargado, fecha de carga, hoja). |
| `pmp.v3.meta` | Metadatos (versión de esquema, migración). |
| `pmp.v3.tecnicosOficiales` | Lista de técnicos gestionada por el usuario. |
| `pmp.v3.diffIgnorados` | Decisiones de "ignorar" diferencias del maestro. |

Claves de preferencias de interfaz:

| Clave | Contenido |
|-------|-----------|
| `pmp.v3.ui.theme` | Tema: `dark` o `light`. |
| `pmp.v3.usuario` | Nombre del usuario identificado. |
| `pmp.v3.ultimaApertura` | Fecha (AAAA-MM-DD) de la última apertura, para la bienvenida diaria. |
| `pmp.v3.ui.inventario.showSlots` | `1`/`0` — mostrar slots en Inventario. |
| `pmp.v3.ui.inventario.columnas` | Columnas visibles del Inventario (JSON). |
| `pmp.v3.ui.sidebar.collapsed` | `1`/`0` — barra lateral compactada. |

Claves del **sistema anterior** (legacy), que el sistema lee una sola vez para
migrar y luego no vuelve a usar: `pmp_equipos`, `pmp_pendientes`,
`pmp_asignaciones`, `pmp_contactos`, `pmp_sesion`.

El backup (función "Descargar backup") exporta un JSON con `appVersion`,
`schemaVersion`, `exportedAt`, `equipos`, `pendientes`, `asignaciones`,
`contactos` y `session`. El archivo se llama `pmp_backup_{timestamp}.json`.

### 7.3. Estados de equipo (lista completa)

Constante `ESTADOS` — 7 estados, con su etiqueta visible (`ESTADO_LABEL`) y el
color de su pill (`ESTADO_PILL`):

| Clave interna | Etiqueta visible | Color de pill |
|---------------|----------------------|---------------|
| `Operativo` | Operativo | success (verde) |
| `NoOperativo` | No operativo | danger (rojo) |
| `ServicioTecnico` | En servicio técnico | warning (ámbar) |
| `Recepcionado` | Equipo Recepcionado | info (azul) |
| `FueraDeServicio` | Fuera de servicio | muted (gris) |
| `DeBaja` | De baja | muted (gris) |
| `Slot` | Slot disponible | muted (gris) |

### 7.4. Causales (lista completa con textos institucionales)

Constante `CAUSALES` — 8 causales, cada una con su grupo y su texto institucional
literal:

| Código | Grupo | Texto institucional |
|--------|-------|---------------------|
| C1 | A | Imposibilidad de desocupar equipo del paciente por indicación clínica. |
| C2 | B | Equipo se encuentra en servicio técnico. |
| C3 | B | Equipo no operativo a la espera de repuestos o accesorios. |
| C4 | B | Equipo en préstamo a otro Hospital o Institución. |
| C5 | A | No disponibilidad de horas hombre del funcionario de la SEC por alta carga laboral. |
| C6 | A | No disponibilidad de horas hombre del servicio técnico externo. |
| C7 | A | No disponibilidad de funcionario de la SEC por ausencia justificada > 15 días. |
| C8 | A | Contingencia Hospitalaria (alerta sanitaria, accidentes, traslados). |

El umbral de días para causales de Grupo A es **30** (constante
`CAUSAL_GRUPO_A_DIAS = 30`). Ver R9.

### 7.5. Resultados de MP (lista completa)

Constante `RESULTADOS_MP` — 12 valores, en orden: `SI`, `NO`, `FS`, `BAJA`, `C1`,
`C2`, `C3`, `C4`, `C5`, `C6`, `C7`, `C8`.

Etiquetas visibles en el selector (`RESULTADO_LABEL`):

| Valor | Etiqueta visible |
|-------|------------------|
| SI | SI · ejecutada |
| NO | NO · no ejecutada |
| FS | FS · fuera de servicio |
| BAJA | BAJA · dada de baja |
| C1 | C1 · {texto de la causal C1} |
| C2 | C2 · {texto de la causal C2} |
| C3 | C3 · {texto de la causal C3} |
| C4 | C4 · {texto de la causal C4} |
| C5 | C5 · {texto de la causal C5} |
| C6 | C6 · {texto de la causal C6} |
| C7 | C7 · {texto de la causal C7} |
| C8 | C8 · {texto de la causal C8} |

(Las etiquetas C1–C8 concatenan el código con el texto institucional de 7.4.)

### 7.6. Marcadores de la grilla anual (lista completa)

Los marcadores válidos de una celda-mes de la grilla son cuatro, más la celda
vacía. La función `normalizeGrillaCell` solo acepta estos cuatro valores (de
cualquier otra cosa devuelve celda vacía):

| Marcador | Significado | Etiqueta en el editor de celda |
|----------|---------------------------|--------------------------------|
| `X` | Programada | X · programada |
| `R` | Reprogramada | R · reprogramada |
| `RA` | Reprogramación de legado | RA · reprogramación legado |
| `PM` | Puesta en marcha | PM · puesta en marcha |
| (vacío) | Sin programar | (sin programar) |

En la grilla de la ficha y en PMP anual, una MP ya ejecutada se muestra con un
"✓". Solo los marcadores `X` y `R` cuentan como "programadas" para el
cumplimiento (ver 7.14).

### 7.7. Tipos de baja (lista completa)

Constante `TIPOS_BAJA` — **5** valores, en orden: `Obsolescencia`, `Falla
irreparable`, `Robo/pérdida`, `Traslado a otro establecimiento`, `Otro`.

### 7.8. Catálogo de columnas del Inventario

Constante `INV_COLUMNAS` — **18 columnas**, en orden de definición:

| Clave | Etiqueta | Tipo |
|--------------|----------------------|--------|
| `id` | ID | número |
| `servicio` | Servicio | texto |
| `nombre` | Equipo | texto |
| `fam` | Familia | texto |
| `carpeta` | Carpeta | número |
| `inventario` | N° Inventario | texto |
| `serie` | Serie | texto |
| `marca` | Marca | texto |
| `modelo` | Modelo | texto |
| `anio` | Año | número |
| `frecuencia` | Frecuencia | texto |
| `estado` | Estado | pill |
| `diasEnEstado` | Días en estado | número |
| `enGarantia` | En garantía | bool |
| `responsable` | Responsable mes | texto |
| `ultimaMP` | Última MP | fecha |
| `ultimaGestion` | Última gestión | fecha |
| `pendientes` | Pendientes abiertos | número |

Columnas visibles por defecto (`INV_COLUMNAS_DEFAULT`), 9: `inventario`,
`servicio`, `nombre`, `fam`, `marca`, `modelo`, `estado`, `diasEnEstado`,
`responsable`.

### 7.9. Vistas rápidas del Inventario (lista completa)

Constante `invGetPresets` — **8 presets**, en orden:

| id | Etiqueta | Descripción |
|--------------|----------------------------------|----------------------------|
| `todos` | Todos activos | sin filtros · slots ocultos |
| `st_ahora` | En servicio técnico ahora | estado = Servicio técnico |
| `recep_pend` | Recepcionados pendientes | estado = Recepcionado |
| `noop` | No operativos en clínica | estado = No operativo |
| `mi_parque` | Mi parque a cargo | responsable = yo |
| `con_pend` | Con pendientes abiertos | pendientes = con |
| `sin_mp_6m` | Sin MP en >6 meses | última MP ≤ {fecha de hace 183 días} |
| `reporte` | Para reporte a jefatura | no operativos (todos) |

El preset "Mi parque a cargo" requiere que el usuario esté identificado; si no,
aparece deshabilitado con el tooltip "Identificate primero (Configuración → Mi
usuario)."

### 7.10. Estados de pendiente (lista completa)

Constante `ESTADOS_PENDIENTE` — 4 estados, con etiqueta (`ESTADO_PENDIENTE_LABEL`)
y color de pill (`ESTADO_PENDIENTE_PILL`):

| Clave | Etiqueta | Color |
|-------------|-----------|-----------------|
| `Abierto` | Abierto | info (azul) |
| `EnCurso` | En curso | warning (ámbar) |
| `Esperando` | Esperando | purple (violeta) |
| `Cerrado` | Cerrado | success (verde) |

Tipos de pendiente que el sistema usa (no es un enum cerrado en código, pero son
los valores que efectivamente se crean): `ciclo-correctivo`,
`reparacion-pendiente`, `equipo-vencido-30d`, `diferencias-maestro`,
`diferencia-item`, `solicitud-clinico`, y `general` (valor por defecto al crear
un pendiente sin tipo).

### 7.11. Frecuencias de MP (lista completa)

Constante `FRECUENCIAS` — 4 valores: `Mensual`, `Trimestral`, `Semestral`,
`Anual`. La función `normalizeFreq` mapea textos del Excel a estos cuatro valores
(por prefijo: "men…" → Mensual, "tri…/trimest…" → Trimestral, "sem…/semest…" →
Semestral, "an…/anu…" → Anual).

### 7.12. Campos seguidos en el diff del maestro

Constante `DIFF_CAMPOS` — **17 campos**: `servicio`, `unidad`, `ubicacion`,
`procedencia`, `marca`, `modelo`, `anio`, `vidaUtil`, `clasificacion`, `enu`,
`observacion`, `frecuencia`, `fam`, `famOriginal`, `carpeta`, `nombre`, `id`.

Etiquetas visibles (`DIFF_CAMPOS_LABEL`): Servicio, Unidad, Ubicación,
Procedencia, Marca, Modelo, Año, Vida útil, Clasificación, ENU / baja,
Observación, Frecuencia MP, Familia, Familia (original), Carpeta, Nombre, ID.

> El campo `responsableMaster` no figura en esta lista: se excluye a propósito
> del diff porque la fuente de verdad del responsable es la asignación mensual
> (ver R24b).

### 7.13. Detección de apertura y otros valores enumerados

**Constante `DETECCIONES_APERTURA`** — las 4 opciones del selector "Detección" de
los modales de vinculación C2 y C3, en orden: `Servicio clínico avisó`,
`Detectado en MP`, `Detectado en ronda`, `Otro`.

Otros valores enumerados implícitos del sistema:

- Estado de garantía: el campo `enGarantia` es booleano.
- `needsVinculacion`: `'C2'`, `'C3'`, `'SI_NO_OP'` o `null`.
- Tipos de eventos del timeline: `MP`, `MP-edicion`, `SOLICITUD_TRABAJO`,
  `ESTADO`, `ENVIO`, `RECEPCION`, `REPARACION`, `GRILLA`, `CAUSAL-VINCULADA`,
  `CAUSAL-PENDIENTE-CLINICO`, `MP-SI-NOOP-VINCULADA`, `CICLO-CANCEL`,
  `CICLO-REABRIR`, y tipos de eventos del modelo de ciclo anterior que
  `describeEvento` aún sabe presentar.
- `ESLABONES_LABEL` — mapa de retrocompatibilidad para eventos del modelo de
  ciclo anterior: `apertura`→"Apertura", `diagnostico`→"Diagnóstico",
  `compra`→"Compra", `garantia`→"Garantía", `envio`→"Envío",
  `recepcion`→"Recepción", `reparacion`→"Reparación".

### 7.14. Fórmula de cumplimiento mensual

Para un mes M (PMP anual y Entregas):

- **Programadas** = cantidad de equipos cuya `grilla[M]` es `X` o `R`.
  - Exclusiones: marcadores `PM` y `RA` **no** cuentan; en Entregas se cuenta
    solo sobre equipos que no son slot y no están de baja.
- **Ejecutadas (SI)** = de las programadas, las que tienen al menos un registro
  de historial con `h.mes === M` y `h.resultado === 'SI'`.
- **Causalizadas** = de las programadas, las que tienen al menos un registro de
  historial con `h.mes === M` y `h.resultado` perteneciente a las causales C1–C8.
- **Pendientes (PMP anual / Entregas)** = Programadas − Ejecutadas − Causalizadas
  (acotado a un mínimo de 0).
- **% de cumplimiento** = redondeo de (Ejecutadas / Programadas) × 100. Si no hay
  programadas, se muestra "—".

Variantes en otros lugares:
- **Dashboard:** "MP pendientes del mes" = Programadas − Ejecutadas (no resta las
  causalizadas).
- **Informe mensual por servicio:** "Pendientes" = equipos programados (X/R) que
  no tienen ningún registro de ese mes; "Ejecutadas" y "Causalizadas" en este
  informe se cuentan sobre el último registro del mes de cada equipo, no solo
  sobre los programados.

### 7.15. Mensajes institucionales y textos visibles (Inventario F)

Toasts y mensajes literales relevantes (reproducidos textualmente; las variables
van entre llaves):

**Importación del maestro:**
- "Procesando {archivo}…"
- "Hoja "{nombre}": {N} nuevos · {N} actualizados · {N} preservados."
- Error: "No se encontró fila de encabezados (Fam / Equipo / Serie)."

**Importación de asignación:**
- "Período {período}: {N}/{N} matcheados · {N} sin match."
- Error: "No se detectó fila de encabezados (Responsable + Serie/Inventario)."

**Plantilla de asignación:**
- "Plantilla descargada."
- Error: "No hay equipos con MP programada (X/R/PM/RA) en {período}. Revisá la
  grilla anual antes de exportar."

**Registro de MP y vinculación:**
- "MP registrada." / "MP actualizada."
- "Causal C3 vinculada al ciclo en curso." / "MP vinculada al ciclo en curso."
- "Causal C2 vinculada al envío existente."
- "Ciclo creado y causal C3 vinculada (folio {folio})."
- "Causal C3 registrada — equipo No Operativo sin vincular a ciclo. Aparecerá un
  aviso en la ficha hasta que vincules."
- "MP registrada — equipo No Operativo sin vincular a ciclo. Aparecerá un aviso
  en la ficha hasta que vincules."
- "Causal C2 sin vincular — el equipo no cambia de estado. Aparecerá aviso en la
  ficha."
- Error: "Elegí un ejecutor de la lista oficial del SEC."
- Error: "Indicá el motivo del cambio de ejecutor."

**Ciclo correctivo:**
- "Solicitud creada · ciclo correctivo abierto · pendiente generado (vence
  {fecha})."
- "Envío registrado · equipo en Servicio Técnico."
- "Recepción registrada · pendiente de reparación creado (vence {fecha})."
- "Reparación registrada · ciclo cerrado · equipo Operativo · {N} pendiente(s)
  cerrado(s)."
- Error: "El folio SIGEM es obligatorio."
- Error: "Elegí un responsable de la lista oficial."
- Error: "El número de envío es obligatorio."
- Error: "La empresa de servicio técnico es obligatoria."
- Error: "No se puede agregar envío a un ciclo cerrado."

**Grilla:**
- "Marca de {mes} actualizada."

**Pendientes:**
- "Pendiente creado." / "Pendiente actualizado." / "Pendiente cerrado." /
  "Pendiente reabierto."
- "Pendiente: {estado}"
- "Pendiente creado · vence {fecha}."
- "{N} pendientes creados."
- "Diferencias marcadas como ignoradas."

**Backup y datos:**
- "Backup descargado."
- "Restaurados {N} equipos."
- "Datos eliminados."
- Error: "El archivo no contiene un campo "equipos" válido."
- Error de guardado: "No se pudo guardar: {detalle}"

**Identificación y migración:**
- "Identificado como {nombre}."
- "Migrados {N} equipos · {N} pendientes desde el sistema anterior."
- "Migración v34 del ciclo correctivo: {detalle}"

**Grabación de sesión:**
- "Grabación iniciada. Aparece un indicador rojo en la sidebar."
- "Grabación detenida ({N} eventos). Archivo descargado."

**Bibliotecas:**
- Error: "No se pudo cargar SheetJS (XLSX). Verificá la conexión."
- Error: "No se pudo cargar JSZip. Verificá la conexión."

### 7.16. Modelo de datos resumido

**Equipo:** `uuid`, `id`, `fam`, `famOriginal`, `carpeta`, `inventario`,
`nombre`, `servicio`, `unidad`, `ubicacion`, `procedencia`, `marca`, `modelo`,
`serie`, `anio`, `vidaUtil`, `clasificacion`, `enu`, `observacion`, `frecuencia`,
`responsableMaster`, `enGarantia`, `garantiaHasta`, `garantiaProveedor`,
`estado`, `estadoDesde`, `esSlot`, `grilla` (objeto con claves 1..12),
`historial` (arreglo de MP), `eventos` (arreglo de eventos del timeline),
`correctivos` (arreglo de ciclos), `pendientesIds` (arreglo de ids de
pendientes).

**Registro de MP (historial):** `id`, `fecha`, `fechaEvento`, `fechaRegistro`,
`mes`, `resultado`, `ejecutor`, `obs`, `estadoFinal`, `tipoBaja`,
`correctivoUuid`, `importadoDelMaestro`, `motivoCambioEjecutor`. Campos que se
agregan según el flujo: `sinVincular`, `pendienteVinculadoId`.

**Ciclo correctivo (v34):** `uuid`, `abierto`, `enGarantia`, `solicitud`,
`envios` (arreglo), `recepciones` (arreglo), `reparacion`, `eventos`, `creado`,
`cerrado`, `cancelado`, `cerradoMotivo`, `tiempoTotalDias`, `__migradoV34`.
- `solicitud`: `fechaEvento`, `fechaRegistro`, `folioSigem`, `responsable`,
  `observaciones`.
- envío: `uuid`, `fechaEvento`, `fechaRegistro`, `numeroEnvio`, `empresaST`,
  `responsable`, `observaciones`, `recepcionUuid`, `cerrado`.
- recepción: `uuid`, `fechaEvento`, `fechaRegistro`, `guiaDespacho`,
  `responsable`, `observaciones`, `envioUuid`.
- `reparacion`: `fechaEvento`, `fechaRegistro`, `responsable`, `observaciones`.

**Pendiente:** `id`, `tipo`, `descripcion`, `equipoUuid`, `asignado`, `estado`,
`creado`, `vence`, `log` (arreglo de `{ts, nota}`), `subtareas` (arreglo de
`{id, texto, completada, ts}`), `meta`. Al cerrar se agregan `cerrado` y
`cerradoEn`.

**Asignación de un período:** objeto con una clave `__meta` (`archivo`,
`fechaCarga`, `mes`, `anio`, `total`, `matcheados`, `sinMatch`, `tecnicos`) y una
clave por `uuid` de equipo con el nombre del responsable.

**Contacto de un servicio:** `supervisor`, `encargadoEquipos`, `jefeCR` (cada uno
una persona con `nombreCompleto`, `correo`, `anexo`, `celular`) y `notas`.

---

## 8. Diseño visual y experiencia

- **Tema.** El sistema arranca en tema **oscuro**. Hay tema claro alternativo. La
  preferencia se guarda y se aplica antes del primer render para evitar
  parpadeos.
- **Tipografía.** Fuente `Inter` (cargada desde Google Fonts), con respaldo a
  fuentes de sistema. Tamaño base 13 px.
- **Iconografía.** Tabler Icons (versión 3.34.1), cargada por hoja de estilos
  desde un CDN.
- **Paleta semántica.** Colores con nombre: info (azul), success (verde),
  warning (ámbar), danger (rojo), purple (violeta). Cada uno con su variante de
  fondo. Diseñada para uso prolongado, con contraste suficiente.
- **Componentes.** Botones (variantes primario, ghost, danger, sm, icon), pills
  (etiquetas con color), tarjetas, tablas con encabezado fijo y scroll
  horizontal, KPIs clicables, modales con animación de entrada, drawer lateral,
  toasts, popovers anclados, banners.
- **Accesibilidad.** Foco visible para navegación por teclado; el foco queda
  atrapado dentro del modal activo; los modales se cierran con Esc; los ítems de
  navegación tienen `title` para tooltip (útil con la barra lateral compactada).
- **Responsividad.** Por debajo de 900 px de ancho, la barra lateral se oculta y
  la grilla anual pasa de 12 a 6 columnas.
- **Tablas.** Las celdas no envuelven texto por defecto; hay clases puntuales
  para envolver contenido largo (observaciones del historial, detalle de
  diferencias ignoradas). Las tablas anchas tienen scroll horizontal nativo.
- **Animaciones.** Aparición de modales (deslizamiento), parpadeo del indicador
  de grabación, resaltado del pendiente enfocado.

---

## 9. No negociables

Funcionalidades y reglas centrales al propósito del sistema. Sin ellas el sistema
no cumple su objetivo:

1. **Importar el maestro Excel** y detectar diferencias contra el estado actual
   sin destruir historial, ciclos ni pendientes (5.5, R19–R37).
2. **Registrar MP** con sus 12 resultados posibles y aplicar la transición de
   estado correcta (5.1, R1–R8).
3. **Ciclo correctivo completo:** solicitud → envío → recepción → reparación, con
   sus transiciones de estado y sus pendientes automáticos (5.3, R16–R24).
4. **Lista cerrada de técnicos oficiales** en todos los campos de responsable y
   ejecutor (7.1, R12, R17).
5. **Causales C1–C8** con sus textos institucionales exactos y la alerta de
   Grupo A a los 30 días (7.4, R8b, R9).
6. **Cumplimiento mensual** calculado con la fórmula exacta de 7.14 (R18b).
7. **Persistencia local** en `localStorage` y backup/restauración en JSON (7.2).
8. **Asignación mensual** por período, con plantilla Excel de lista bloqueada
   (5.6, R23b, R33, R38).
9. **Pendientes** con sus cuatro estados, sus triggers automáticos y sus badges
   (4.6, R20–R34).
10. **El responsable del maestro es referencial**, nunca fuente de verdad
    (R24b).

---

## 10. Abierto a mejoras

Aspectos del sistema actual que admiten mejora:

- **Edición de datos del equipo dentro de la aplicación.** *MoSCoW: No por
  ahora.* La pestaña Datos de la ficha es de solo lectura; la garantía y el
  proveedor no se pueden declarar desde la interfaz (ver 11.4). Solo se pueden
  cambiar reimportando el maestro o restaurando un backup.
- **Cancelar / reabrir un ciclo correctivo desde la interfaz.** *MoSCoW: No por
  ahora.* El sistema tiene la lógica para cancelar y reabrir ciclos
  (`CICLO.cancelar`, `CICLO.reabrir`), pero ninguna interfaz la invoca (ver
  11.4).
- **Vinculación C2 "crear ciclo con envío ya hecho".** *MoSCoW: No por ahora.*
  Esta opción del modal de vinculación C2 hoy no funciona (ver 11.4).
- **Calendario de pendientes.** *MoSCoW: Podría.* Útil, pero secundario frente a
  la lista.
- **Grabación de sesión.** *MoSCoW: Podría.* Herramienta de soporte/diagnóstico,
  no parte del flujo diario.
- **Sincronización entre computadores.** Hoy los datos viven en un solo
  navegador; mover datos exige backup/restauración manual.

---

## 11. Anexo técnico resumido

### 11.1. Arquitectura general

- **Un solo archivo HTML** autocontenido. Todo el CSS y el JavaScript están
  embebidos. No hay proceso de compilación.
- **Sin servidor.** Toda la lógica corre en el navegador. La persistencia es
  `localStorage`.
- **Patrón de UI.** Una función `h(tag, attrs, children)` de hiperscript
  construye el DOM. Un objeto `VIEWS` define cada vista; un `Router` cambia de
  vista. Un `bus` de eventos simple coordina cambios de estado.
- **Estado global.** Objeto `STATE` con `equipos`, `pendientes`, `asignaciones`,
  `contactos`, `session`, `meta`, `tecnicosOficiales`, `diffIgnorados`, más
  `view` y `viewParams`. Se persiste por "slices" con la función `persist`.
- **Hooks de prueba.** El objeto `window.__pmp` expone módulos y funciones para
  un harness de pruebas; en producción se ignora.

### 11.2. Relaciones de datos

- Un **equipo** tiene N registros de MP (historial), N eventos, N ciclos
  correctivos y N pendientes (referenciados por `pendientesIds`).
- Un **ciclo correctivo** tiene una solicitud, N envíos, N recepciones y una
  reparación. Cada recepción se vincula a un envío (`envioUuid`), y cada envío
  guarda su recepción (`recepcionUuid`).
- Un **registro de MP** puede vincularse a un ciclo (`correctivoUuid`) y/o a un
  pendiente (`pendienteVinculadoId`).
- Un **pendiente** puede apuntar a un equipo (`equipoUuid`) y, vía `meta`, a un
  ciclo (`meta.cicloUuid`).
- La **asignación** de un período mapea `uuid` de equipo → nombre de responsable.

### 11.3. Migraciones al arrancar

1. **`migrateFromLegacy`** — si el esquema no está inicializado, lee las claves
   `localStorage` del sistema anterior (`pmp_equipos`, etc.), normaliza los
   equipos al esquema vigente y escribe los metadatos.
2. **`migrarPendientesV33`** — normaliza pendientes: asegura `id`, `subtareas`,
   `log`, un `estado` válido, y alias de campos (`vence`/`fechaCompromiso`,
   `asignado`/`responsable`).
3. **`migrarCiclosV34`** — reemplaza el modelo de ciclo anterior
   (apertura/diagnóstico/compra/garantía/envío singular/recepción
   singular/reparación) por el modelo nuevo (`solicitud`, `envios[]`,
   `recepciones[]`, `reparacion`). Los ciclos abiertos del modelo viejo se
   descartan; los cerrados se convierten extrayendo lo posible (los datos de
   diagnóstico/compra/garantía quedan en `legacyExtra` para auditoría). Las
   referencias `correctivoUuid` huérfanas de los registros de MP se limpian. Es
   idempotente vía la marca `__migradoV34`.

### 11.4. Lógicas especiales, código presente no invocado y limitaciones

- **No hay lógica especial por familia ni por tipo de equipo.** Se buscaron
  explícitamente identificadores como `esIncubadora`, `esVentilador`,
  `esAnestesia`, `esDialisis`, `FAMILIAS_EXTERNAS`, `EQUIPOS_CRITICOS` y términos
  como "incubadora", "Ventiladores", "Anestesia", "Diálisis": **ninguno existe**
  en este archivo. El campo `fam` (familia) es un texto libre que solo se usa
  para mostrar, filtrar y agrupar; no dispara comportamiento diferenciado. La
  única "normalización de nombres" presente es la función `normalize`, que quita
  tildes y pasa a minúsculas para comparar en búsquedas y matches.
- **Dos listas de técnicos.** La constante `TECNICOS_OFICIALES` (11 nombres
  fijos) es la que llena los selectores bloqueados y la plantilla de asignación.
  La lista editable `STATE.tecnicosOficiales` (gestionada en Configuración)
  arranca vacía y solo alimenta sugerencias auxiliares. Son entidades distintas.
- **Edición de equipo / garantía no implementada.** La pestaña Garantía de la
  ficha dice "Podrás declarar garantía y proveedor desde la edición del equipo
  (It.3)", pero no existe ningún modal de edición de equipo. Los campos de
  garantía solo se pueblan vía importación o restauración de backup.
- **`CICLO.cancelar` y `CICLO.reabrir`** están definidas (y expuestas en
  `window.__pmp`) pero **ninguna interfaz las invoca**. Cancelar/reabrir un ciclo
  no está disponible para el usuario final.
- **Vinculación C2.** El modal `abrirModalVinculacionC2` busca ciclos con envío
  consultando la propiedad `c.envio` (singular), que no existe en el modelo de
  ciclo v34 (usa `c.envios`, arreglo). En la práctica la opción "Vincular a
  envío existente" nunca lista ciclos, y la opción "Crear ciclo con envío ya
  hecho" termina llamando a `CICLO.crear` con folio SIGEM vacío, lo que produce
  el error "CICLO.crear() del modelo viejo eliminado…". Es una limitación real
  del archivo actual; el flujo C2 conviene rehacerlo sobre el modelo v34.
- **`soonView`** es una función auxiliar para vistas "en construcción" definida
  pero nunca invocada (las nueve vistas se entregan completas). Es código
  presente no usado.
- **`describeEvento`** conserva ramas para tipos de evento del modelo de ciclo
  anterior (`CICLO-APERTURA`, `CICLO-DIAGNOSTICO`, etc.) por
  retrocompatibilidad con eventos migrados; no se generan eventos nuevos de esos
  tipos.

### 11.5. Bibliotecas externas indispensables

| Biblioteca | Versión | Uso | Origen |
|------------|---------|-----|--------|
| **SheetJS** (XLSX) | 0.20.3 | Leer y escribir archivos Excel (maestro, asignación, reportes). | `cdn.sheetjs.com` |
| **JSZip** | 3.10.1 | Parchear el XML del Excel de la plantilla de asignación (autofiltro y validación de lista). | `cdnjs.cloudflare.com` |
| **Tabler Icons** | 3.34.1 | Iconografía de toda la interfaz. | `cdnjs.cloudflare.com` |
| **Inter** (fuente) | — | Tipografía. | Google Fonts |

SheetJS y JSZip se cargan de forma diferida; las funciones que los necesitan
esperan a que estén disponibles (`ensureXLSX`, `ensureJSZip`) y, si no cargan,
muestran un error. Sin conexión a estos CDN, la importación/exportación de Excel
y los iconos no funcionan; el resto del sistema sí.

### 11.6. Impresión de anexos

Los anexos (1, 3, 4, 5) y los informes imprimibles se generan construyendo un
HTML con una hoja de estilos de impresión propia (`PRINT_CSS`, formato A4) dentro
de un `iframe` oculto, y disparando el diálogo de impresión del navegador. El
encabezado institucional dice "Hospital Dr. Hernán Henríquez Aravena" y
"Subdepartamento de Equipamiento Clínico (SEC) · Temuco".

### 11.7. Decisiones arquitectónicas deducibles

- **Sin servidor por diseño.** El sistema funciona offline salvo por los CDN de
  bibliotecas. Esto explica la persistencia en `localStorage` y la importancia
  del backup JSON.
- **El maestro Excel es la fuente del inventario, pero el sistema agrega
  trazabilidad propia** (historial, ciclos, eventos, pendientes) que el maestro
  no tiene. Por eso la reimportación fusiona datos sin destruir lo agregado.
- **El responsable real se gestiona aparte del maestro** (asignación mensual)
  porque el responsable cambia mes a mes y el maestro no es confiable para eso.
- **La lista de técnicos es cerrada** para garantizar consistencia de nombres
  entre la aplicación y la plantilla Excel (validación de lista bloqueada).
- **Migraciones idempotentes** porque los datos persisten entre cargas y el
  esquema fue evolucionando por iteraciones (R3 a R10).

### 11.8. Fórmulas exactas

- **Cumplimiento mensual:** ver 7.14.
- **% de disponibilidad (Dashboard):** redondeo de (equipos Operativo / total) ×
  100.
- **Días en estado actual:** (ahora − `estadoDesde`) / 86.400.000 ms, redondeado
  a un decimal.
- **Tiempo total del ciclo:** (fecha de reparación − fecha del primer evento del
  ciclo) / 86.400.000 ms, redondeado a un decimal, con mínimo 0.
- **Días hábiles:** se suma de a un día, contando solo lunes a viernes, hasta
  alcanzar la cantidad pedida.
- **Vencimientos de pendientes automáticos:** solicitud y recepción → +5 días
  hábiles; pendiente consolidado de diferencias → +2 días hábiles; pendientes
  individuales de diferencia → +3 días hábiles; equipo vencido 30d → +5 días
  hábiles; nuevo pendiente manual → +3 días hábiles (valor inicial del
  formulario).
- **Umbral de causal Grupo A:** 30 días exactos.
- **Alerta de equipo en estado crítico:** más de 30 días exactos.
- **Alerta de ciclo sin avance:** más de 7 días exactos desde la última
  actividad.
- **Ventana de la vista Ciclos:** abiertos siempre, más cerrados de los últimos
  60 días exactos.
- **Cerrados recientes en Pendientes:** los últimos 20.

---

*Fin del documento. Especificación funcional del sistema PMP · SEC · HHHA
Temuco, basada en el archivo `PMP_V3_R10.html`.*
