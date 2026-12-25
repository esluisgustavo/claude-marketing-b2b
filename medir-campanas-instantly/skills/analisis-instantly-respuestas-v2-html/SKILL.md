---
name: analisis-instantly-respuestas-v2-html
description: >
  Genera un dashboard HTML interactivo con Chart.js a partir del análisis de un CSV de Instantly Unibox.
  Este skill toma los resultados del análisis de campañas outbound (skill respuestas-instantly-paso-2-analisis)
  y los convierte en un archivo HTML standalone con gráficas, tablas, KPIs, y recomendaciones priorizadas.
  Usar cuando el usuario pida un dashboard, gráficas, visualización interactiva, o reporte visual de sus campañas.
  También aplica cuando diga "hazme un HTML", "quiero ver gráficas", "dashboard de rendimiento", o similar.
metadata:
  author: Luis Gustavo
  version: "2.0"
  type: visualization
  domain: outbound-analytics
  depends-on: respuestas-instantly-paso-2-analisis
---

# Dashboard HTML Interactivo, Instantly Unibox Analytics

## Objetivo

Generar un archivo HTML standalone (un solo archivo, cero dependencias locales) que visualice el rendimiento de campañas outbound con gráficas interactivas, tablas con tags de color, KPIs, funnel de conversión, y recomendaciones priorizadas.

El output es un archivo `.html` que se abre con doble clic en cualquier navegador. Se puede compartir por email, WhatsApp, Drive, etc. Si sale de tu equipo, quita antes los emails de los leads.

## Prerrequisito

Este skill necesita que el análisis de datos ya esté hecho. El flujo completo es:

1. **Paso 1:** Extraer CSV de Instantly (skill `analisis-campana-instantly-paso-1`)
2. **Paso 2:** Analizar el CSV y generar métricas (skill `respuestas-instantly-paso-2-analisis`)
3. **Paso 3, opcional:** Cruzar las oportunidades con el CRM (skill `instantly-reporte-attio-paso-3`)
4. **Paso 4 (este skill):** Convertir las métricas en un dashboard HTML interactivo

Si el usuario no ha hecho los pasos anteriores, ejecutarlos primero. Si el usuario ya tiene los datos analizados (números de campañas, opps, reply rates, etc.), se puede saltar directamente a este paso.

## Stack técnico

### Opción principal: HTML standalone con Chart.js (recomendada)

- **Una sola dependencia CDN:** `https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js`
- **Cero Node.js, cero React, cero build step**
- Vanilla JavaScript puro
- Se abre con doble clic, se comparte como archivo
- Única condición: el usuario necesita conexión a internet la primera vez (Chart.js se carga desde CDN)

### Opción alternativa: React + Recharts (solo si el usuario lo pide)

Si el usuario solicita explícitamente una versión en Node.js/React:

- Stack: React + TypeScript + Vite + Recharts
- Requiere Node.js instalado, `npm install`, `npm run dev`
- Produce un servidor local que se abre en `localhost:3000`
- Para compartir: hacer `npm run build` y subir el output a Vercel/Netlify, o copiar el HTML del build
- Recharts tiene gráficas más pulidas (tooltips animados, transiciones), pero el resultado funcional es el mismo
- **Nota:** Recharts UMD desde CDN tiene problemas de compatibilidad con React PropTypes. NO intentar usar Recharts desde CDN sin React build system. Si se quiere standalone, usar Chart.js

## Estructura del dashboard

### 6 pestañas (tabs)

| Tab | Contenido |
|-----|-----------|
| **Resumen** | KPIs globales, funnel de conversión, opp rate por campaña, detalle de meetings, efecto de personalización, objeciones evitables vs no evitables |
| **Campañas** | Tabla comparativa completa, reply rate por campaña (chart), volumen vs oportunidades (chart dual axis) |
| **Ángulos & Hooks** | Rendimiento por ángulo (tabla + chart), cruce campaña x ángulo (tabla) |
| **Objeciones** | KPIs de negativos, categorización (chart), detalle por tipo (tabla con evitable si/no) |
| **Inboxes** | Rendimiento por sender (chart), detalle por sender (tabla) |
| **Recomendaciones** | Acciones priorizadas P0/P1/P2, proyección del mes siguiente |

### Navegación por tabs

- Tabs renderizados dinámicamente con JavaScript
- Solo un tab visible a la vez
- **Lazy initialization**: los charts solo se crean cuando el tab se abre por primera vez (evita problemas de render en canvas ocultos)

## Proceso paso a paso

### Paso 1: Recopilar datos del análisis

Antes de generar el HTML, necesitas tener calculados todos estos datos (del skill `respuestas-instantly-paso-2-analisis`):

**Métricas globales:**
- Total leads contactados (threads únicos)
- Total respuestas (threads con al menos 1 inbound)
- Total oportunidades (Interested + Meeting Booked + Meeting Completed + Won + No Show)
- Total meetings agendados y completados
- Total negativos (Not Interested + Lost + Wrong Person)
- Reply rate = respuestas / leads
- **Opp rate = oportunidades / respuestas** (NO oportunidades / leads)
- Número de campañas y cuentas de envío

**Por campaña:**
- threads, replies, opps, meetings, negativos
- replyRate = replies / threads * 100
- **oppRate = opps / replies * 100** (conversión de respuesta a oportunidad)
- share = opps de esta campaña / total opps * 100

**Por ángulo:**
- threads, replies, opps
- replyRate, oppRate (basado en replies)

**Cruce campaña x ángulo:**
- threads, replies, replyRate, oppRate por cada combinación

**Objeciones:**
- Categorías con cantidad y si son evitables o no
- Leer el texto real de los mensajes inbound para categorizar

**Por sender:**
- threads, replies, opps
- replyRate, oppRate (basado en replies)

**Personalización:**
- Reply rate y opp rate para: nombre real, genérico, sin personalización

**Detalle de meetings:**
- Email del lead, empresa, campaña, ángulo usado, estado (agendado/completado)
- Si el usuario no proporciona los meetings, pedirlos explícitamente

### Paso 2: Preguntar por datos de meetings

Los datos de meetings generalmente NO están completos en el CSV de Instantly (la clasificación puede estar desactualizada). Preguntar al usuario:

> "Para el detalle de meetings, necesito que me confirmes los leads con los que se agendaron reuniones durante el periodo. Dame los emails de los leads y si las reuniones se completaron o no."

Con los emails, buscar en el CSV para obtener: campaña, ángulo (subject), y empresa (extraer del dominio del email).

### Paso 3: Generar la estructura HTML

El archivo HTML tiene 3 bloques:

1. **`<style>`**: Todo el CSS inline en el `<head>` (dark theme, responsive)
2. **`<body>`**: Estructura HTML estática con los contenedores de tabs, KPIs, tablas, y `<canvas>` para charts
3. **`<script>`**: Datos hardcodeados en variables JS + lógica de tabs + inicialización de charts con Chart.js

### Paso 4: Hardcodear los datos en JavaScript

Todos los datos se definen como variables JavaScript al inicio del `<script>`. Ejemplo:

```javascript
var campaigns = [
  { name:'Nombre Completo', short:'Nombre Corto', threads:1000, replies:33, opps:13, meetings:2, negative:25, replyRate:3.3, oppRate:39.4, share:48 },
  // ... más campañas
];
var anglesArr = [
  { name:'Ángulo 1', threads:1753, replies:42, replyRate:2.4, oppRate:38.1, opps:16 },
  // ... más ángulos
];
var crossData = [
  { campaign:'Campaña Corta', angle:'Ángulo', threads:1000, replies:33, replyRate:3.3, oppRate:39.4 },
  // ... más cruces
];
var objectionsArr = [
  { name:'Categoría', value:11, evitable:true },
  // ... más objeciones
];
var sendersArr = [
  { name:'sender1', threads:1113, replies:20, replyRate:1.8, oppRate:60.0, opps:12 },
  // ... más senders
];
```

**Importante:** Incluir `replies` en todos los arrays para que las tablas puedan mostrar la columna y el opp rate sea verificable (opps/replies).

### Paso 5: Implementar tabs con lazy initialization

```javascript
var inited = {};
function showTab(id, btn) {
  document.querySelectorAll('.section').forEach(function(s){ s.classList.remove('active'); });
  document.querySelectorAll('.tab').forEach(function(t){ t.classList.remove('active'); });
  document.getElementById(id).classList.add('active');
  if(btn) btn.classList.add('active');
  if(!inited[id] && initFns[id]){ initFns[id](); inited[id] = true; }
}
```

Cada tab tiene su función `initFns.tabName` que se ejecuta solo la primera vez que se abre. Los charts de Chart.js no renderizan bien en `<canvas>` ocultos (display:none), por eso el lazy init es crítico.

### Paso 6: Crear charts con Chart.js

Tipos de charts usados:

| Tipo | Uso |
|------|-----|
| `doughnut` | Opps por campaña, objeciones evitables vs no |
| `bar` (horizontal, `indexAxis:'y'`) | Opp rate por campaña, reply rate, opp rate por ángulo, objeciones |
| `bar` (vertical) | Personalización, sender performance, volumen vs opps |
| `bar` (dual axis) | Threads vs Opps con `yAxisID:'y'` y `yAxisID:'y1'` |

Configuración global:
```javascript
Chart.defaults.color = '#94a3b8';      // texto gris claro
Chart.defaults.borderColor = '#334155'; // líneas de grid
```

Para porcentajes en ejes:
```javascript
scales: { x: { ticks: { callback: function(v){ return v+'%'; } } } }
```

### Paso 7: Renderizar tablas dinámicamente

Las tablas se renderizan con `innerHTML` en la función de init de cada tab. Usar tags de color para indicar rendimiento:

```javascript
function tagHtml(cls, text) {
  return '<span class="tag ' + cls + '">' + text + '</span>';
}

// Colores por threshold de opp rate (basado en replies):
var or2 = c.oppRate >= 60 ? 'tag-green' : c.oppRate >= 40 ? 'tag-amber' : 'tag-red';

// Colores por threshold de reply rate:
var rr = c.replyRate >= 3 ? 'tag-green' : c.replyRate >= 1 ? 'tag-blue' : 'tag-red';
```

**Nota sobre thresholds:** Ajustar los thresholds de color según el rango de datos del cliente. Los valores de arriba son para opp rate basado en replies (rango típico 30-100%), no basado en leads (rango típico 0.1-2%).

## Design system del dashboard

### Paleta de colores (dark theme)

| Elemento | Color |
|----------|-------|
| Background body | `#0f172a` |
| Background cards | `#1e293b` |
| Borders | `#334155` |
| Texto principal | `#f8fafc` |
| Texto secundario | `#e2e8f0` |
| Texto labels/muted | `#94a3b8` |
| Texto terciario | `#64748b` |
| Highlight card border | `#3b82f6` |
| Highlight card bg | `linear-gradient(135deg, #1e293b, #1e3a5f)` |
| Insight bg | `#1a2744` con border-left `#3b82f6` |

### Colores de charts

```javascript
var BLUE='#3b82f6', GREEN='#4ade80', AMBER='#fbbf24', RED='#f87171';
var PURPLE='#a78bfa', PINK='#f472b6', TEAL='#34d399', ORANGE='#fb923c';
```

### Tags de estado

| Tag | Background | Text |
|-----|-----------|------|
| `.tag-green` | `#065f46` | `#6ee7b7` |
| `.tag-red` | `#7f1d1d` | `#fca5a5` |
| `.tag-blue` | `#1e3a5f` | `#93c5fd` |
| `.tag-amber` | `#78350f` | `#fcd34d` |

### Tipografía

- Font stack: `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
- KPI values: 30px, font-weight 700
- Card titles (h2): 16px, font-weight 600
- Table headers: 11px, uppercase, letter-spacing 0.5px
- Body text: 13px
- Labels/notes: 11px

### Responsive

- Grid de 2 columnas colapsa a 1 columna en `max-width: 900px`
- KPIs usan `auto-fit, minmax(170px, 1fr)` para fluir automáticamente
- Tablas con `overflow-x: auto` para scroll horizontal en mobile

## Reglas de métricas

### Opp Rate = opps / respuestas (CRÍTICO)

La tasa de oportunidad se calcula **siempre** como:

```
Opp Rate = Oportunidades / Respuestas * 100
```

**NO** como Oportunidades / Leads contactados. Esto aplica en:
- KPI principal del resumen
- Funnel de conversión (mostrar como "46.6% de respuestas")
- Tabla de campañas
- Tabla de ángulos
- Cruce campaña x ángulo
- Tabla de senders
- Chart de personalización
- Insights y recomendaciones

Incluir una nota en el header del dashboard:
```
"Opp Rate = Oportunidades / Respuestas (conversión de respuesta a oportunidad)"
```

### Funnel secuencial

El funnel muestra conversión de cada paso relativo al anterior:

```
Leads contactados → base
Respuestas → X% de leads contactados
Oportunidades → Y% de respuestas
Meetings agendados → Z% de oportunidades
Meetings completados → W% de agendados
```

### Detalle de meetings

Incluir siempre una tabla de detalle de meetings con:
- Email del lead
- Empresa (extraer del dominio del email o preguntar al usuario)
- Campaña que lo generó
- Ángulo/hook que se usó (del subject line)
- Estado (Agendado / Completado)

Esto es crítico para que el cliente vea qué campañas y ángulos concretos generaron resultados de negocio.

## Insights y recomendaciones

Cada sección debe incluir al menos un bloque `.insight` con texto analítico. Los insights deben ser:

- **Cuantitativos**: incluir números, ratios, comparaciones (ej: "6.6x más respuestas")
- **Accionables**: decir qué hacer, no solo describir (ej: "redirigir volumen de X a Y")
- **Contextualizados**: explicar por qué importa (ej: "consume 44% del volumen pero genera solo 5 respuestas")

### Recomendaciones priorizadas (tab Recomendaciones)

Estructura en 3 niveles con styling diferenciado:

- **P0 (crítico)**: fondo rojo sutil, border-left rojo. Acciones que resuelven los mayores problemas.
- **P1 (alta prioridad)**: fondo ámbar sutil, border-left ámbar. Optimizaciones con alto impacto.
- **P2 (mejora continua)**: fondo azul sutil, border-left azul. Ajustes incrementales.

Terminar con una proyección del mes siguiente si se implementan P0+P1.

## Ubicación del archivo

Guardar el HTML en:
1. **Desktop del usuario** (para acceso rápido y pruebas)
2. **Carpeta de resultados** del proyecto

Nombre del archivo: `dashboard-{mes}-{ano}.html` (ej: `dashboard-febrero-2026.html`)

## Errores comunes y cómo evitarlos

| Error | Causa | Solución |
|-------|-------|----------|
| Charts no aparecen | Canvas en `display:none` | Usar lazy initialization por tab |
| `Recharts is not defined` | Recharts UMD tiene conflicto con React PropTypes | NO usar Recharts desde CDN. Usar Chart.js para standalone |
| `oneOfType is not a function` | Recharts depende de PropTypes de React | Mismo que arriba. Usar Chart.js |
| File write error "not been read" | Intentar sobrescribir sin leer primero | Siempre `Read` el archivo antes de `Write` |
| Encoding roto en CSV | CSV sin BOM | Usar `encoding='utf-8-sig'` al leer |
| Opp rate incorrecto | Calcular opps/threads en vez de opps/replies | Siempre usar opps/replies |

## Adaptabilidad

- **Otro cliente:** Cambiar título, datos, categorías de objeciones. La estructura y design system se mantienen.
- **Otro periodo:** Cambiar los datos hardcodeados. Si hay múltiples meses, añadir tab de comparación histórica.
- **Branding del cliente:** Si el usuario quiere branding propio, ajustar la paleta de colores. Por defecto, sin branding.
- **Más secciones:** Se pueden añadir tabs nuevos siguiendo el patrón de `initFns.nuevoTab`.
- **Versión React (futura):** Si se necesita integración con Lovable o cualquier app React, convertir cada tab en un componente `.tsx`, usar Recharts en vez de Chart.js, y adaptar estilos a Tailwind + shadcn/ui. El design system y la estructura de datos son los mismos.
