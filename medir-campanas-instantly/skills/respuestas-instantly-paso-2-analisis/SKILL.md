---
name: respuestas-instantly-paso-2-analisis
description: >
  Analiza exports de Unibox de Instantly (CSV) para generar un informe completo de rendimiento de campañas outbound.
  Usa este skill siempre que el usuario suba un CSV de Instantly/Unibox y pida análisis de campañas, rendimiento, 
  métricas, objeciones, o cualquier evaluación de outbound. También aplica cuando el usuario mencione "análisis mensual",
  "reporte de campaña", "cómo van las campañas", "análisis del Unibox", "métricas de Instantly", "rendimiento outbound",
  o simplemente suba un CSV con columnas típicas de Instantly como "Thread ID", "Cuenta de Envío", "Clasificación (i_status)".
  Incluso si el usuario no dice explícitamente "analizar", si sube un CSV de Instantly, asume que quiere este análisis.
---

# Análisis de Campañas Instantly, Unibox Export

## Objetivo

Producir un informe ejecutivo completo de rendimiento outbound a partir de un export CSV de Unibox de Instantly. El output es texto analítico con insights accionables, NO código ni dashboards (salvo que el usuario lo pida explícitamente).

## Input esperado

CSV exportado del Unibox de Instantly. Columnas típicas (los nombres pueden variar ligeramente entre exports):

| Columna | Descripción | Uso |
|---------|-------------|-----|
| `Thread ID` | ID único por conversación/lead | Unidad base de análisis |
| `Nombre Campaña` | Nombre de la campaña en Instantly | Agrupación principal |
| `Cuenta de Envío` | Email del sender | Análisis por inbox |
| `Clasificación (i_status)` | Status del lead en Instantly | Clasificación de outcomes |
| `Tipo de Email` | "Campaña (outbound)", "Enviado a mano (outbound)", "Recibido (inbound)" o "Programado" | Detectar replies |
| `Mensaje Nº` | Número de mensaje en la secuencia | Identificar step 0 y follow-ups |
| `Asunto` | Subject line del email | Extracción de ángulos |
| `De` | Remitente del mensaje | Distinguir inbound de outbound |
| `Lead Email` | Email del lead | Identificar mensajes del lead |
| `Preview` | Preview del cuerpo | Categorizar objeciones |
| `Cuerpo Completo (texto)` | Texto completo del email | Categorizar objeciones (más preciso) |

**Antes de empezar, inspecciona las columnas reales del CSV.** Los nombres pueden variar. Adapta el código a las columnas que existan. Si falta una columna crítica (Thread ID, status), notifica al usuario.

## Metodología de análisis

### Paso 0: Preparación de datos

```python
import pandas as pd
import re

df = pd.read_csv('archivo.csv', encoding='utf-8-sig')
```

Inspeccionar columnas disponibles y adaptarse. Mostrar al usuario cuántos mensajes y threads hay.

### Paso 1: Construir tabla a nivel de thread

La unidad de análisis es el **thread** (una conversación = un lead contactado). Un thread puede tener múltiples mensajes.

Para asignar el status correcto a cada thread, usar la jerarquía de prioridad de clasificaciones:

```
Won > Meeting Completed > Meeting Booked > No Show > Interested > Out of Office > Lead (sin clasificar) > Not Interested > Lost > Wrong Person > Sin clasificar
```

Agrupar por Thread ID y quedarse con el status de mayor prioridad. Esto es importante porque un mismo thread puede tener mensajes con diferentes clasificaciones (ej: primero "Lead" y luego "Interested").

```python
status_priority = {
    'Won': 11, 'Meeting Completed': 10, 'Meeting Booked': 9, 'No Show': 8.5, 'Interested': 8,
    'Out of Office': 5, 'Lead (sin clasificar)': 4,
    'Not Interested': 3, 'Lost': 2, 'Wrong Person': 1, 'Sin clasificar': 0
}
df['status_rank'] = df['Clasificación (i_status)'].map(status_priority).fillna(0)
threads = df.sort_values('status_rank', ascending=False).groupby('Thread ID').first().reset_index()
```

### Paso 2: Clasificar cada thread en categorías del funnel

```python
def classify_thread(row):
    s = row['Clasificación (i_status)']
    if s == 'Won': return 'won'
    elif s == 'Meeting Completed': return 'meeting_completed'
    elif s == 'Meeting Booked': return 'meeting_booked'
    elif s == 'No Show': return 'no_show'
    elif s == 'Interested': return 'opportunity'
    elif s in ['Not Interested', 'Lost', 'Wrong Person']: return 'negative'
    elif s == 'Out of Office': return 'out_of_office'
    elif s == 'Lead (sin clasificar)': return 'lead_unclassified'
    else: return 'sin_clasificar'
```

**Definiciones del funnel:**
- **Oportunidad** = Interested + Meeting Booked + Meeting Completed + Won + No Show (leads que mostraron interés real)
- **Meeting agendado** = Meeting Booked + Meeting Completed + Won + No Show
- **Negativo** = Not Interested + Lost + Wrong Person
- **Reply** = cualquier thread que tenga al menos un mensaje inbound del lead
- **Reply rate** = respuestas / leads contactados
- **Opp rate** = oportunidades / respuestas

Las respuestas automáticas de fuera de la oficina también llegan como mensaje recibido. Dilo en el informe si son muchas.

### Paso 3: Detectar replies reales

Un thread tiene reply si existe al menos un mensaje donde `Tipo de Email == 'Recibido (inbound)'`:

```python
thread_has_reply = df[df['Tipo de Email'] == 'Recibido (inbound)']['Thread ID'].unique()
threads['has_reply'] = threads['Thread ID'].isin(thread_has_reply)
```

### Paso 4: Extraer el ángulo del subject line

El "ángulo" es el hook/approach usado en el primer email (Mensaje Nº == 1). Se extrae del subject line limpiando prefijos como "Re:" o "Fw:".

Patrones comunes a detectar (adaptar según lo que se encuentre en los datos):

| Patrón en subject | Ángulo |
|---|---|
| "tú o", "tu o", "eres tú", "colegas" | ¿Tú o [nombre/colegas]? |
| "consulta rápida sobre [tema]" | Consulta rápida |
| "presentación de", "introducción de", "intro" | Presentación / Intro de [nombre] |
| "reunión para [tema]" | Reunión |
| "retomamos", "seguimos con" | Seguimiento |
| "redirección" | Redirección |

**Importante:** Antes de clasificar, inspecciona los subjects únicos del CSV para descubrir patrones nuevos que no estén en esta tabla. Adapta las categorías a lo que realmente exista en los datos. No fuerces categorías que no aplican.

```python
first_msg = df[df['Mensaje Nº'] == 1].set_index('Thread ID')
threads['first_subject'] = threads['Thread ID'].map(first_msg['Asunto'])
```

### Paso 5: Detectar personalización en subject

Clasificar si el subject usa un nombre real, genérico ("colegas"), o nada:

```python
def check_personalization(subject):
    if pd.isna(subject): return 'sin_subject'
    s = str(subject)
    # Detectar nombre propio después de "tú o", "Presentación de", etc.
    if re.search(r'(?:tú|tu) o [A-ZÁÉÍÓÚÑ][a-záéíóúñ]+', s): return 'nombre_real'
    if re.search(r'(?:Presentación|Introducción) de [A-ZÁÉÍÓÚÑ][a-záéíóúñ]+', s): return 'nombre_real'
    if 'colegas' in s.lower(): return 'generico_colegas'
    return 'sin_patron_nombre'
```

### Paso 6: Identificar sender group

Agrupar cuentas de envío por comercial (ej: todos los emails que contienen "ana" = Ana):

```python
# Punto de partida: lo que va antes de la @. Agrupa después las variantes de cada comercial.
threads['sender_group'] = threads['Cuenta de Envío'].str.split('@').str[0]
```

Inspeccionar los emails de envío para determinar los grupos correctos. No asumir que siempre serán los mismos comerciales.

---

## Estructura del informe

El output debe seguir este orden y cubrir todas estas secciones. Escribir en prosa analítica, no en formato de lista. Cada sección debe incluir los números clave Y un insight interpretativo.

### 1. Métricas globales

Presentar el funnel completo en una línea:
> X leads contactados → Y respuestas (Z% reply rate) → N oportunidades (M%) → P meetings (Q%) → R completados

Incluir también: número de campañas activas, cuentas de envío, y negativos.

### 2. Rendimiento por campaña

**Esta es la sección más importante.** Para cada campaña (ordenadas por volumen):

- Threads, replies (% reply rate), oportunidades (% opp rate), meetings, negativos
- Share del total de oportunidades (ej: "genera el 60% de todas las opps")
- Comparación con otras campañas (ej: "convierte 3.3x mejor que X")
- Qué ángulos usa internamente la campaña (cruce campaña × ángulo)

Identificar claramente:
- **La campaña ganadora** (mayor opp rate con volumen relevante)
- **Campañas con problemas** (alto volumen, baja conversión)
- **Campañas de nurture** (bajo volumen, alta conversión: no comparar directamente con campañas de volumen)

### 3. Rendimiento por ángulo

Para cada ángulo detectado en los subject lines:

- Threads, reply rate, opp rate, share de oportunidades totales
- En qué campañas se usa y cómo rinde en cada una (el cruce es crucial)
- Identificar ángulos muertos (volumen > 50 threads con 0 oportunidades)

**Insight clave a buscar:** Un mismo ángulo puede rendir muy diferente según la campaña/ICP. El ángulo en sí importa menos que la combinación ángulo + ICP correcto. Siempre verificar el cruce campaña × ángulo antes de concluir que un ángulo "funciona" o "no funciona".

### 4. Efecto de personalización

Comparar rendimiento entre:
- Subjects con nombre real del lead
- Subjects con genérico ("colegas", "equipo")
- Subjects sin patrón de personalización

Hacer el análisis tanto global como dentro del ángulo principal (para controlar la variable del ángulo).

### 5. Categorización de objeciones

Analizar las respuestas de los leads en threads negativos. Leer el contenido real de los mensajes inbound y categorizar:

| Categoría | Qué buscar en el texto | ¿Evitable? |
|---|---|---|
| Persona equivocada / No es su área | "no tengo nada que ver", "corresponde a", "te equivocaste", "no me corresponde" | Sí, problema de segmentación |
| No aplica a la empresa | "no trabajamos con eso", "no tenemos ese departamento" | Sí, problema de ICP |
| Ya tienen solución | "ya contamos con", "ya estamos implementando", "tenemos un sistema" | No |
| No interesado genérico | "no nos interesa", "retírenos de su lista" | No |
| No es prioridad / Timing | "no está en mis prioridades", "por el momento no" | No |
| Sin respuesta (Lost sin interacción) | Thread negativo sin mensaje inbound | Revisar |
| Correo equivocado | "error con el correo", "equivocado de correo" | Sí, dato malo |

Calcular el **% de objeciones evitables** (persona equivocada + no aplica + correo equivocado). Este es un KPI de calidad de datos.

**Importante:** No categorizar solo con keywords automáticos. Leer el texto real de los mensajes para categorizar correctamente. Los keywords son una guía, no la verdad absoluta.

### 6. Rendimiento por sender / inbox

- Comparar grupos de senders (ej: Ana frente a Marcos)
- Listar top inboxes por opp rate (solo los que tienen al menos 1 opp y volumen relevante)
- Contar inboxes con 0 oportunidades (señal de deliverability o bajo volumen)

### 7. Recomendaciones priorizadas

Estructurar en 3 niveles:

**P0, Crítico (implementar inmediatamente):**
Acciones que resuelven los mayores problemas identificados. Típicamente: limpiar base de datos (si objeciones evitables > 30%), reasignar volumen hacia la campaña ganadora.

**P1, Alta prioridad:**
Acciones de optimización. Típicamente: eliminar ángulos muertos, probar ángulos con alto potencial en muestra pequeña.

**P2, Mejora continua:**
Optimizaciones de detalle. Típicamente: rotar inboxes, mejorar follow-ups.

Cada recomendación debe incluir:
- Qué hacer
- Por qué (respaldado por datos del análisis)
- Impacto estimado
- Métrica de referencia

Terminar con una **proyección**: si se implementan P0+P1, cuántas oportunidades podría generar el mes siguiente.

---

## Reglas de interpretación

1. **No comparar campañas de nurture (< 50 threads) con campañas de volumen.** Son embudos diferentes. Mencionarlas aparte como "alto potencial en muestra pequeña".

2. **Siempre hacer el cruce campaña × ángulo.** Un ángulo puede parecer malo en general pero funcionar en una campaña específica, o viceversa. El cruce revela la verdad.

3. **Opp rate > reply rate para evaluar campañas.** Reply rate incluye negativos. Opp rate mide conversión real.

4. **"Volumen desperdiciado" = threads con 0 oportunidades Y > 50 threads.** Si un ángulo o campaña tiene 0 opps con volumen significativo, es un patrón claro, no ruido estadístico.

5. **Objeciones evitables son el indicador #1 de calidad de datos.** Si > 30% de objeciones son evitables, la prioridad #1 es limpiar la base, no cambiar el messaging.

6. **No atribuir causalidad a muestras pequeñas.** Si un ángulo tiene 10 threads y 1 opp, es "prometedor" pero no "probado". Decirlo explícitamente.

7. **Se cuentan threads, no mensajes.** Un thread con 5 mensajes cuenta como 1 lead contactado, no 5. El reply rate va sobre leads contactados y el opp rate sobre respuestas.

---

## Guardar el resultado

Guarda el informe como `analisis_v1_{mes}_{año}.md` en la misma carpeta que el CSV. Añade al final una tabla con todas las oportunidades (email, empresa, campaña y estado), porque la skill `instantly-reporte-attio-paso-3` parte de ella.

---

## Tono y formato del output

- Escribir en **prosa analítica**, no en listas de bullets interminables.
- Cada sección debe tener los **números clave en negrita** para escaneo rápido.
- Incluir **comparaciones concretas** ("3.3x mejor", "60% del total", "0 oportunidades en 357 intentos").
- Los insights deben ser **accionables**, no descriptivos. No decir "la campaña X tuvo mejor rendimiento". Decir "la campaña X convierte 3x mejor, concentrar volumen aquí".
- El idioma del informe es **español**, a menos que el usuario indique lo contrario.
- No incluir código en el output final. El código es el método interno, no el entregable.

---

## Adaptabilidad

Este análisis está diseñado para campañas outbound B2B en español operadas desde Instantly. Sin embargo:

- Si las columnas del CSV tienen nombres diferentes, adaptar el código.
- Si aparecen ángulos nuevos no contemplados, crear categorías nuevas basándose en patrones observados.
- Adaptar la categorización de objeciones al ICP de cada cliente.
- Si el usuario pide un dashboard además del análisis, usar la skill `analisis-instantly-respuestas-v2-html`.
- Si hay múltiples meses de datos, añadir comparación mes a mes.

**Lo que NO debe cambiar:** La estructura del informe (7 secciones), la metodología de análisis a nivel de thread, y el principio de siempre cruzar campaña × ángulo.
