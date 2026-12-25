---
name: analisis-campana-instantly-paso-1
description: Extrae todos los mensajes del Unibox de Instantly para un rango de fechas, agrupa por conversación, obtiene nombres de campañas y exporta a CSV con clasificaciones, scores y cuerpo completo.
---

# Análisis de campaña de cuenta entera de Instantly

Ejecuta un análisis completo de la cuenta de Instantly extrayendo todos los mensajes del Unibox para un rango de fechas determinado, agrupándolos por conversación (thread) y exportándolos a un CSV con toda la información relevante.

## Datos que necesitas del usuario antes de empezar

1. **API Key de Instantly V2**. Bearer token. Léela de un fichero `.env`. No la escribas dentro de un comando ni la pegues en el chat.
2. **Rango de fechas**. Fecha inicio y fecha fin en formato ISO (ej: `2026-02-01T00:00:00Z`). Pregunta al usuario.
3. **Carpeta destino**. Por defecto, `resultados/` dentro del proyecto. Confirma con el usuario.

## Proceso paso a paso

### Paso 1: Verificar dependencias
```bash
python3 -c "import requests; print('OK')"
```
Si falla, instalar: `pip3 install requests`

### Paso 2: Test rápido de la API
Antes de ejecutar el script completo, haz una llamada de prueba para verificar:
- Que la API key funciona (status 200)
- Qué estructura tienen los datos (`items`, `next_starting_after`)

```python
resp = requests.get("https://api.instantly.ai/api/v2/emails", headers=HEADERS, params={
    "min_timestamp_created": MIN_DATE,
    "max_timestamp_created": MAX_DATE,
    "preview_only": "true",
    "sort_order": "asc"
})
```

**IMPORTANTE:** La API V2 de Instantly tiene estas particularidades:
- NO usar `email_type=all`, da error 400. Omitir el parámetro para obtener todos.
- Devuelve como mucho 100 emails por página (`limit=100`).
- Rate limit: 20 requests/minuto compartido en todo el workspace.
- Para pasar de página se envía `starting_after` con el valor de `next_starting_after`. Alguna vez repite emails entre páginas, así que quita duplicados por `id`.
- Las claves nuevas pueden tener un tope de 3.000 emails con cuerpo por hora y 10.000 al día. Si devuelve un 429, espera los segundos que diga `Retry-After`.

### Paso 3: Descargar todos los emails
Llama a `GET /api/v2/emails` y repite, pasando `starting_after`, hasta que `next_starting_after` venga vacío. Espera 3,5 segundos entre llamadas y quita duplicados por `id`.
```python
params = {
    "min_timestamp_created": MIN_DATE,
    "max_timestamp_created": MAX_DATE,
    "preview_only": "false",  # Para obtener body completo
    "limit": 100,
    "sort_order": "asc"
}
```

Endpoint: `https://api.instantly.ai/api/v2/emails`
Auth header: `Authorization: Bearer {API_KEY}`

### Paso 4: Obtener nombres de campañas
Extraer los `campaign_id` únicos de los emails descargados y consultar la API para obtener el nombre de cada campaña:

```python
resp = requests.get(f"https://api.instantly.ai/api/v2/campaigns/{campaign_id}", headers=HEADERS)
name = resp.json().get("name", "SIN NOMBRE")
```

**Respetar rate limit:** Esperar 3.5 segundos entre cada llamada.

### Paso 5: Agrupar por conversación (thread)
- Agrupar emails por `thread_id` (o por `lead` email si no hay thread_id).
- Ordenar mensajes dentro de cada thread cronológicamente por `timestamp_email`.

### Paso 6: Generar CSV
Columnas del CSV (en este orden):

| Columna | Campo API | Notas |
|---|---|---|
| Thread ID | `thread_id` | Agrupa conversaciones |
| Lead Email | `lead` | Email del prospecto |
| Campaña ID | `campaign_id` | UUID de la campaña |
| Nombre Campaña | (lookup del paso 4) | Nombre legible de la campaña |
| Cuenta de Envío | `eaccount` | Email desde el que se envió |
| Clasificación (i_status) | `i_status` | Ver mapeo abajo |
| AI Interest Score | `ai_interest_value` | Score de 0 a 1 |
| Leído/No Leído | `is_unread` | 1=No leído, 0=Leído |
| Step en Secuencia | `step` | Paso de la secuencia |
| Nº Mensajes en Thread | (calculado) | Total de mensajes en el thread |
| Mensaje Nº | (calculado) | Posición del mensaje en el thread |
| Tipo de Email | `ue_type` | Ver mapeo abajo |
| De | `from_address_email` | Remitente |
| Para | `to_address_email_list` | Destinatario |
| Asunto | `subject` | Subject del email |
| Fecha Email | `timestamp_email` | Fecha real del email |
| Fecha en Sistema | `timestamp_created` | Cuando Instantly lo registró |
| Preview | `content_preview` | Preview corto |
| Cuerpo Completo (texto) | `body.text` o `body.html` | Contenido completo |

### Mapeos de valores

**i_status (Clasificación):**
| Valor | Etiqueta |
|---|---|
| -29999 | Lead (sin clasificar) |
| -4 | No Show |
| -3 | Lost |
| -2 | Wrong Person |
| -1 | Not Interested |
| 0 | Out of Office |
| 1 | Interested |
| 2 | Meeting Booked |
| 3 | Meeting Completed |
| 4 | Won |
| None | Sin clasificar |

Si tu cuenta tiene estados propios, saldrán otros números. Déjalos con su valor y avisa al usuario.

**ue_type (Tipo de Email):**
| Valor | Etiqueta |
|---|---|
| 1 | Campaña (outbound) |
| 2 | Recibido (inbound) |
| 3 | Enviado a mano (outbound) |
| 4 | Programado |

### Paso 7: Guardar y verificar
- Guardar CSV con encoding `utf-8-sig` (para compatibilidad con Excel).
- Guardar en la carpeta destino que confirmó el usuario
- Nombre del archivo: `unibox_{mes}_{año}.csv`
- Mostrar al usuario un resumen: total filas, conversaciones únicas, clasificaciones, campañas con más oportunidades.

## Notas importantes
- Las **oportunidades** son: Interested + Meeting Booked + Meeting Completed + Won + No Show (agendó, aunque no se presentara).
- El `body` viene como dict con claves `text` y `html`. Preferir `text`, fallback a `html`.
- Limpiar saltos de línea en el body para CSV (`\n` → ` | `).
- Truncar body a 5000 caracteres máximo.
- La API key es de V2, diferente a V1. Permisos mínimos: `emails:read` y `campaigns:read`.

## Ejemplo de invocación

```
Saca los mensajes de Instantly del 1 al 28 de febrero de 2026 y guárdalos en resultados/.
La clave está en .env, como INSTANTLY_API_KEY.
```

Genera `unibox_febrero_2026.csv` en esa carpeta.
