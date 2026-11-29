<p align="center">
  <img src=".claude-plugin/icon.png" alt="Wave by Datawalt" width="120" height="120" />
</p>

<h1 align="center">Wave</h1>
<p align="center"><strong>Habla con tus datos. Y, si tu rol lo permite, construye con ellos.</strong></p>
<p align="center">Por <a href="https://datawalt.cl">Datawalt</a> · BI conversacional sobre tu modelo semántico</p>

---

Wave es la capa de **inteligencia de negocio conversacional** de Datawalt. Este plugin trae Wave a Claude Code: pregúntale a tus datos en lenguaje natural y recibe respuestas en segundos, con números reales de tu empresa. Con el rol adecuado, además construyes tableros, Data Apps y modelos, o administras Wave.

**Lo que puedes hacer en la app, lo puede tu agente. Ni más, ni menos.** El alcance sale de tu rol en la empresa, no del plugin: el servidor solo muestra las tools que puedes usar. Con una conexión de solo lectura no ves las de escritura aunque tu rol las tenga.

## Por qué Wave

- **Cero SQL.** Tus preguntas en castellano. Wave traduce a tu modelo semántico y te devuelve la respuesta.
- **Tus métricas, no estimaciones.** Un solo número, una sola verdad: la cifra del tablero publicado, o un cálculo sobre el mismo modelo, siempre diciendo cuál de los dos es.
- **Comparaciones y tendencias en un click.** Q1 vs Q1, top-N, outliers, year-over-year — sin armar tablas.
- **Recomendaciones gerenciales.** No solo "qué pasó", también "dónde enfocar al equipo este mes".
- **Construir con gobierno.** Cada escritura deja una versión con tu identidad y una nota de cambio, se revisa antes de publicar y se deshace desde el historial.

## Qué ve cada perfil

`wave_whoami` te dice tus empresas, tu alcance y qué puedes hacer.

| Perfil | Qué puedes hacer | Cómo se otorga |
|---|---|---|
| Visor | Preguntar sobre tus datos y leer tus tableros y Data Apps publicados. | Un rol con acceso a contenido en «Áreas y accesos». |
| Editor | Lo anterior, más crear y editar tableros y Data Apps, revisarlos y deshacer. | «Puede editar» por tablero o Data App en el rol. |
| Autor de modelo | Lo anterior, más editar los modelos que tu rol autoriza, reconocer el warehouse de sus bases en agregados, crear vistas sobre sus tablas, fijar la seguridad, la frescura y las doradas, y firmar el sello. El admin de un área además crea modelos en la suya. | «Puede editar» por modelo, o administrar un área. |
| «Todo el contenido» | Lo anterior, más publicar y aprobar, audiencias, envíos, contexto y ontología, SQL de solo lectura sobre el warehouse de la empresa, vistas y MVs, borrar, purgar la caché, repartir los modelos entre áreas, alertas de datos, rutinas y feedback a Datawalt. | Permiso explícito por persona y empresa, que da «Accesos». |

## Qué puedes preguntar

- "¿Cuánto vendí en marzo?"
- "Compara Q1 2026 vs Q1 2025."
- "¿Qué cliente compró más este trimestre?"
- "Top 10 productos por margen."
- "¿Dónde debería enfocar al equipo comercial este mes?"
- "¿Qué pasó con la tasa de conversión la semana pasada?"
- "¿Qué dice el tablero comercial de este mes?"
- "Reconstruye el tablero de tesorería aquí."

## Tus tableros, también fuera de Wave

Si el número que preguntas ya está publicado en un tablero que puedes ver, Wave lo lee de ese widget, con los filtros que le puso su autor, y te dice de qué tablero, pestaña y sección viene: la misma cifra que ves en pantalla, no un recálculo. Y puedes pedir un tablero completo: su estructura y los valores de cada widget, con tus filtros, para reconstruirlo en Claude Code o en cualquier otro host.

## Skills incluidas

| Skill | Para qué |
|---|---|
| **`wave-ask`** | Punto de entrada para conversación con tus datos. Cinco modos según la pregunta: cerrado (un número puntual, leído primero del widget ya publicado), comparativo (tendencias, top-N, variaciones, outliers), prescriptivo (recomendaciones accionables priorizadas), descubrimiento (qué métricas y tableros tienes disponibles) y tablero (leer o reconstruir un tablero completo fuera de Wave). |
| **`wave-build`** | Crear y editar tableros y Data Apps: pedir un tablero, editar un widget sin reenviar el tablero, revisar con `wave_check` y `wave_render_check` antes de decir «listo», nota de cambio, deshacer y publicar según el modo de tu empresa. |
| **`wave-model`** | Autoría del modelo: proponer una medida o un join como cambio al modelo, aplicarlo con operaciones pequeñas o en una rama, assertions, cuadratura, doradas, seguridad y frescura, y firmar el sello. |
| **`wave-admin`** | Administrar Wave con «Todo el contenido»: publicar, audiencias, envíos a gente sin cuenta, contexto y ontología, áreas de los modelos, caché, alertas, rutinas, feedback, uso y cuotas. |
| **`wave-modelar-warehouse`** | Un modelo nuevo desde el warehouse: inventario de lo no modelado, grano y claves, hechos y dimensiones, joins medidos, vistas y MVs, e importarlo en su área. |

## Autenticación

El plugin se conecta al servidor MCP de Wave en `https://mcp.datawalt.app` y autentica con **OAuth 2.1 + PKCE** contra Cognito. **No necesitas configurar tokens ni variables de entorno**: la primera vez que uses el plugin, Claude Code abre tu navegador para que inicies sesión con tu cuenta Datawalt; el access token se guarda de forma segura y se refresca automáticamente.

## Instalación

```
/plugin install ./plugins/wave
```

Una vez instalado, valida:

- `/mcp` debe listar el conector **Wave**.
- `/skill` debe listar `wave-ask`, `wave-build`, `wave-model`, `wave-admin` y `wave-modelar-warehouse`.

## Primera consulta

Abre Claude Code y prueba alguna de estas:

- "¿Con qué cuenta estoy conectado?"
- "¿Qué puedo consultar?"
- "¿Cuánto vendí en marzo?"
- "Compara Q1 2026 vs Q1 2025."
- "¿Dónde debería enfocar al equipo comercial este mes?"
- Con «Puede editar»: "Agrega al tablero comercial un KPI de margen por canal."
- Como autor: "Falta el margen bruto en el modelo; propónmelo."

Si tu cuenta tiene acceso a varias empresas, Wave **no elige una por ti**: te pedirá el subdominio de la empresa (ej: `miempresa`) antes de responder. Puedes evitar la pregunta agregando `?domain=miempresa` al final de la URL del servidor Wave en tu `.mcp.json`.

## Soporte

Contacta al administrador de Wave en tu empresa o al equipo Datawalt en [datawalt.cl](https://datawalt.cl).

---

<p align="center"><sub>Wave by <a href="https://datawalt.cl">Datawalt</a> · Datos que hablan tu idioma.</sub></p>
