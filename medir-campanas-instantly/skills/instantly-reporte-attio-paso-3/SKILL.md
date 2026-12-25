---
name: instantly-reporte-attio-paso-3
description: >-
  Cruza las oportunidades del análisis de Instantly (paso 2) con el CRM Attio para ver qué pasó después del primer "sí", quién avanzó a piloto, quién es cliente y quién se perdió. Usar cuando el usuario diga "cruza las oportunidades con Attio", "qué pasó después de la reunión", "valida el análisis con el CRM" o "hazme el paso 3 del análisis". Se encadena después de `respuestas-instantly-paso-2-analisis`.
---

# Cruce Opportunities Instantly × Attio, Paso 3

## Objetivo

Coger la lista de opportunities identificadas en el paso 2 (leads que respondieron con interés, agendaron meeting o completaron meeting en Instantly) y validar su estado real en Attio. La métrica que importa no es "respondió", es "llegó a piloto / cliente activo". Este paso revela si el copy está funcionando de verdad o si el cuello de botella está después (handoff, pricing, propuesta).

## Cuándo usar esta skill

- Después de ejecutar `respuestas-instantly-paso-2-analisis` o cualquier análisis de campañas Instantly que haya producido una lista de opportunities.
- Cuando el usuario diga "cruza con Attio", "valida con el CRM", "qué pasó después del meeting", "realidad del pipeline".
- Cuando exista un análisis previo de Instantly que sólo mire reply rate y haya que reconciliarlo con avance real.
- Antes de proponer una v2 de campaña, para saber qué verticales convierten *de verdad*, no solo cuáles responden.

## Datos que necesitas

1. **Lista de opportunities** con como mínimo:
   - Email del lead
   - Nombre de la empresa
   - Campaña de origen (para segmentar campaña A frente a campaña B)
   - Status Instantly (Interested / Meeting Booked / Meeting Completed / No Show / Won)

   Puede venir como:
   - Markdown del paso 2 (parsear tabla)
   - JSON estructurado (`opportunities.json` típicamente)
   - Lista pegada por el usuario

2. **Cliente y carpeta destino**: la misma carpeta del paso 2.

3. **Path al análisis previo de Instantly** (opcional pero recomendado): si existe, leerlo para hacer el comparativo "v1 (solo Instantly) vs v2 (con Attio)".

## Proceso

### Paso 1: Verificar MCP de Attio disponible

El MCP de Attio aparece con UUID. Las herramientas que necesitas:

- `mcp__<uuid>__search-records`: buscar persona por email
- `mcp__<uuid>__list-records-in-list`: listar entries de listas pipeline
- `mcp__<uuid>__list-lists`: descubrir listas relevantes
- `mcp__<uuid>__get-records-by-ids`: opcional, para enriquecer companies

Si el MCP no aparece cargado, pedirle al usuario que lo conecte o usar ToolSearch con `select:` para cargar las herramientas.

### Paso 2: Identificar listas pipeline relevantes

Llamar `list-lists` y buscar las listas de tu pipeline. Un ejemplo, cambia los nombres por los tuyos:

| Nombre | Objeto | Significa |
|---|---|---|
| `Oportunidades` | people | Pipeline de deals (con stage) |
| `Piloto de Implementación` | companies | Empresas en piloto firmado |
| `Clientes Activos` | companies | Empresas que pagan |

Las 2 listas críticas para validar conversión real son **Piloto de Implementación** y **Clientes Activos** (companies).

### Paso 3: Buscar cada opportunity en Attio

Para cada email de la lista de opps, llamar `search-records` con:
- `object: "people"`
- `query: <email>`
- `limit: 5`, por si hay duplicados

**Si hay más de 12 opps, delegar a un subagente** (general-purpose) con la lista entera + las instrucciones de qué extraer y cruzar. Si se hace en el agente principal, el contexto se quema rápido porque cada response trae historial completo. El subagente devuelve solo el resumen tabular.

Campos a extraer por persona. Los que llevan `enrollment` o `ia` son campos propios de mi Attio, así que pon los equivalentes del tuyo:

- `name`
- `email_addresses[0]`
- `company.record_id` (clave para cruzar con listas)
- `company_name_campaign` o nombre legible de empresa
- `estado_outreach_global_enrollment`: valores típicos: Replied / Meeting / Won / Lost / Ghosted / Not Qualified
- `ultimo_sentimiento_enrollment`: Oportunidad / Oportunidad Baja / No interesado / OOO / Redirección
- `ultima_fecha_de_contacto_enrollment`
- `lost_reason_ia_people` (si existe, resumir a 100 chars)
- `campaign_name`: verificar que coincide con la campaña esperada

**Importante:** El sistema de agentes que rellena `lost_reason_ia_people` y notas autogeneradas en Attio puede estar roto en momentos puntuales. Usar esos campos como pista, NO como verdad. La fuente fiable es: presencia en lista Piloto/Clientes + `estado_outreach_global_enrollment` + `ultima_fecha_de_contacto_enrollment`.

### Paso 4: Cruzar con listas Piloto y Clientes Activos

Listar entries de las 2 listas pipeline (companies). Pueden tener cientos de entries, paginar con `offset` hasta agotar (`has_more: false`). Guardar el set de `company.record_id` de cada lista.

Para cada opportunity:
- ¿Su `company.record_id` está en Piloto? → marcar `en_piloto = True` + capturar stage (`4. En Espera`, `Won`, etc.) + valor del deal
- ¿Su `company.record_id` está en Clientes Activos? → marcar `en_clientes = True`

### Paso 5: Generar la tabla post-meeting

Tabla markdown con columnas:

| # | Lead | Empresa | Campaña | Status Instantly | estado_outreach | sentimiento | en Piloto? | en Clientes? | última fecha | lost_reason resumido |

Ordenar por: primero los que están en Clientes Activos, luego Piloto, luego Meeting Completed sin avance, luego Meeting Booked, luego Interested.

### Paso 6: Calcular tasas de conversión reales

Bloque de métricas headline:

| | Campaña A | Campaña B | Total |
|---|---|---|---|
| Opportunities (Instantly) | n | n | n |
| Meetings Booked | n | n | n |
| Meetings Completed | n | n | n |
| **En Piloto en Attio** | n | n | n |
| **En Clientes Activos en Attio** | n | n | n |
| Lost / Ghosted explícito | n | n | n |
| Reply → Piloto conversión | X% | Y% | Z% |
| Meeting → Piloto conversión | X% | Y% | Z% |

El **reply → piloto** y **meeting → piloto** son los números que importan. Si meeting → piloto es <20%, el cuello de botella NO es el copy, es el handoff.

### Paso 7: Detectar patrones de vertical

Agrupar las opps por vertical (fintech, logística, HR, energía, IA conversacional, etc.) y marcar cuáles tienen tracción real vs solo replies. Output esperado:

- **Verticales que convierten** (al menos 1 piloto o clientes activos): listar
- **Verticales que sólo generan replies sin pipeline**: listar
- **Verticales con redirección interna que muere**: listar (lead deriva a otra persona y nadie del equipo derivado convierte)
- **Objeciones recurrentes** que aparecen en `lost_reason_ia_people` o sentimiento: pricing, encaje, ya tienen solución, success fee/pay-for-performance.

### Paso 8: Comparativo con análisis previo (si existe)

Si el usuario apuntó a un análisis previo de Instantly (`analisis_*.md` del paso 2), leerlo y generar una sección "Corrección al análisis V1":

- **Lo que se confirma**: conclusiones del paso 2 que el cruce Attio refuerza
- **Lo que cambia**: conclusiones que el cruce desmonta (ej: "doblar logística" se cae cuando ves que 0/6 convirtieron)
- **Lo nuevo que aparece**: insights que solo se ven con CRM (ej: pricing como killer, redirecciones que mueren, handoff roto)

Este bloque es el más valioso para el usuario porque demuestra que sin Attio el análisis estaba sesgado por inbox.

### Paso 9: Recomendaciones de acción

Bullets accionables organizados en 3 bloques:

1. **Input (generación de meetings)**: qué verticales doblar, qué copy mantener, qué quitar
2. **Pricing / oferta**: si aparecen objeciones de precio, recomendar tier de entrada / modelo de riesgo compartido / sub-paquete
3. **Handoff post-meeting**: si meeting → piloto es <20%, recomendar auditar proceso comercial interno (propuesta, follow-up, timing)

### Paso 10: Guardar entregable

Guardar en la carpeta del paso 2 con nombre claro:

```
analisis_v2_con_attio.md
```

Si ya existe un `analisis_v1_*.md` del paso 2, NO sobrescribir, generar este como `v2`. Ambos quedan en la carpeta y el v2 referencia al v1.

## Formato del output

El archivo `.md` final debe tener exactamente estas secciones, en este orden:

1. **Header** con fechas, cuenta, nota sobre fiabilidad del sistema de agentes
2. **El número que importa**: tabla con tasas de conversión reales (reply→piloto, meeting→piloto)
3. **Estado real lead a lead**: agrupado por: avanzaron / meeting completed sin avance / meeting booked sin avance / verticales con tracción
4. **Corrección al análisis V1** (si aplica): qué se confirma, qué cambia, qué aparece nuevo
5. **Plan revisado para próxima campaña**: input, pricing, handoff
6. **Diferencia con análisis V1**: tabla side-by-side de conclusiones antes/después
7. **Archivos generados**
8. **Lo que NO pude validar con Attio**: disclaimer sobre limitaciones (notas IA rotas, falta de transcripts, etc.)

## Quirks de Attio que aparecen aquí

| Quirk | Manejo |
|---|---|
| Mismo lead puede tener varios records (duplicados) | Tomar el de mayor `last_interaction` |
| `lost_reason_ia_people` puede estar desactualizado | Usar como pista, no como verdad |
| `estado_outreach_global_enrollment` se rellena por sistema agentes | Si el sistema está roto, puede no reflejar lo último, confirmar con `ultima_fecha_de_contacto_enrollment` |
| Listas pipeline tienen >100 entries | Paginar con `offset` hasta `has_more: false` |
| `search-records` por email exacto es lo más fiable | No buscar por nombre, devuelve falsos positivos |
| `historial_de_contacto_enrollment` es enorme (varios KB) | NO incluir en el output ni en el resumen, solo usar para confirmar |
| `company.record_id` es la clave para cruzar listas | Sin esto no se puede saber si está en Piloto/Clientes |

## Rate limits y performance

- Search-records es rápido pero genera responses grandes (~2-4KB cada una). Para >12 opps, **delegar a subagente general-purpose** con instrucciones de devolver solo tabla resumen.
- Listar pipeline lists con `limit=50` y paginar.
- No reintentar en serie. Si una búsqueda falla, anotar "no encontrado en Attio" y seguir.

## Compatibilidad con otras skills

Esta skill se encadena como **paso 3** del pipeline de análisis:

```
analisis-campana-instantly-paso-1  (sacar los datos crudos)
        ↓
respuestas-instantly-paso-2-analisis  (aislar opps, sacar citas)
        ↓
instantly-reporte-attio-paso-3  (ESTA, validar realidad en CRM)
        ↓
analisis-instantly-respuestas-v2-html  (opcional: dashboard en HTML)
```

El input de esta skill es el output de la skill anterior. Si el usuario salta directamente aquí, pedirle la lista de opportunities o el path al `.md` del paso 2.

## Ejemplo de invocación

```
Usuario: "Vale, ya tengo el análisis de mis 2 campañas. Cruza las opportunities con Attio para ver qué pasó realmente."

Acciones:
1. Leer el .md del paso 2 (o pedirlo si no se sabe dónde está)
2. Extraer lista de 40 emails de opportunities
3. Si son más de 12, lanzar subagente general-purpose con la lista + las instrucciones de extracción
4. Recibir tabla resumen + agregar bloque de tasas de conversión + comparativo
5. Guardar como `analisis_v2_con_attio.md` en la misma carpeta del paso 2
6. Presentar resumen ejecutivo en chat
```

## Anti-patterns

- **NO pasarle al usuario el dump entero de Attio.** Solo tabla + métricas + recomendaciones.
- **NO confiar ciegamente en `lost_reason_ia_people`**: si el sistema de agentes está roto, ese campo miente.
- **NO buscar leads por nombre.** Siempre por email exacto.
- **NO repetir el análisis de Instantly aquí.** Esto solo añade la capa CRM.
- **NO recomendar cambios de copy basados solo en el cruce Attio**: para eso está el paso 2. Aquí las recomendaciones son sobre pricing, handoff, vertical mix.

## Disclaimer final que SIEMPRE va en el output

> **Nota técnica:** El sistema de agentes que enriquece notas en Attio puede no estar al día. Este análisis se apoya en campos estructurales fiables (presencia en listas Piloto/Clientes Activos, `estado_outreach_global_enrollment`, fechas), no en notas autoescritas por IA. La última capa de señal (qué se dijo en cada meeting, intuiciones de pricing, contexto humano) solo la tiene el usuario.
