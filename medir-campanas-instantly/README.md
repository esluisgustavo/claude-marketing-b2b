# Medir tus campañas de Instantly

Del vídeo [Cómo Medir tus Campañas en Instantly (Tutorial)](https://www.youtube.com/watch?v=tccGnMrD2Hw).

Cuatro skills que se usan en orden. Sacan las respuestas de Instantly, las analizan, las cruzan con tu CRM y lo dejan en un panel.

| Orden | Skill | Qué te deja |
|---|---|---|
| 1 | [analisis-campana-instantly-paso-1](skills/analisis-campana-instantly-paso-1/SKILL.md) | CSV con todas las conversaciones |
| 2 | [respuestas-instantly-paso-2-analisis](skills/respuestas-instantly-paso-2-analisis/SKILL.md) | informe por campaña, ángulo y objeción |
| 3, opcional | [instantly-reporte-attio-paso-3](skills/instantly-reporte-attio-paso-3/SKILL.md) | qué pasó con cada oportunidad en Attio |
| 4 | [analisis-instantly-respuestas-v2-html](skills/analisis-instantly-respuestas-v2-html/SKILL.md) | panel en HTML para abrir o compartir |

## Instalar

```
/plugin marketplace add esluisgustavo/claude-marketing-b2b
```

```
/plugin install medir-campanas-instantly@claude-marketing-b2b
```

## Qué necesitas

- Una clave de la API v2 de Instantly con permiso `emails:read` y `campaigns:read`. Guárdala en un fichero `.env`, nunca en el chat.
- Python 3 con `requests` y `pandas`. Si te faltan, Claude los instala.
- Attio conectado, solo para la tercera. Los nombres de las listas y de los campos son los míos, así que cámbialos por los tuyos.

## Cómo pedírselo

> Saca los mensajes de Instantly de febrero de 2026 y analízalos. La clave está en .env.
