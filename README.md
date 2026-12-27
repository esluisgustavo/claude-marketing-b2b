# Claude para marketing y ventas B2B

Las skills y los procesos que enseño en [mi canal de YouTube](https://www.youtube.com/@esluisgustavo), listos para copiar. Cada carpeta corresponde a un vídeo.

| Carpeta | Para qué sirve | Vídeo |
|---|---|---|
| [cualificar-empresas](cualificar-empresas) | Cualificar empresas leyendo su web | [Cómo Usar Apollo con Claude](https://www.youtube.com/watch?v=4pue2c9hk9I) |
| [medir-campanas-instantly](medir-campanas-instantly) | Sacar y analizar las respuestas de tus campañas | [Cómo Medir tus Campañas en Instantly](https://www.youtube.com/watch?v=tccGnMrD2Hw) |
| [agentes-para-prospectar](agentes-para-prospectar) | Pasar de una señal de mercado a un correo por persona | [Copia mis #3 Agentes de Claude Code](https://www.youtube.com/watch?v=fbZyG30Za_M) |
| [crear-skills](crear-skills) | Convertir un proceso tuyo en una skill, o arreglar una que no se activa | [Copia mis #3 Agentes de Claude Code](https://www.youtube.com/watch?v=fbZyG30Za_M) |

## Instalar una skill

Abre Claude Code y escribe estas dos líneas, una cada vez. En la segunda, cambia `cualificar-empresas` por la carpeta que quieras:

```
/plugin marketplace add esluisgustavo/claude-marketing-b2b
```

```
/plugin install cualificar-empresas@claude-marketing-b2b
```

Si prefieres hacerlo a mano, descarga el repositorio (botón verde **Code**, **Download ZIP**) y copia lo que hay dentro de `skills/` (por ejemplo, `prospeccion-cualificacion-web`) en `~/.claude/skills/`. En Mac es una carpeta oculta, que se ve con Cmd + Mayús + punto.

`agentes-para-prospectar` es un documento, así que no se instala. Se lo pasas a Claude como contexto.

## Antes de usarlas

- Tus claves de API van en un fichero `.env`, nunca en el chat ni dentro de una skill.
- Prueba con pocas empresas. Apollo, Firecrawl y los verificadores de correo gastan créditos.
- Salen de mi trabajo diario, así que ajusta los criterios a tu mercado.

## Quién soy

Soy Luis Gustavo y dirijo [Autio](https://autioleads.com), una agencia de generación de reuniones B2B. Si algo no te funciona, abre un [issue](https://github.com/esluisgustavo/claude-marketing-b2b/issues) o déjame un comentario en el vídeo.

Licencia [MIT](LICENSE). Puedes usarlas y modificarlas, también en tu empresa.
