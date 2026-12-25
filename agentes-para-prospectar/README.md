# Los 3 agentes para prospectar

Del vídeo [Copia mis #3 Agentes de Claude Code para Prospectar](https://www.youtube.com/watch?v=fbZyG30Za_M).

Este documento cuenta cómo los ejecuté, paso a paso, para ir de cero a 19 correos personalizados. No es una skill que se instale. Dáselo a Claude Code junto con lo que vendes y a quién, y pídele que siga el mismo proceso.

| Agente | Recibe | Entrega | Tiempo |
|---|---|---|---|
| 1. Detector de señales | mercado y tipo de señal | unas 30 empresas, de las que salen 10 | unos 5 min |
| 2. Prospección de personas | 10 empresas y los cargos que buscas | CSV con 19 contactos | unos 5 min |
| 3. Campaña personalizada | el CSV y tus reglas de redacción | CSV con asunto y correo por persona | unos 3 min |

Necesitas Claude Code con subagentes y búsqueda web, y Apollo conectado. El envío (en mi caso, con Instantly) queda fuera.

## Agente 1. Detector de señales

Busca en internet noticias que indiquen que es buen momento para escribir a una empresa. Uso dos señales.

- **Rondas de financiación.** La empresa acaba de levantar capital, tiene presupuesto y presión por crecer.
- **Contratación de perfiles comerciales.** Buscan Head of Sales o VP Sales, así que están en expansión.

### Pasos

1. **Lanza tres subagentes en paralelo**, cada uno con búsquedas distintas.
   - Rondas recientes, en español e inglés ("startups España ronda financiación 2026", "Spain startup funding 2026").
   - Ofertas de Director Comercial y Head of Sales en LinkedIn, InfoJobs, Glassdoor y Michael Page.
   - Medios especializados en startups, como El Referente, EU-Startups, Expansión y Dealroom.
2. **Junta los resultados en una tabla** y clasifícalos por tamaño de ronda. Yo separé más de 30 M€, de 10 a 30 M€, menos de 10 M€ y empresas que contratan.
3. **Quédate con las 10 mejores** según lo que vendes. Yo filtré por B2B, con equipo comercial y ticket alto, y mezclé tamaños (tres grandes, tres medianas, tres pequeñas y una que estaba contratando).

### Lo que aprendí

- Buscar en dos idiomas y en medios del sector encuentra empresas que una búsqueda genérica no saca.
- Una vez por semana basta para tener señales frescas.
- La contratación vale tanto como la financiación.

## Agente 2. Prospección de personas

Recibe las empresas y encuentra a la persona correcta dentro de cada una, con nombre, cargo, LinkedIn y correo verificado.

### Pasos

1. **Define los cargos por niveles.** Los míos, para vender generación de reuniones a empresas B2B:
   - Nivel 1, quien decide: CEO, Founder, CRO, VP Sales, Head of Sales, Director Comercial.
   - Nivel 2, quien influye: COO, CMO, Head of Growth, Head of Business Development.
   - Nivel 3: Sales Manager, responsable de SDR o BDR.
2. **Busca en Apollo en paralelo**, con tres subagentes de tres o cuatro empresas cada uno.
   - `apollo_mixed_people_api_search` con el dominio de la empresa (`q_organization_domains_list`), la antigüedad (`person_seniorities`: `c_suite`, `vp`, `director`, `manager`), los cargos (`person_titles`) y `per_page` en 25.
   - De lo que salga, elige tres o cuatro perfiles, primero los de nivel 1.
   - `apollo_people_match` con el ID de cada perfil elegido, para sacar nombre completo, LinkedIn y correo. Este paso gasta créditos.
3. **Guarda solo los correos con estado "verified".** Los "extrapolated" se quedan vacíos.
4. **Genera el CSV** con estas columnas:

```
first_name, last_name, job_title, person_linkedin_url, person_location, email,
company_name, company_website, Company LinkedIn URL, company_location, Industry,
Employees, Company Description, AI Qualification, tier, notes
```

### Resultado y lo que aprendí

- Salieron 19 contactos en 7 de las 10 empresas, todos con correo verificado y LinkedIn. Las otras tres eran demasiado nuevas para Apollo. Para esas, Google y LinkedIn a mano.
- Busca por dominio antes que por palabras clave.
- En `AI Qualification` pide la señal concreta, el cargo y por qué encaja. Si no, escribe generalidades.
- Pide que te confirme antes de enriquecer muchos perfiles.

## Agente 3. Campaña personalizada

Recibe el CSV y escribe un correo distinto por persona, con su asunto.

### Pasos

1. **Dale tus reglas de redacción** (las mías están abajo) y un correo tuyo de ejemplo.
2. **Prepara el contexto de cada empresa.** Qué vende, quiénes son sus clientes ideales, tres empresas reales que podrían serlo, qué señal justifica escribirle y a qué compañero derivar. Por ejemplo, para un software de mantenimiento industrial:
   - Sus clientes son directores de operaciones en empresas industriales.
   - Podrían serlo una eléctrica, una cementera o una gestora de residuos.
   - Si escribes al CRO, deriva al CMO, y al revés.
3. **Haz que piense antes de escribir**, persona a persona. Qué hace, qué problema tiene, qué ángulo usar y a quién derivar.
4. **Escribe con esta estructura.** Usa las líneas 4 y 5 solo si has sacado esa lista de verdad para cada empresa:

```
1. Saludo en su propia línea ("Qué tal [nombre],")
2. Apertura personalizada, una o dos frases sobre algo real de la empresa
3. Puente: "Te escribo porque puedes usar [lo que vendes] para [lo que consigue]"
4. Prueba: "Antes de escribirte, identifiqué X [cargos] en empresas como [ejemplo 1], [ejemplo 2] o [ejemplo 3]"
5. Gancho: "Tengo los datos de contacto de cada uno."
6. "Desconozco cómo lo estáis abordando hoy."
7. Cierre suave: "Si te interesa que te pase la lista, avísame."
8. Derivación: "Y si [compañero] lleva la parte comercial, se la envío directamente."
```

5. **Cambia el ángulo cuando haya varias personas de la misma empresa.** Al CRO le hablé de la expansión, al CMO del volumen de clientes y al COO de eficiencia.
6. **Reparte entre tres subagentes**, de seis o siete personas cada uno, todos con las mismas reglas, y junta el resultado en un CSV con dos columnas más, `email_subject` y `email_body`.

### Mis reglas de redacción

- Entre 60 y 110 palabras, en párrafos de una o dos líneas.
- Asuntos de dos a cuatro palabras en minúsculas, como los escribiría un compañero.
- Sin guion largo, que delata que lo ha escrito una IA.
- Sin firma, porque las cuentas rotan en la herramienta de envío.
- Nunca des por hecho que no están haciendo nada. "Desconozco cómo lo estáis abordando."
- Ofrece la lista de contactos en vez de pedir una reunión.
- No menciones la ronda. Habla del crecimiento de forma indirecta.
- Que la apertura suene natural ("vi que...", "estuve leyendo..."), sin recitar una ficha.
- Escribe en el idioma del equipo que lo recibe.

### Lo que aprendí

- Revisa cada correo antes de enviarlo. Son dos minutos por correo.
- A los de nivel 3, cinco o seis líneas y solo para preguntar quién lleva el tema.
- Deja dos o tres días entre dos personas de la misma empresa.
