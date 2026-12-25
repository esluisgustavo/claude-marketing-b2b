---
name: prospeccion-cualificacion-web
description: >-
  Construir una lista de empresas cualificada por evidencia real de su web, no por los campos de Apollo. Apollo da el universo, Firecrawl la evidencia, la API de YouTube confirma lo audiovisual, y Airtable guarda todo con la evidencia al lado del veredicto. Usar cuando haya que cualificar empresas una a una para una campaña de prospección.
---

# Prospección cualificada por la web

Apollo dice que una empresa existe y cuánta gente tiene. No dice si cualifica. Lo que
cualifica está en su web, y hay que ir a leerla. Medido en una campaña de 487 empresas:
cualificar solo por los campos de Apollo habría dado por buena una de cada tres empresas que
no lo eran.

## El orden, que importa más que las herramientas

1. **Apollo, universo.** Búsqueda de empresas por país, industria y banda de empleados.
   Cuesta 1 crédito por página con resultados, de hasta 100 empresas. La búsqueda básica
   (`apollo_organizations_lookup`) es gratis, con menos datos. Mejor filtrar por código de sector (NAICS) que por palabras
   clave, que devuelven ruido.
2. **Firecrawl, evidencia.** Una lectura por dominio, guardando el resultado crudo en disco.
3. **API de YouTube, confirmación.** Solo para lo que el HTML no resuelva (si tu criterio
   depende de si la empresa hace vídeo; si no, sáltate este paso).
4. **Criterio, en un script.** El veredicto se calcula, no se improvisa empresa a empresa.
5. **Airtable, con la evidencia al lado.** Cualificadas y descartadas en tablas distintas.
6. **Personas y emails.** Apollo primero, cascada después. Aquí se va la mayor parte de los créditos.

## Esquema de extracción del HTML

Esto es lo que hay que guardar de cada empresa, en un único JSON en disco. **El fichero de
evidencia es el entregable intermedio más valioso de todo el proceso**: permite reescribir la
cualificación, cambiar el criterio o redactar el copy meses después sin volver a pagar
scraping. Guardar la conclusión y tirar la evidencia obliga a pagar dos veces.

| Campo | De dónde sale | Para qué sirve |
|---|---|---|
| `dominio`, `empresa`, `empleados`, `pais`, `naics`, `linkedin`, `apollo_id` | Apollo | identidad y trazabilidad |
| `title`, `desc` | metadatos del scrape | qué dice ser la empresa |
| `texto` | markdown, primeros ~1.500 caracteres | qué vende de verdad |
| `rutas` | `links` | secciones: `/precios`, `/casos-de-exito`, `/academy`, `/blog`, `/clientes` |
| `yt_canal` | regex sobre links + markdown | enlace al canal, ahorra cuota de la API |
| `yt_embed` | ids de vídeo en la página | vídeo ya publicado |
| `video_embebido` | **`rawHtml`** | Loom, Wistia, Vimeo, Vidyard, demos interactivas |
| `subdominios` | links | `learning.`, `help.`, `docs.`, `academy.`, `soporte.` |
| `error` | excepción | webs tras login que hay que mirar a mano |

Llamada a Firecrawl: `{"url":..., "formats":["markdown","links","rawHtml"],
"onlyMainContent":false, "timeout":40000}`. `onlyMainContent:false` porque muchos enlaces
útiles (redes, canal de YouTube) viven en el pie.

**El agujero que ya costó caro:** `markdown` y `links` no llevan iframes ni etiquetas
`<video>`. Un Loom embebido es invisible en ellos. Y el vídeo de producto casi nunca está en
la home, sino en el centro de ayuda, muchas veces en otro subdominio. Las dos cosas juntas
hicieron que en 487 empresas se detectaran cero Looms, habiéndolos.

## Resolver el canal de vídeo, dos fases

La fase 1 sale gratis y resuelve la mayoría. Solo lo que queda pasa a fase 2, que gasta cuota.

- **Fase 1, HTML.** Regex de canal sobre links y markdown.
- **Fase 2, API de YouTube.** `channels.list?forHandle` cuesta 1 unidad, `playlistItems` otra,
  y `search.list` cuesta **100**. Con 10.000 unidades al día, buscar por nombre a lo bruto se
  agota en 100 empresas. Resolver por handle siempre que se pueda.
- **Puntuar el match, siempre.** Dominio en la descripción del canal +3, handle que contiene
  la marca +2, marca en dos o más títulos de vídeo +2, título del canal que coincide +1.
  **Por debajo de 4, a cuarentena.** Con menos control el 40% eran homónimos, y hasta con
  puntuación 5 se colaron.
- **Nunca dar por bueno "no tiene canal" desde los enlaces de la web.** De 125 empresas
  marcadas sin canal por no encontrar el enlace, 90 sí lo tenían. Error del 72%.

## Cualificar

El criterio se escribe una vez, en un script, y se aplica igual a todas. Lo que hay que
producir por empresa es veredicto, motivo y la evidencia concreta que lo sostiene (la frase
de su web). Si un campo del criterio queda en gris, va a cuarentena y se resuelve con una
segunda pasada, no con una corazonada.

- Nada se descarta sin que lo lea un agente. Un filtro por regex se equivocó en un 33% de
  las descartadas (de 121, 40 eran válidas).
- Las empresas descartadas van a su propia tabla con motivo y detalle. Una lista de
  cualificadas sin su lista de descartadas no se puede auditar después.

## Airtable

- API directa, no el MCP, cuando hay volumen. El cuello de botella es pasar registros por el
  contexto, no la red. 10 registros por POST o PATCH, 5 peticiones por segundo, `typecast:true`.
- **Leer el esquema antes de escribir**: `GET /meta/bases/{base}/tables`. Los nombres de campo
  reales rara vez son los que uno recuerda, y un nombre mal escrito devuelve
  `UNKNOWN_FIELD_NAME` para el lote entero.
- La clave va en un `.env` y se lee en tiempo de ejecución. Nunca dentro del comando.
- Las tablas son incrementales. Comparar por dominio y subir solo lo nuevo y lo cambiado. Lo
  que ya cualificaste (o descartaste) no se vuelve a leer en la siguiente ronda.

## Personas y emails

- La búsqueda de personas de Apollo es gratis y no devuelve el email. El match de
  personas cuesta 1 crédito por persona y lo revela. Enriquece solo a quien ya sabes que vas
  a contactar.
- La lista de cargos tiene que ser ancha. Con 8 cargos parecía que 32 empresas no tenían
  decisor; con 48 cargos, 31 de ellas sí lo tenían. Filtra después por función.
- El `organization_id` de Apollo mezcla homónimos. Verifica el dominio de cada persona.
- **El historial laboral de Apollo no sirve para detectar bajas.** En una muestra de 551
  personas dio cero salidas; LinkedIn encontró 24 reales. Si importa que nadie contactado se
  haya ido, contrasta contra LinkedIn.

**Orden de emails medido (901 personas):**

1. Match de Apollo a 1 crédito. Da nombre completo y LinkedIn a todos, y email al 69%.
2. Verificar esos emails con un verificador (Findymail en mi caso). 70% válidos.
3. Buscar en Findymail lo que falte **por las dos vías, LinkedIn Y nombre completo + dominio**.
   Por LinkedIn salieron 67. Después, por nombre + dominio, otros 75 que LinkedIn no había
   encontrado. Con una sola vía se quedan fuera correos que sí existen.
4. Cascada de proveedores baratos al final (Datagma, Icypeas, Prospeo) y verificar lo que
   salga. Es el paso de menor rendimiento: 341 personas, 36 emails y solo 16 válidos.

- Sin nombre en el lead: buscar empleados por dominio + cargo y después el email.
- Si usas Findymail por API directa, manda un User-Agent de navegador o Cloudflare devuelve
  403 en todas las peticiones.

## Paralelizar

Secuencial solo mientras se descubre el criterio. En cuanto está cerrado, un proceso por
trozo. Firecrawl aguanta 3 o 4 hilos con reintento creciente; por encima empiezan los 429.
Mira el límite de concurrencia de tu plan (`GET /v2/team/queue-status`): en los planes bajos
es 2, y con eso 460 homes salen a unas 12 por minuto. Para volumen compensa leer a través de
una plataforma que agregue Firecrawl con más concurrencia (yo uso Deepline).

## Ejemplo de criterio: "vende online"

Medido sobre 300 empresas de retail.

- **Industria por API:** "retail" como palabra clave trae headhunters y asociaciones. Lo que
  funciona es filtrar por códigos NAICS `44` y `45`.
- **Señales fuertes:** enlace a `/cart`, `/carrito`, `/checkout` o texto "añadir al carrito".
  Con eso solo, 178 de 199 cualificadas.
- **El carrito muchas veces no está en la home** (se pinta con JavaScript). Plataforma de
  e-commerce o icono de cesta + precios, o "envío gratis / devoluciones / mi cuenta" + precios,
  rescataron 20 tiendas reales.
- **Falsos positivos ya vistos:** `/bolsa-trabajo` casa con "bolsa"; el "Comprar" de las
  editoriales abre Amazon; concesionarios con precios y "en stock"; webs corporativas en
  Shopify con carrito vacío; dominios en venta o aparcados; medios con suscripción de pago.
  Unos 25 de 216 en la primera pasada automática.
- Lo que quede en gris se resuelve mirando una ficha de producto, no la home.

## Cuando solo hay nombre de empresa y persona (por ejemplo, asistentes a un evento)

- **Buscar la web solo por el nombre falla una de cada cuatro veces.** Nombres comunes
  devuelven otra empresa, un lugar o una web de otro país. Busca con `empresa + nombre de la
  persona` y el país, y da por buena la web solo si su texto cuadra con la bio o el cargo de
  la persona.
- **El LinkedIn, igual.** Solo vale si la empresa aparece en el título o la descripción del
  resultado; si no, "probable" o vacío, nunca confirmado.
- Si lanzas varios subagentes en paralelo, la búsqueda web se agota. Dales candidatos ya
  buscados y Firecrawl como vía de lectura.
