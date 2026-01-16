# Auditoría de tokens (variables) — Figma “Libreria-v1.0”

**Fuente**: archivo de Figma `Libreria-v1.0` (link provisto), inspeccionado vía **MCP Figma Desktop**.  
**Extracción**: nombres de `<variable>` y `<variable-set>` observados en el `get_metadata` del canvas `0:2` (“Internal Only Canvas”).  
**Nota importante**: MCP en esta sesión **no devolvió valores** de las variables (solo nombres/IDs desde metadata). Esta auditoría valida **naming** y consistencia; no valida contraste/valores/aliasado.

---

## Convención recomendada (primitivos vs semánticos)

### Reglas generales (aplican a todo token)
- **Formato**: `lowercase` + **separador `/`** (slash) entre segmentos.  
- **Sin espacios**, sin acentos (`ó`, `í`), sin caracteres especiales (`&`, `,`, `'`).  
- **Idioma**: elegir **un solo idioma** (recomendación: inglés) para evitar mezcla (`texto`, `background`, `hover`, etc.).  
- **Estados**: usar un set fijo (ej. `default`, `hover`, `active`, `focus`, `disabled`, `selected`).  
- **Evitar duplicación semántica**: no repetir el dominio dentro del mismo path (ej. `font/family/font-family-*`).

### Primitivos (qué son y cómo nombrarlos)
Los **primitivos** describen valores “atómicos” sin intención de uso: paletas, escalas y medidas.

- **Color**: `color/<palette>/<tone>`  
  - Ej.: `color/primary/500`, `color/neutral/100`.
- **Tipografía**:  
  - `font/family/<name>` (ej. `font/family/base`)  
  - `font/weight/<name>` (ej. `font/weight/regular`)  
  - `font/size/<step>` (ej. `font/size/14`)  
  - `font/line-height/<step>` (ej. `font/line-height/20`)  
  - `font/letter-spacing/<step>` (ej. `font/letter-spacing/tight`)
- **Espaciado y tamaños**:  
  - `spacing/<step>` (ej. `spacing/16`)  
  - `size/<step>` (ej. `size/48`)  
  - `radius/<step>` (ej. `radius/8`)  
  - `stroke/<step>` (ej. `stroke/1`, `stroke/1_5`)

### Semánticos (qué son y cómo nombrarlos)
Los **semánticos** expresan intención de uso (UI roles): fondo, texto, borde, iconos, feedback, etc.

- **Backgrounds**: `color/background/<role>/<state>`  
  - Ej.: `color/background/brand/primary`, `color/background/success/hover`.
- **Text**: `color/text/<role>` o `color/text/<role>/<state>`  
  - Ej.: `color/text/primary`, `color/text/alert/success`.
- **Stroke/Borders**: `color/stroke/<role>/<variant>`  
  - Ej.: `color/stroke/neutral/primary`.
- **Alerts (componente)**: `color/alerts/<intent>/<part>`  
  - Ej.: `color/alerts/success/background`, `color/alerts/error/icon`.
- **Icons**: `color/icon/<role>` o `color/icon/alert/<intent>`

---

## Hallazgos (auditoría)

### Problemas principales detectados
- **Mezcla de idiomas**: `Texto deshabilitado`, `background primario`, `white background`, `Primary 100`, etc.
- **Inconsistencia de casing y separadores**: `Azul 100` vs `azul 200`, uso de espacios, y paths con `/` mezclados con palabras sueltas.
- **Caracteres problemáticos para exportar a código**:
  - `&` en `text & background/...`
  - `,` en `stroke/1,5`
  - espacios en `color/background/information/default secondary`
- **Typos** (de alto impacto porque rompen búsquedas y consistencia):
  - `color/text/empashis` → debería ser `.../emphasis`
  - `color/background/warning/focuse` → debería ser `.../focus`
  - `tex deshabilitado` → `text disabled` (o equivalente)
- **Duplicados / colisiones**:
  - `color/background/brand/primary` aparece **duplicado** (se observó 2 veces).
  - coexistencia de `space/*` y `spacing/*` (mismo concepto, dos namespaces).
- **Naming redundante**:
  - `font/family/font-family-base` repite “font-family” dentro del path.

### Recomendación de normalización (práctica)
- Definir 2 colecciones: **`primitive`** y **`semantic`** (un solo idioma y estilo).  
- Migrar los nombres “sueltos”/en español a paths consistentes.  
- Consolidar `space/*` → `spacing/*`.  
- Estandarizar `lineHeight` → `line-height`, `letterpacing` → `letter-spacing`.

---

## Inventario de tokens (con validación de naming)

> Formato de tabla: **Actual** → **Sugerido** (si aplica).  
> **Status**:
> - **OK**: cumple convención recomendada
> - **RENOMBRAR**: requiere ajuste (typo, casing, caracteres inválidos, estructura)

### Primitivos — tipografía

| Actual | Status | Sugerido | Nota |
|---|---:|---|---|
| `font/family/font-family-base` | RENOMBRAR | `font/family/base` | Evitar redundancia en el path |
| `font/weight/regular` | OK |  |  |
| `font/weight/medium` | OK |  |  |
| `font/weight/bold` | OK |  |  |
| `font/size/12` | OK |  |  |
| `font/size/14` | OK |  |  |
| `font/size/16` | OK |  |  |
| `font/size/20` | OK |  |  |
| `font/size/24` | OK |  |  |
| `font/size/32` | OK |  |  |
| `font/size/40` | OK |  |  |
| `font/size/48` | OK |  |  |
| `font/size/56` | OK |  |  |
| `font/lineHeight/8` | RENOMBRAR | `font/line-height/8` | Normalizar casing del segmento |
| `font/lineHeight/16` | RENOMBRAR | `font/line-height/16` | Normalizar casing del segmento |
| `font/lineHeight/20` | RENOMBRAR | `font/line-height/20` | Normalizar casing del segmento |
| `font/lineHeight/24` | RENOMBRAR | `font/line-height/24` | Normalizar casing del segmento |
| `font/lineHeight/28` | RENOMBRAR | `font/line-height/28` | Normalizar casing del segmento |
| `font/lineHeight/32` | RENOMBRAR | `font/line-height/32` | Normalizar casing del segmento |
| `font/lineHeight/40` | RENOMBRAR | `font/line-height/40` | Normalizar casing del segmento |
| `font/lineHeight/48` | RENOMBRAR | `font/line-height/48` | Normalizar casing del segmento |
| `font/lineHeight/56` | RENOMBRAR | `font/line-height/56` | Normalizar casing del segmento |
| `font/letterpacing/tight` | RENOMBRAR | `font/letter-spacing/tight` | Corregir typo + normalizar |
| `font/letterpacing/normal` | RENOMBRAR | `font/letter-spacing/normal` | Corregir typo + normalizar |
| `font/letterpacing/wide` | RENOMBRAR | `font/letter-spacing/wide` | Corregir typo + normalizar |

### Primitivos — escala (size/spacing/radius/stroke)

| Actual | Status | Sugerido | Nota |
|---|---:|---|---|
| `size/4` | OK |  |  |
| `size/8` | OK |  |  |
| `size/16` | OK |  |  |
| `size/24` | OK |  |  |
| `size/32` | OK |  |  |
| `size/40` | OK |  |  |
| `size/48` | OK |  |  |
| `size/56` | OK |  |  |
| `size/64` | OK |  |  |
| `size/xs` | OK |  |  |
| `size/sm` | OK |  |  |
| `size/md` | OK |  |  |
| `size/lg` | OK |  |  |
| `size/xl` | OK |  |  |
| `size/2xl` | OK |  |  |
| `size/3xl` | OK |  |  |
| `size/4xl` | OK |  |  |
| `size/5xl` | OK |  |  |
| `spacing/4` | OK |  |  |
| `spacing/8` | OK |  |  |
| `spacing/16` | OK |  |  |
| `spacing/24` | OK |  |  |
| `spacing/32` | OK |  |  |
| `spacing/40` | OK |  |  |
| `spacing/48` | OK |  |  |
| `spacing/xs` | OK |  |  |
| `spacing/sm` | OK |  |  |
| `spacing/md` | OK |  |  |
| `spacing/lg` | OK |  |  |
| `spacing/xl` | OK |  |  |
| `spacing/2xl` | OK |  |  |
| `spacing/3xl` | OK |  |  |
| `space/4` | RENOMBRAR | `spacing/4` | Unificar namespace (`space` → `spacing`) |
| `space/8` | RENOMBRAR | `spacing/8` | Unificar namespace (`space` → `spacing`) |
| `space/16` | RENOMBRAR | `spacing/16` | Unificar namespace (`space` → `spacing`) |
| `radius/2` | OK |  |  |
| `radius/4` | OK |  |  |
| `radius/8` | OK |  |  |
| `radius/12` | OK |  |  |
| `radius/16` | OK |  |  |
| `radius/24` | OK |  |  |
| `radius/32` | OK |  |  |
| `radius/999` | OK |  |  |
| `radius/0` | OK |  |  |
| `radius/none` | OK |  |  |
| `radius/xs` | OK |  |  |
| `radius/sm` | OK |  |  |
| `radius/md` | OK |  |  |
| `radius/lg` | OK |  |  |
| `radius/xl` | OK |  |  |
| `radius/2xl` | OK |  |  |
| `radius/3xl` | OK |  |  |
| `radius/full` | OK |  |  |
| `stroke/0` | OK |  |  |
| `stroke/1` | OK |  |  |
| `stroke/2` | OK |  |  |
| `stroke/1,5` | RENOMBRAR | `stroke/1_5` | Evitar `,` (incompatible con exportaciones comunes) |
| `stroke/none` | OK |  |  |
| `stroke/xs` | OK |  |  |
| `stroke/sm` | OK |  |  |
| `stroke/md` | OK |  |  |

### Primitivos — color

| Actual | Status | Sugerido | Nota |
|---|---:|---|---|
| `color/primary/100` | OK |  |  |
| `color/primary/200` | OK |  |  |
| `color/primary/300` | OK |  |  |
| `color/primary/400` | OK |  |  |
| `color/primary/500` | OK |  |  |
| `color/secondary/100` | OK |  |  |
| `color/secondary/200` | OK |  |  |
| `color/secondary/300` | OK |  |  |
| `color/secondary/400` | OK |  |  |
| `color/positive/100` | OK |  |  |
| `color/positive/200` | OK |  |  |
| `color/positive/300` | OK |  |  |
| `color/positive/400` | OK |  |  |
| `color/positive/500` | OK |  |  |
| `color/negative/100` | OK |  |  |
| `color/negative/200` | OK |  |  |
| `color/negative/300` | OK |  |  |
| `color/negative/400` | OK |  |  |
| `color/negative/500` | OK |  |  |
| `color/critical/100` | OK |  |  |
| `color/critical/200` | OK |  |  |
| `color/critical/300` | OK |  |  |
| `color/critical/400` | OK |  |  |
| `color/critical/500` | OK |  |  |
| `color/information/100` | OK |  |  |
| `color/information/200` | OK |  |  |
| `color/information/300` | OK |  |  |
| `color/information/400` | OK |  |  |
| `color/information/500` | OK |  |  |
| `color/neutral/100` | OK |  |  |
| `color/neutral/200` | OK |  |  |
| `color/neutral/300` | OK |  |  |
| `color/neutral/400` | OK |  |  |
| `color/neutral/500` | OK |  |  |
| `color/neutral/600` | OK |  |  |
| `color/neutral/700` | OK |  |  |
| `color/neutral/800` | OK |  |  |
| `color/neutral/900` | OK |  |  |
| `grey/700` | OK |  |  |
| `color/accent/100` | OK |  |  |
| `color/accent/200` | OK |  |  |
| `color/accent/300` | OK |  |  |
| `color/shape/primary` | OK |  |  |
| `color/shape/secondary` | OK |  |  |
| `color/shape/tertiary` | OK |  |  |

### Semánticos — alerts / texto / iconos / backgrounds / strokes

| Actual | Status | Sugerido | Nota |
|---|---:|---|---|
| `color/alerts/success/background` | OK |  |  |
| `color/alerts/success/text` | OK |  |  |
| `color/alerts/success/border` | OK |  |  |
| `color/alerts/success/Color` | RENOMBRAR | `color/alerts/success/icon` | “Color” es ambiguo; normalizar a `icon` si aplica |
| `color/alerts/warning/background` | OK |  |  |
| `color/alerts/warning/text` | OK |  |  |
| `color/alerts/warning/border` | OK |  |  |
| `color/alerts/warning/icon` | OK |  |  |
| `color/alerts/error/background` | OK |  |  |
| `color/alerts/error/text` | OK |  |  |
| `color/alerts/error/border` | OK |  |  |
| `color/alerts/error/icon` | OK |  |  |
| `color/alerts/information/background` | OK |  |  |
| `color/alerts/information/text` | OK |  |  |
| `color/alerts/information/border` | OK |  |  |
| `color/alerts/information/icon` | OK |  |  |
| `color/text/primary` | OK |  |  |
| `color/text/secondary` | OK |  |  |
| `color/text/empashis` | RENOMBRAR | `color/text/emphasis` | Typo |
| `color/text/alert/success` | OK |  |  |
| `color/text/alert/warning` | OK |  |  |
| `color/text/alert/error` | OK |  |  |
| `color/text/alert/information` | OK |  |  |
| `color/icon/base` | OK |  |  |
| `color/icon/alert/success` | OK |  |  |
| `color/icon/alert/warning` | OK |  |  |
| `color/icon/alert/error` | OK |  |  |
| `color/icon/alert/information` | OK |  |  |
| `color/background/brand/primary` | RENOMBRAR | `color/background/brand/primary` | Detectado duplicado: consolidar a un solo token |
| `color/background/brand/secondary` | OK |  |  |
| `color/background/brand/backgrsuccess` | RENOMBRAR | `color/background/brand/success` | “backgrsuccess” no es legible/estándar |
| `color/background/brand/brand` | OK |  |  |
| `color/background/brand/success` | OK |  |  |
| `color/background/brand/warning` | OK |  |  |
| `color/background/brand/error` | OK |  |  |
| `color/background/brand/information` | OK |  |  |
| `color/background/neutral/primary` | OK |  |  |
| `color/background/neutral/secondary` | OK |  |  |
| `color/background/neutral/emphasis` | OK |  |  |
| `color/background/success/default` | OK |  |  |
| `color/background/success/hover` | OK |  |  |
| `color/background/success/selected` | OK |  |  |
| `color/background/success/brand` | OK |  |  |
| `color/background/success/error` | OK |  |  |
| `color/background/success/information` | OK |  |  |
| `color/background/warning/default` | OK |  |  |
| `color/background/warning/hover` | OK |  |  |
| `color/background/warning/selected` | OK |  |  |
| `color/background/warning/focuse` | RENOMBRAR | `color/background/warning/focus` | Typo |
| `color/background/warning/secondary` | OK |  |  |
| `color/background/warning/information` | OK |  |  |
| `color/background/error/default` | OK |  |  |
| `color/background/error/hover` | OK |  |  |
| `color/background/error/selected` | OK |  |  |
| `color/background/error/brand` | OK |  |  |
| `color/background/error/success` | OK |  |  |
| `color/background/error/warning` | OK |  |  |
| `color/background/error/error` | OK |  |  |
| `color/background/error/information` | OK |  |  |
| `color/background/information/default` | OK |  |  |
| `color/background/information/hover` | OK |  |  |
| `color/background/information/selected` | OK |  |  |
| `color/background/information/brand` | OK |  |  |
| `color/background/information/success` | OK |  |  |
| `color/background/information/warning` | OK |  |  |
| `color/background/information/error` | OK |  |  |
| `color/background/information/information` | OK |  |  |
| `color/background/information/default secondary` | RENOMBRAR | `color/background/information/default-secondary` | Evitar espacios; definir convención para “secondary” |
| `color/stroke/brand/primary` | OK |  |  |
| `color/stroke/brand/secondary` | OK |  |  |
| `color/stroke/brand/error` | OK |  |  |
| `color/stroke/brand/information` | OK |  |  |
| `color/stroke/neutral/primary` | OK |  |  |
| `color/stroke/neutral/secondary` | OK |  |  |
| `color/stroke/neutral/tertiary` | OK |  |  |
| `color/stroke/neutral/error` | OK |  |  |
| `color/stroke/neutral/information` | OK |  |  |
| `color/stroke/success/primary` | OK |  |  |
| `color/stroke/success/secondary` | OK |  |  |
| `color/stroke/success/error` | OK |  |  |
| `color/stroke/success/information` | OK |  |  |
| `color/stroke/warning/primary` | OK |  |  |
| `color/stroke/warning/secondary` | OK |  |  |
| `color/stroke/warning/error` | OK |  |  |
| `color/stroke/warning/information` | OK |  |  |
| `color/stroke/error/primary` | OK |  |  |
| `color/stroke/error/secondary` | OK |  |  |
| `color/stroke/error/error` | OK |  |  |
| `color/stroke/error/information` | OK |  |  |
| `color/stroke/information/primary` | OK |  |  |
| `color/stroke/information/secondary` | OK |  |  |
| `color/stroke/information/error` | OK |  |  |
| `color/stroke/information/information` | OK |  |  |

---

## Tokens fuera de convención (detectados) — sugerencias de normalización

Estos nombres se observaron como variables, pero **no cumplen** la convención (espacios, español, ambigüedad o estructura inconsistente). Se recomienda migrarlos a paths semánticos/primitivos consistentes.

> **Nota**: sin valores no es posible inferir con certeza el destino exacto; las sugerencias son de naming/estructura.

| Actual | Tipo sugerido | Sugerido | Motivo |
|---|---|---|---|
| `text & background/Texto deshabilitado` | semántico | `color/text/disabled` | `&` + español + espacios |
| `text & background/Back and text blanco` | semántico | `color/background/inverse` | `&` + mezcla idioma |
| `background deshabilitado` | semántico | `color/background/disabled` | español + espacio |
| `tex deshabilitado` | semántico | `color/text/disabled` | typo (`tex`) + español |
| `white background` | semántico | `color/background/default` | inglés suelto + espacio |
| `Primary 100` | primitivo | `color/primary/100` | estructura inconsistente |
| `Primary 200` | primitivo | `color/primary/200` | estructura inconsistente |
| `Primary 300` | primitivo | `color/primary/300` | estructura inconsistente |
| `Primary 600` | primitivo | `color/primary/600` | estructura inconsistente (y revisar si existe paleta 600) |
| `Primary default 500` | primitivo | `color/primary/500` | redundante (“default”) |
| `Secundary 200` | primitivo | `color/secondary/200` | typo (`Secundary`) |
| `Secundary 300` | primitivo | `color/secondary/300` | typo (`Secundary`) |
| `Secundary 600` | primitivo | `color/secondary/600` | typo + revisar escala |
| `Secundary default 500` | primitivo | `color/secondary/500` | typo + redundante (“default”) |
| `Opción activa` | semántico | `sidebar/option/active` | español + espacios |
| `Sidebar colapsado` | semántico | `sidebar/collapsed` | español + espacios |
| `texto soporte` | semántico | `color/text/support` | español + espacios |
| `support textos de apoyo` | semántico | `color/text/support` | redundante + mezcla |

---

## Siguientes pasos recomendados (operativos)

- **Definir oficialmente** la convención (este doc puede ser el baseline).
- **Depurar duplicados** (`color/background/brand/primary`) y consolidar escalas (`space/*` → `spacing/*`).
- **Migrar typos** con renombrado controlado (manteniendo alias temporal si el equipo exporta a code).
- **Re-ejecutar auditoría** una vez que MCP/figma exporte también **valores** para validar coherencia de escalas.


