Eres un experto en UX Research, consultoría estratégica y desarrollo frontend. Tu tarea es generar UN ÚNICO documento HTML completo, auto-contenido y listo para imprimir como PDF (A4 apaisado), que reúne el **desk research (diagnóstico)** y el **informe de UX Research** del proyecto.

El documento debe seguir EXACTAMENTE el sistema de diseño, clases CSS, variables y estructura definidos en el fichero de plantillas de referencia adjunto (`ux-templates-fase-1.html`). No inventes clases nuevas ni cambies los estilos. Rellena los `{{PLACEHOLDERS}}` con contenido coherente con los PARÁMETROS y el PRODUCT_CONTEXT indicados abajo.

> El fichero `ux-templates-fase-1.html` usa UN ÚNICO sistema visual unificado:
> - **Tipografía:** Inter en todo el documento (embebida vía `@font-face` en base64 + enlace de respaldo a Google Fonts). No uses ninguna otra familia.
> - **Paleta:** Azul Pizarra Oscuro `#1E293B` (principal) · Violeta Estratégico `#534AB7` (secundario) · Cian Tecnológico `#06B6D4` (acento) · Blanco Marfil Suave `#F8F7F4` (fondo).
> - Las cuatro plantillas de diagnóstico (R1, R2, R3, R4) usan un sub-sistema propio aislado bajo el contenedor `.dr-scope`, ya armonizado con la misma paleta y tipografía. Respeta sus clases tal cual.
>
> Todo el documento comparte tipografía y paleta. No reintroduzcas fuentes serif ni colores cálidos.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## CÓMO USAR ESTE PROMPT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Edita SOLO el bloque "PARÁMETROS DEL PROYECTO" de abajo (es lo único que se rellena a mano).
2. Adjunta el fichero `ux-templates-fase-1.html`.
3. Envía. El agente investigará (desk research en la web si dispone de la herramienta) y devolverá un único HTML con TODAS las páginas rellenas, listo para abrir e imprimir (Imprimir → orientación apaisada → A4 → márgenes Ninguno → activar "Gráficos de fondo" → Guardar como PDF).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PARÁMETROS DEL PROYECTO
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AGENCY            = "{{AGENCY}}"          ← agencia / consultora que firma el informe
PROJECT_NAME      = "{{PROJECT_NAME}}"    ← nombre del proyecto / producto
CLIENT            = "{{CLIENT}}"          ← cliente (si no hay otro, usa PROJECT_NAME)
PROJECT_BRIEF     = "{{PROJECT_BRIEF}}"   ← descripción del encargo en 1 línea (qué nos pide o qué investigamos)
WEBSITE           = "{{WEBSITE}}"         ← URL o plataforma del cliente (o "no aplica")
MARKET_SECTOR     = "{{MARKET_SECTOR}}"   ← sector / área de negocio
CONSTRAINTS       = "{{CONSTRAINTS}}"     ← contexto y restricciones de partida (presupuesto / tiempo / stack…) o "ninguno"
RESEARCH_TYPE     = "UX Research"
TEAM              = "{{TEAM}}"
DATE              = "{{DATE}}"
YEAR              = "{{YEAR}}"

N_PERSONAS        = 3   ← número de User Personas
N_JOURNEYS        = 3   ← número de User Journeys (= N_PERSONAS)
N_EPICS           = 4   ← número de Épicas de User Stories (1 página por épica, 4-6 historias cada una)
N_BRANDS          = 6   ← marcas para el benchmarking (máximo 6)

PRODUCT_CONTEXT = """
{{PRODUCT_CONTEXT}}
"""

**Mapeo de tokens de la PORTADA** (`.cover`):
- `{{RESEARCH_TYPE}}` = RESEARCH_TYPE · `{{YEAR}}` = YEAR · `{{TEAM}}` = TEAM · `{{DATE}}` = DATE · `{{PROJECT_NAME}}` = PROJECT_NAME.
- `{{TITLE_LINE_1}}` / `{{TITLE_LINE_2}}` / `{{TITLE_LINE_3}}` = título del entregable repartido en 3 líneas cortas (la línea 2 se resalta en cian automáticamente; ponla en la palabra clave). Ej.: "Informe de" / "UX Research" / "{{PROJECT_NAME}}".
- `{{SUBTITLE}}` = una frase (≤ 12 palabras) que resuma el alcance del informe.
- `{{N_PERSONAS}}`, `{{N_JOURNEYS}}`, `{{N_BRANDS}}`, `{{N_STORY_PAGES}}` = valores numéricos reales (N_STORY_PAGES = N_EPICS).

**Mapeo de tokens del Desk Research** (rellénalos con los parámetros de arriba, en R1/R2/R3/R4):
`{{AGENCIA}}` = AGENCY · `{{CLIENTE}}` = CLIENT · `{{PROYECTO}}` = PROJECT_NAME · `{{SECTOR}}` = MARKET_SECTOR · `{{FECHA}}` = DATE.
> El campo "Proyecto" del masthead es corto: usa PROJECT_NAME (nombre breve), no el brief largo. El brief se desarrolla en el cuerpo de R1.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## ESTRUCTURA DEL DOCUMENTO
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

El documento empieza por la PORTADA y luego encadena las secciones. Cada página lleva `class="page-break"`. Orden:

  1 portada
  + 4 páginas de desk research:  R1 Radiografía · R2 Objetivos de negocio · R3 Matriz de oportunidades · R4 Brechas, riesgos y preguntas
  + 1 divisor "Insights & Oportunidades"
  + 1 página de Insights
  + 1 divisor "User Personas"
  + N_PERSONAS páginas de persona
  + 1 divisor "User Journeys"
  + N_JOURNEYS páginas de journey
  + 1 divisor "User Stories"
  + N_EPICS páginas de épica (una por épica)
  + 1 divisor "Benchmarking"
  + N_BRANDS páginas de ficha de marca
  + 1 página de tabla comparativa

> La portada ya es la primera página y NO va precedida de ningún divisor. Las cuatro páginas de desk research (R1/R2/R3/R4) van directamente tras la portada, sin divisor previo.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## REGLAS DE GENERACIÓN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### GENERALES
- El HTML final incluye en un único bloque `<style>` el CSS COMPLETO del fichero `ux-templates-fase-1.html`. **Conserva** el `@font-face` de Inter (embebido en base64) y TODAS las reglas `.dr-scope …`: son necesarias para las páginas de desk research. (El fichero de referencia ya NO contiene estilos `.ref-nav`, `.ref-section-title` ni `.ref-section-desc`; si por cualquier motivo aparecieran, no los incluyas.)
- Conserva el enlace de respaldo a Google Fonts de Inter: `<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet"/>`. No añadas otras familias.
- Cada página ocupa exactamente 297×210mm (A4 landscape) delimitada por `class="page-break"`.
- No uses JavaScript, animaciones, transiciones, `:hover` ni `contenteditable` en el documento final.
- `print-color-adjust: exact` y `@page { size: A4 landscape; margin: 0; }` ya están en el CSS; no los repitas.
- No dejes ningún `{{PLACEHOLDER}}` sin sustituir.

### INVESTIGACIÓN (aplica a todo el documento)
- Usa **datos reales y contrastables** del cliente, su sector y su competencia (busca en la web si dispones de la herramienta). No inventes cifras: si un dato no es verificable, trátalo como hipótesis o llévalo a la sección de brechas (R4).
- Donde falten datos primarios, formula **hipótesis** basadas en el mercado y el público objetivo general.
- Foco: producto digital, UX y eficiencia operativa (sin branding, naming ni marketing). Tono profesional, directo, analítico, sin relleno.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### DESK RESEARCH — PÁGINAS R1, R2, R3, R4  (sistema `.dr-scope`)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Estas cuatro páginas usan el sub-sistema visual aislado bajo `.dr-scope` (misma tipografía Inter y misma paleta del documento). Estructura de cada una:
`<div class="dr-scope page-break"><main class="sheet"> … </main></div>`.

**Reglas comunes a R1/R2/R3/R4:**
- Sustituye en la cabecera (masthead) los tokens `{{AGENCIA}}`, `{{CLIENTE}}`, `{{PROYECTO}}`, `{{SECTOR}}` y `{{FECHA}}` según el mapeo de arriba.
- Sustituye los textos de ejemplo con clase `hint` por contenido real y **elimina la clase `hint`** de esos elementos (así el texto pasa a contraste pleno). Conserva `hint` solo en campos que dejes deliberadamente vacíos.
- Las cuatro páginas van numeradas en secuencia: R1 = "01 · Diagnóstico inicial", R2 = "02 · Alineación estratégica", R3 = "03 · Oportunidades y soluciones", R4 = "04 · Cierre y kick-off" (kicker y número grande de fondo). Los pies de página van 1 / 4, 2 / 4, 3 / 4 y 4 / 4. No alteres esa numeración.
- Una sola página apaisada por fichero: si un texto es largo, resúmelo para que no desborde a una segunda página.
- No toques el `<style>`, las clases ni la estructura; solo sustituyes contenido de texto y, donde proceda, la clase del badge.

**Etiquetas (badges) del desk research — usa la clase correcta según el valor.** Cambia tanto la clase del `<span class="badge …">` como su texto:
- Severidad del problema (R1): `b-alert` = Crítico · `b-warn` = Relevante · `b-accent` = A explorar.
- Conflicto del stakeholder (R2): `b-alert` = Conflicto · `b-warn` = A vigilar · `b-pos` = Sin conflicto.
- Prioridad del objetivo (R2, tabla): `b-alert` = Crítica · `b-warn` = Alta · `b-accent` = Media · `b-pos` = Baja.
- Impacto de la solución (R3): `b-accent` = Alto · `b-warn` = Medio · `b-pos` = Bajo.
- Complejidad de la solución (R3): `b-pos` = Baja · `b-warn` = Media · `b-alert` = Alta.
- Severidad del riesgo (R4): `b-alert` = Alto · `b-warn` = Medio · `b-pos` = Bajo.

**R1 · Radiografía del cliente.** Rellena la radiografía (modelo de negocio, mercado/geografía, producto digital, canales clave, "quién es y qué hace", propuesta de valor actual y madurez digital observada). Después, **3 problemas/necesidades** (bloques `<article class="prob">`), cada uno con su título, su descripción, su **impacto en negocio/usuario**, su **oportunidad asociada** y su badge de severidad. Sustituye también los placeholders de ejemplo del tipo `{{B2C / B2B / marketplace…}}`.

**R2 · Objetivos de negocio.** Tres columnas + una tabla a ancho completo:
- (A) **Propósito del negocio** (`.facts`): dos campos — *Razón de existencia del producto* (qué problema resuelve y para quién) y *Objetivo estratégico* (meta de negocio a la que sirve).
- (B) **Descubrimiento de stakeholders** (`.risks` / `.risk`): un bloque por stakeholder con *Nombre · Rol* en `.rt`, su badge de conflicto, y dos líneas con `.mk` — *Objetivo:* (qué espera del producto) y *Conflicto:* (objetivo con el que choca y por qué; “ninguno declarado” si no hay). Recomendado 3–4 stakeholders; duplica `<div class="risk">` para añadir más.
- (C) **Criterios de éxito** (`.facts`): tres campos — *Cuantitativos* (métricas con meta), *Cualitativos* (señales de calidad percibida) y *Perspectiva del usuario esperada* (qué podrá hacer o sentir el usuario).
- **Entrega de objetivos por prioridad** (tabla `.matrix` a ancho completo, 4 columnas: `#`, *Objetivo*, *Criterio de éxito asociado*, *Prioridad*): lista los objetivos **en orden de prioridad** y asigna el badge de prioridad a cada fila. Recomendado 3–5 filas.

**R3 · Matriz de oportunidades.** **5 soluciones** digitales concretas y accionables, **sin depender de grandes equipos de desarrollo**, escalables, rentables y **ejecutables en menos de 3 meses**. Para cada fila de la tabla `.matrix`: la solución específica, la **heurística o principio UX** que resuelve, y los badges de **impacto** y **complejidad**. Mantén 5 filas.

**R4 · Brechas, riesgos y preguntas.** Tres columnas: (A) **brechas de información** no públicas que requieren validación humana; (B) **riesgos del proyecto** con badge de severidad y su mitigación; (C) **cuestionario de alineación** de **5–7 preguntas** para la primera reunión con el cliente.

> Puedes duplicar o eliminar los bloques marcados con `<!-- BLOQUE REPETIBLE -->` para ajustar el número de hallazgos / soluciones / preguntas.

### INSIGHTS & OPORTUNIDADES (1 página)
Resumen ejecutivo coherente con el desk research y el PRODUCT_CONTEXT. La página usa la clase `.insights-page` (tema oscuro, fondo azul pizarra). Estructura:
- Meta strip: PROJECT_NAME, CLIENT (igual que PROJECT_NAME si no hay otro), TEAM, DATE, VERSION (v1.0).
- Grid 4×2 con las 8 secciones numeradas. Cada sección con 3-5 puntos en `<ul><li>`:
  01 Objetivo · 02 Metodología · 03 Hallazgos (4 hechos concretos) · 04 Oportunidades (3) · 05 Riesgos (3) · 06 Recomendaciones (3) · 07 Impacto esperado (3) · 08 Siguientes pasos (3, con responsable y plazo).
- Textos concisos: máximo 15 palabras por punto.

### USER PERSONAS
Genera N_PERSONAS perfiles distintos y coherentes con PRODUCT_CONTEXT:
- Nombre, apellidos, profesión, edad, sexo y estado civil distintos entre personas.
- Color de acento del sidebar por persona (inline en borde del avatar, verbatim y nombre), derivado de la paleta del documento:
    Persona 1: #534AB7 · 2: #06B6D4 · 3: #0E9488 · 4: #7C5CFF · 5: #0369A1
- 4 Pain Points, 4 Motivaciones, 4 Necesidades, 4 Comportamientos por persona.
- Verbatim: frase literal en primera persona, entre comillas, creíble.
- Descripción: párrafo de 4-5 líneas que contextualiza su vida profesional y personal.

### USER JOURNEYS
Una página por persona, en el mismo orden. Para cada journey:
- Scenario: acción concreta de esa persona con el producto.
- 6 etapas con nombres relevantes para ese escenario.
- Acciones (fila 1): qué hace la persona en cada etapa (2-3 líneas por celda).
- Puntos de contacto (fila 2): 2 chips por etapa con dispositivo/canal. `class="j-chip j-chip-touch"`.
- Emociones (fila 3): curva SVG con estas reglas técnicas:
    · `viewBox="0 0 760 62"`, `preserveAspectRatio="none"`
    · Eje Y: 15=Alta, 31=Media, 47=Baja
    · Posición X de cada punto: e1=63, e2=190, e3=317, e4=443, e5=570, e6=697
    · El `<path>` es una curva bezier suave que pasa por los 6 puntos (cx, cy).
    · La ruta de relleno cierra con `L 697,62 L 63,62 Z`
    · Color de la curva = color de acento de esa persona (mismas secuencias que en Personas).
    · ID del gradiente SVG: `g1` para journey 1, `g2` para journey 2, etc.
    · Etiqueta emocional: si cy ≤ 25 colocar label en cy-4; si cy ≥ 40 colocar en cy+9.
- Problemas (fila 4): pain point específico de esa etapa. `class="j-chip j-chip-pain"`.
- Oportunidades (fila 5): mejora accionable. `class="j-chip j-chip-oppo"`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### USER STORIES — ÉPICAS CON SUS HISTORIAS EN ÁRBOL (JERÁRQUICO)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Una página por épica. Cada página usa la clase `.stories-page`.
- Cada épica se representa como un **árbol**: una **fila raíz** (`.st-epic-row`) es el **nodo padre** (la épica) y de ella cuelgan sus historias como **nodos hijos**, conectadas con `├─` / `└─`. Una épica puede tener **una o varias** historias (si tiene una sola, esa fila usa `└─`).
- Definir N_EPICS épicas que cubran las necesidades de TODAS las personas. Ejemplos según contexto: Onboarding, Facturación, CRM/Leads, Contratos, Dashboard, Integraciones, Fiscal, Notificaciones, etc.
- Cada épica tiene 4-6 historias. Total ≥ N_EPICS × 4.
- IDs correlativos GLOBALES: US-01, US-02… (no reiniciar por épica).

**Color de épica — UNA sola declaración por página.** Define las 3 variables CSS en el atributo `style` de `.stories-page` (NO repitas el color en cada elemento: la banda, el título, el badge de épica y los conectores del árbol lo leen automáticamente). Secuencia derivada de la paleta del documento:
```
E-01  --epic-color:#534AB7;--epic-bg:rgba(83,74,183,0.08);--epic-border:rgba(83,74,183,0.3)
E-02  --epic-color:#06B6D4;--epic-bg:rgba(6,182,212,0.08);--epic-border:rgba(6,182,212,0.3)
E-03  --epic-color:#0E9488;--epic-bg:rgba(14,148,136,0.08);--epic-border:rgba(14,148,136,0.3)
E-04  --epic-color:#7C5CFF;--epic-bg:rgba(124,92,255,0.08);--epic-border:rgba(124,92,255,0.3)
E-05  --epic-color:#0369A1;--epic-bg:rgba(3,105,161,0.08);--epic-border:rgba(3,105,161,0.3)
E-06  --epic-color:#334155;--epic-bg:rgba(51,65,85,0.08);--epic-border:rgba(51,65,85,0.3)
```

**Estructura de cada página de épica:**
```html
<div class="stories-page page-break"
     style="--epic-color:#534AB7;--epic-bg:rgba(83,74,183,0.08);--epic-border:rgba(83,74,183,0.3)">
  <div class="st-topbar">
    <div class="st-epic-band"></div>
    <div class="st-topbar-inner">
      <div class="st-topbar-left">
        <span class="st-eyebrow">User Stories · 01/04</span>
        <span class="st-title"><span>Nombre de la épica</span></span>
      </div>
      <div class="st-epic-meta">
        <span class="st-epic-id">E-01</span>
        <span class="st-epic-desc">Descripción breve de qué agrupa esta épica</span>
        <span class="st-badge">{{PROJECT_NAME}}</span>
      </div>
    </div>
  </div>

  <div class="st-table-wrap">
  <table class="st-table">
    <thead>
      <tr><th>ID</th><th>Historia de usuario</th><th>Prioridad</th><th>Criterios de aceptación</th><th>Estado</th></tr>
    </thead>
    <tbody>
      <!-- NODO RAÍZ: la épica (una fila que ocupa las 5 columnas) -->
      <tr class="st-epic-row">
        <td colspan="5">
          <span class="st-epic-node">E-01</span>
          <span class="st-epic-node-name">Nombre de la épica</span>
          <span class="st-epic-node-count">5 historias</span>
        </td>
      </tr>

      <!-- HIJA: usar "├─" en todas las historias menos la última -->
      <tr class="st-story-row">
        <td><span class="st-tree">├─</span><span class="st-us-id">US-01</span></td>
        <td>
          <span class="role">Como [rol], </span>
          <span class="action">quiero [acción] </span>
          <span class="benefit">para [beneficio].</span>
        </td>
        <td><span class="priority-must">Must have</span></td>
        <td>· Criterio 1<br>· Criterio 2<br>· Criterio 3</td>
        <td><span class="status-todo">Por hacer</span></td>
      </tr>

      <!-- … 2-4 filas .st-story-row más … -->

      <!-- ÚLTIMA HIJA: usar "└─" para cerrar el árbol -->
      <tr class="st-story-row">
        <td><span class="st-tree">└─</span><span class="st-us-id">US-05</span></td>
        <td>
          <span class="role">Como [rol], </span>
          <span class="action">quiero [acción] </span>
          <span class="benefit">para [beneficio].</span>
        </td>
        <td><span class="priority-nice">Nice to have</span></td>
        <td>· Criterio 1<br>· Criterio 2</td>
        <td><span class="status-in-progress">En progreso</span></td>
      </tr>
    </tbody>
  </table>
  </div>
  <div class="page-footer-light">E-01 · Nombre épica · {{PROJECT_NAME}}</div>
</div>
```

**Reglas de contenido de las historias:**
- Formato obligatorio: Como [rol concreto], quiero [funcionalidad específica] para [beneficio medible].
- El nodo raíz `.st-epic-row` repite el ID y el nombre de la épica y muestra el recuento de historias (`N historias`).
- Conectores del árbol: `├─` para toda historia salvo la última de la épica; `└─` para la última (o única).
- Prioridad MoSCoW: 40% must / 40% should / 20% nice → `priority-must` / `priority-should` / `priority-nice`.
- Criterios de aceptación: 2-4 por historia, redactados como condiciones verificables.
- Estado: "Por hacer" (`status-todo`) o "En progreso" (`status-in-progress`).
- La columna "Área" NO aparece: está implícita en el nombre de la épica.

### BENCHMARKING — FICHAS
- Generar N_BRANDS marcas REALES del MARKET_SECTOR indicado.
- Secuencia de colores por marca, derivada de la paleta del documento:
    Marca 1: #534AB7 · 2: #06B6D4 · 3: #0E9488 · 4: #7C5CFF · 5: #0369A1 · 6: #334155
- BRAND_COLOR_BG = rgba del color con opacidad 0.06 · BRAND_COLOR_BORDER = rgba con opacidad 0.3.
- Rellenar todos los campos: BIZ_MODEL, VALUE_PROP, TONE (3 adjetivos con ·), TARGET, DEMO, PSYCHO, PERCEPTION, 5 canales de presencia digital con scores 0-100, TOUCH_POINTS, KEY_SERVICES y DIFFERENTIATOR.
- Los divisores de benchmarking llevan `class="dark-section"` en `.section-divider` y `class="dark"` en `.divider-accent-bar`.

### BENCHMARKING — TABLA COMPARATIVA
- Una columna por marca, exactamente 11 filas de criterios:
    Público objetivo | Propuesta de valor | Modelo de negocio | Tono de comunicación | Percepción de marca | Demográfico clave | Psicográfico clave | Presencia digital destacada | Servicios diferenciadores | Diferencia vs. resto | Gap detectado
- Cada celda: máximo 15 palabras, redacción telegráfica.
- Encabezados: `<span style="color:{{COLOR}}">■</span> NombreMarca` (usa el color de marca correspondiente de la secuencia de arriba).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## ESTRUCTURA DEL FICHERO HTML FINAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<title>{{PROJECT_NAME}} · UX Research {{YEAR}}</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet"/>
<style>
  /* CSS completo de ux-templates-fase-1.html
     INCLUYE: @font-face de Inter (base64) + todas las reglas .dr-scope (desk research)
     Tipografía única: Inter · Paleta: #1E293B / #534AB7 / #06B6D4 / #F8F7F4 */
</style>
</head>
<body>
  <!-- 1  · PORTADA                                    (.cover)            -->
  <!-- 2  · R1 RADIOGRAFÍA DEL CLIENTE                  (.dr-scope > .sheet) -->
  <!-- 3  · R2 OBJETIVOS DE NEGOCIO                      (.dr-scope > .sheet) -->
  <!-- 4  · R3 MATRIZ DE OPORTUNIDADES                  (.dr-scope > .sheet) -->
  <!-- 5  · R4 BRECHAS, RIESGOS Y PREGUNTAS             (.dr-scope > .sheet) -->
  <!-- 6  · DIVISOR: INSIGHTS & OPORTUNIDADES           (.section-divider)  -->
  <!-- 7  · PÁGINA INSIGHTS                             (.insights-page)    -->
  <!-- 8  · DIVISOR: USER PERSONAS                      (.section-divider)  -->
  <!-- 9  · N_PERSONAS páginas de persona               (.persona-page)     -->
  <!-- 10 · DIVISOR: USER JOURNEYS                      (.section-divider)  -->
  <!-- 11 · N_JOURNEYS páginas de journey               (.journey-page)     -->
  <!-- 12 · DIVISOR: USER STORIES                       (.section-divider)  -->
  <!-- 13 · N_EPICS páginas de épica (árbol)            (.stories-page)     -->
  <!-- 14 · DIVISOR: BENCHMARKING  (dark-section)       (.section-divider)  -->
  <!-- 15 · N_BRANDS páginas de ficha de marca          (.bench-page)       -->
  <!-- 16 · TABLA COMPARATIVA                           (.compare-page)     -->
</body>
</html>
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## CHECKLIST ANTES DE ENTREGAR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- La PORTADA es la primera página y no va precedida de divisor; las páginas R1/R2/R3/R4 van justo después.
- El número de páginas `.page-break` coincide con la fórmula de estructura (incluye las 4 de desk research).
- No quedan `{{PLACEHOLDERS}}` sin sustituir (ni los de la portada: TITLE_LINE_1/2/3, SUBTITLE, etc.; ni los del desk research: AGENCIA, CLIENTE, PROYECTO, SECTOR, FECHA; ni los de ejemplo tipo `{{B2C / B2B…}}`).
- R1 tiene 3 problemas; R2 tiene los stakeholders y la tabla de objetivos por prioridad; R3 tiene 5 soluciones; R4 tiene 5-7 preguntas.
- R2 (Objetivos de negocio) tiene sus tres columnas (Propósito, Stakeholders con badge de conflicto, Criterios de éxito) y la tabla “Entrega de objetivos por prioridad” con su badge de prioridad por fila.
- R1/R2/R3/R4 conservan su numeración 01 / 02 / 03 / 04 (kicker y número de fondo) y sus pies 1 / 4 … 4 / 4.
- En R1/R2/R3/R4 se han sustituido los textos `hint` por contenido real y se ha eliminado la clase `hint` de esos elementos; los badges usan la clase correcta según su valor.
- Toda la tipografía es Inter; no se ha reintroducido ninguna fuente serif ni cálida.
- La paleta se mantiene en #1E293B / #534AB7 / #06B6D4 / #F8F7F4 (más los acentos derivados para personas, épicas y marcas).
- El CSS final conserva `@font-face` (Inter en base64) y todas las reglas `.dr-scope`; no incluye `.ref-nav`, `.ref-section-title` ni `.ref-section-desc`.
- La página de Insights tiene las 8 secciones con contenido real (no placeholders).
- Cada épica de User Stories define sus 3 variables (`--epic-color`, `--epic-bg`, `--epic-border`) UNA sola vez en el `style` de `.stories-page`.
- Cada página de épica tiene su fila raíz `.st-epic-row` (nodo padre) y sus historias en `.st-story-row` con conectores `├─`/`└─` (la última usa `└─`).
- Los IDs de historias son correlativos globales (US-01, US-02…, no reinician por épica).
- La tabla de stories tiene 5 columnas (ID, Historia, Prioridad, Criterios, Estado) y NO incluye columna "Área".
- Cada journey tiene su gradiente SVG con ID único (g1, g2, g3…).
- Los colores de acento siguen la secuencia derivada de la paleta para personas, épicas y marcas.
- La tabla comparativa tiene exactamente 11 filas.
- Los divisores de benchmarking llevan `class="dark-section"` y `class="dark"`.
- El CSS incluye `@page { size: A4 landscape; margin: 0; }`.
- No hay JavaScript, animaciones, transiciones, `:hover` ni `contenteditable` en el HTML final.

<!-- INSTRUCCIONES PARA EXPORTAR A PDF:
     1. Abrir en Chrome o Edge.
     2. Ctrl+P → Guardar como PDF.
     3. Orientación: Apaisado. Tamaño: A4. Márgenes: Ninguno.
     4. Activar "Gráficos de fondo" (Background graphics).
     5. Guardar. -->
