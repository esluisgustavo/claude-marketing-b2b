---
name: crear-skills
description: >-
  Crea, mejora, parte o revisa skills de Claude Code. Entrega una carpeta con su SKILL.md, instalada y comprobada.
  Usar al pedir "crea una skill", "convierte esto en skill", "mi skill no se activa" o "esta skill es demasiado larga".
  No usar para crear agentes ni para instalar una skill que ya existe.
---

# Crear skills

Una skill guarda lo que Claude no puede adivinar, es decir, cómo haces tú una tarea, qué salió mal la última vez y cuándo la das por terminada. Lo que cualquier modelo ya sabe hacer bien sobra, porque ocupa contexto y tapa lo importante.

## Dónde va el archivo

Cada skill es una carpeta con un `SKILL.md` dentro. Un `.md` suelto en la raíz de `skills/` no se carga, y Claude Code no avisa.

| Quién la usa | Ruta |
|---|---|
| Tú, en todos tus proyectos de este ordenador | `~/.claude/skills/<nombre>/SKILL.md` |
| El equipo, en un proyecto | `.claude/skills/<nombre>/SKILL.md` |

Si la persona no dice cuál, usa la primera y dilo.

- Nombre de la carpeta en minúsculas y con guiones, sin espacios ni acentos. Pon el mismo en `name`.
- No edites nada dentro de `~/.claude/skills/synced/`. Son copias de claude.ai y se sobrescriben. Se cambian allí.
- Las skills de `~/.claude/skills/` no existen en las sesiones en la nube. Si la necesitas allí, súbela a claude.ai o al repositorio del proyecto.

## Proceso

1. **Saca el contexto antes de preguntar.** Si el trabajo ya está hecho en la conversación, extrae de ahí los pasos, las herramientas y sobre todo las correcciones de la persona. Pregunta solo lo que cambie el resultado, y todo junto. Si nadie puede contestar, elige lo razonable y dilo al entregar.
2. **Busca skills vecinas.** Lee las descripciones de las instaladas, también las del proyecto y las de los plugins. Si una ya cubre la mayor parte, propón ampliarla en vez de crear otra.
3. **Escribe la carpeta y el `SKILL.md`.**
4. **Compruébala.** Ver más abajo.
5. **Enseña el resultado** en pocas líneas, con lo que hace, lo que has decidido tú y con qué otra skill podría confundirse.

## La descripción

Es lo único que Claude ve hasta que la skill se activa, y se carga en todas las sesiones. Tres partes, en este orden:

1. **Qué entrega.** "CSV con asunto y correo por persona", mejor que "ayuda con campañas".
2. **Cuándo se usa.** De dos a cuatro frases que la persona diría de verdad.
3. **Cuándo no.** "No usar para X, para eso está Y". Es lo que evita que dos skills se pisen, y lo que casi nadie escribe.

Apunta a 200-400 caracteres. Claude Code corta el texto a partir de 1.536. Si necesitas quince frases de activación, la skill hace demasiadas cosas y toca partirla.

Si el texto lleva dos puntos o varias líneas, usa `description: >-` con el texto sangrado debajo, como en este archivo. Una cabecera mal escrita deja la skill sin descripción.

## El cuerpo

- **Explica el porqué de cada regla.** Con el motivo, Claude resuelve bien los casos que no previste.
- **Guarda los "nunca" para lo que sale caro.** Enviar correos, borrar datos, gastar créditos, tocar el CRM de un cliente. En lo demás, describe la intención.
- **Escribe los fallos reales.** "El filtro por fecha de envío infla las respuestas, usa el de creación" vale más que diez consejos.
- **Pon el ejemplo completo solo si el formato es fijo**, como las columnas de un CSV o la plantilla de un informe. En lo demás, un ejemplo acaba copiado tal cual.
- **Di qué es terminado** y cómo se comprueba.
- **Nada de claves.** Van en un `.env` que la skill lee al ejecutarse.

## Cuándo partirla

Si el `SKILL.md` pasa de unos 8.000 caracteres, saca lo que solo aplica a veces:

```
nombre-de-la-skill/
├── SKILL.md       qué hace, los pasos y cuándo abrir cada archivo
├── references/    catálogos, tablas, casos raros
├── scripts/       código que se ejecuta
└── assets/        plantillas e imágenes
```

Cada archivo se menciona con su condición. "Lee `references/errores.md` antes de llamar a la API" sirve. "Ver referencias" no.

## Comprobarla

1. Ejecuta esto. Si sale algo, hay un `.md` suelto o una carpeta sin `SKILL.md`:

```bash
cd ~/.claude/skills && ls -1 | while read -r d; do [ "$d" = synced ] || [ -f "$d/SKILL.md" ] || echo "revisar: $d"; done
```

2. Pide la tarea con palabras normales, sin nombrar la skill. Si no se activa, el fallo está en la descripción.
3. Pide algo parecido que no le toque. Si se activa, falta el "no usar para".
4. Hazla trabajar con un caso real y apunta en la skill cada corrección que te hagan, sin reescribir lo que ya funciona.

Si falta algo para los pasos 2 a 4, como un archivo real, di qué ha quedado sin probar.

## Si una skill no se activa

Por este orden: que esté en su carpeta con `SKILL.md`, que la cabecera se lea bien, que la descripción contenga las palabras que usa la persona y que no haya otra skill reclamando lo mismo.
