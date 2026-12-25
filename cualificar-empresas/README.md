# Cualificar empresas leyendo su web

Del vídeo [Cómo Usar Apollo con Claude (Tutorial Breve)](https://www.youtube.com/watch?v=4pue2c9hk9I).

Apollo te da el universo de empresas. Esta skill hace que Claude lea la web de cada una, decida si encaja con tu criterio y guarde la frase que lo demuestra.

## Instalar

```
/plugin marketplace add esluisgustavo/claude-marketing-b2b
```

```
/plugin install cualificar-empresas@claude-marketing-b2b
```

## Qué necesitas

- Apollo, con su conector oficial.
- Firecrawl, para leer las webs.
- Airtable, para guardar el resultado.
- Opcionales, la API de YouTube y un verificador de correos (yo uso Findymail).

## Cómo pedírselo

> Cualifica las empresas de esta lista. Me sirven las que venden software a otras empresas y tienen equipo comercial propio.

Empieza con 20 o 30 empresas y revisa los veredictos antes de lanzar la lista entera. Apollo gasta créditos al buscar empresas con detalle y al pedir correos, y Firecrawl por cada web leída.

El archivo es [SKILL.md](skills/prospeccion-cualificacion-web/SKILL.md).
