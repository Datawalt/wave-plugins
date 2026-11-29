---
name: wave-admin
description: Administrar Wave en tu empresa desde el agente, con «Todo el contenido» de la empresa. Cubre publicar y despublicar tableros y Data Apps, auditar qué ve cada rol y si una audiencia está lista, programar envíos por correo a gente sin cuenta con recorte declarado por destinatario, mantener el contexto de empresa y la ontología que reciben Wavy y los informes, repartir los modelos entre áreas, borrar y purgar la caché, atender las alertas de datos, diagnosticar las rutinas de Wavy, mandar feedback a Datawalt, y dónde se leen el uso y las cuotas del plan. Úsala cuando la persona diga "publica este tablero", "quién ve el tablero X", "manda esto por correo cada lunes", "que cada gerente reciba solo lo suyo", "actualiza el contexto de la empresa", "arma la ontología de la empresa", "pasa este modelo al área comercial", "qué alertas hay", "por qué falló la rutina" o "cuánto llevamos de la cuota".
metadata:
  mcp-server: wave-client
  version: 1.1.0
---

# wave-admin

Administrar Wave es tener «Todo el contenido» de la empresa, un permiso explícito
por persona y por empresa: publica y aprueba, borra, reparte los modelos entre
áreas, mantiene el contexto de la empresa y lee el uso. Los permisos («Puede
editar», la autoría de un modelo, administrar un área) los otorga «Accesos» o el
admin del área en la app. Lo que puedes hacer depende de tu rol: el servidor solo
te muestra las tools que puedes usar, así que si una de las que nombra esta skill
no está en tu lista, no es tuya; dilo y di quién la tiene. Administrar **no** salta el RLS: el admin ve
los datos que su rol le permite, igual que cualquiera. Todo lo que hace queda en la
Auditoría de la empresa con su identidad, y cuando el equipo de Datawalt entra a
dar soporte, su sesión aparece ahí marcada como tal.

## Reglas

- **Publicado es visible.** Publicar vuelve un tablero o una Data App visible para
  la audiencia asignada por rol. El estado se cambia desde el plugin; la
  **audiencia** (qué rol ve qué) y los **permisos** («Puede editar», autoría de un
  modelo, el propio permiso de admin) se otorgan en la app, en «Áreas y accesos»
  y en el editor de roles. Nunca desde el plugin: si la persona lo pide, dile
  dónde se hace.
- **Lo destructivo se confirma con el impacto a la vista.** Despublicar detiene las
  rutinas y envíos que salen de ese tablero; pausar un envío deja gente sin su
  correo. `wave_delete` borra un modelo o un tablero de forma reversible
  (re-importarlo lo reactiva), pero borrar un modelo apaga todos sus tableros:
  nómbralos antes de confirmar.
- **Permisos explicados.** Cuando algo no se puede, di quién puede y a quién
  pedirlo. Nunca «no está disponible» a secas.
- **Español neutro.** Tuteo o formas impersonales.

## Publicar y despublicar

1. `wave_whoami` dice tu scope, la empresa y `governanceMode`.
2. **Modo estricto** (`strict`): los editores solicitan la publicación desde la
   app y la cola «Pendientes de aprobación» vive en «Administración de Wave →
   Contenido». Ahí el admin abre el tablero con «Ver como» el rol destino y
   aprueba o devuelve con un comentario; aprobar publica y asigna la audiencia
   propuesta. El plugin publica lo que ya está aprobado o lo propio.
3. **Modo legado** (`legacy`): `wave_access({action:"publish", dashboardId})`, o
   `informeId` para una Data App; `action:"unpublish"` lo devuelve a borrador.
4. Antes de publicar, pide que el tablero esté revisado (`wave_check` y
   `wave_render_check`, skill `wave-build`). Antes de despublicar,
   `wave_automation({action:"list"})` para ver qué envíos salen de ese tablero y
   decirlo antes de confirmar.
5. Dos sellos, uno no implica el otro: «Aprobado por el admin» lo pone quien
   aprueba la publicación; «Certificado» lo firma con `wave_certify` quien puede
   editar la pieza, cuando cumple sus condiciones (skill `wave-model`).

## Audiencias por rol

- `wave_access({action:"list", roleId})` audita qué tableros, Data Apps y
  maestros ve un rol y con qué `canEdit`. El `roleId` sale del editor de roles de
  la app o de `wave_list({target:"roles"})`.
- `wave_access({action:"readiness", roleId, dashboardId})` responde, antes de un
  lanzamiento o un taller, si las personas del rol pueden hacer cada actividad
  (ver el tablero, preguntar a Wavy, recibir rutinas y envíos, usar la Data App,
  escribir en el maestro), con el bloqueo y su arreglo, y quién nunca entró.
- Otorgar o quitar audiencia, «Puede editar» o la autoría de un modelo: en la
  app, «Áreas y accesos → rol → Tableros / Data Apps / Modelos». El cambio queda
  en la auditoría de accesos.

## Envíos a externos con recorte declarado

Un envío programado es el canal que sale hacia afuera de la plataforma: la
jefatura que solo quiere el número del mes, el vendedor que debe revisar su
lista, la contraparte sin cuenta. Detalle completo en
`wave_describe({kind:"feature", id:"envios-programados"})`.

- **Crear**: `wave_automation({action:"create", name, waveDashboardId,
  cronExpression, timezone, recipients, config})`. `cronExpression` son los cinco
  campos del cron (`"0 9 * * 1"` = lunes a las 9); `config.tabs` acota las
  pestañas; `config.formats.html: true` compone el tablero dentro del correo con
  el Excel adjunto, el formato que alguien sin cuenta puede leer; `link` solo es
  un callejón sin salida para quien no tiene cuenta.
- **Identidad**: para destinatarios sin cuenta, `config.identityMode:
  "creator"`: el correo lleva lo que ve quien lo crea. Con `"recipient"`, una
  cuenta sin rol sobre el modelo no recibe nada y la corrida queda `PARTIAL`.
- **Recorte declarado por destinatario**: `recipients: [{ email, name, filters:
  [{ filterId, values }] }]`. `filterId` es el id de un **filtro del tablero**
  (sale de `wave_dashboard({action:"describe"})` como `filterMap`), no el nombre
  de una dimensión. Un widget que no responde a ese filtro **se omite del
  correo** en vez de viajar sin recortar, y la corrida lo dice: si hay omitidos,
  el tablero necesita ese filtro cableado (pedido para quien lo edita) o el
  widget sale del alcance del envío. Sin cuenta y sin `filters`, el correo llega
  sin contenido; `fullAccess: true` en el destinatario declara que recibe el
  tablero completo a propósito.
- **Una tabla recortada y otra no**: `config.widgetFilters: { [widgetId]: [{
  filterId, values }] }` recorta solo ese widget, encima de los filtros fijos.
  Mismo control: si el widget no responde al filtro, se omite.
- **Respuestas**: `config.replyTo` lleva hasta 5 correos separados por coma; en
  una iteración, `iterate.source.replyToColumn` agrega el de cada fila.
- **Condición**: `config.condition` manda solo cuando una cifra cruza un umbral
  o cambia más de cierto porcentaje.
- **Probar antes de la primera corrida real**: crea el envío contigo como único
  destinatario, dispáralo con `action:"trigger"` y lee lo que llegó; después
  `action:"update"` con los destinatarios reales. Si el servidor te permite
  `trigger` con `dryRun: { asIdentities: [...] }`, la prueba llega solo a tu
  casilla sin tocar a nadie. Un `trigger` sin prueba **manda el correo de
  verdad**.
- **Diagnóstico**: `action:"runs"` trae las últimas corridas con estado
  (`COMPLETED`, `PARTIAL`, `FAILED`, `SKIPPED`), error y logs, sin depender de
  la casilla de nadie. `pause` y `resume` detienen y reanudan.
- **Lo mismo para varios**: `config.iterate` manda un correo por valor de una
  fuente (una dimensión, una tabla del tablero o un maestro con columna de
  correo), cada uno con su recorte. Y una rutina puede no mandar correo y
  guardar una tabla en un maestro (`config.save`).

## Contexto de empresa

Es el texto que Wavy recibe en todas las conversaciones de la empresa, y que leen
las rutinas y los informes: rubro, sociedades, canales, moneda, calendario, cómo
se llaman las cosas. Lo edita el admin también en la app, en Configuración.

1. `wave_company_context({action:"get"})`: el texto vigente y su `updatedAt`.
2. Muestra a la persona el vigente y el propuesto antes de escribir.
3. `wave_company_context({action:"set", text, expectedUpdatedAt})` con el
   `updatedAt` que trajo `get` (o `null` si no había). Si alguien lo cambió entre
   medio, rebota sin escribir y trae el vigente. `previousText` sirve para
   deshacer.
4. Sin cifras del dato: el contexto describe el negocio, no sus números.

## Ontología de la empresa

Es el documento que nombra los conceptos del negocio (cliente, producto, venta,
fecha…), dice cómo se identifica cada uno y cómo se relacionan («{Venta} tiene
{Cliente}»), con sus sinónimos y reglas, y une cada concepto con el cube que lo
representa en cada modelo. Hay una por empresa y vale para todos los modelos.
Wavy, las rutinas y los informes la reciben, y cualquier persona con rol la lee
con `wave_ontology`. Formato completo en
`wave_describe({kind:"feature", id:"ontology"})`.

1. `wave_ontology()`: la vigente y su `version`, o `document: null` si todavía
   no hay.
2. `wave_ontology_draft()`: un borrador desde los modelos activos, que conserva
   lo que ya está escrito. No guarda nada; trae `summary` (qué agregó, qué
   conservó y `suggestions[]` para el modelo) y `basedOnVersion`.
3. Revisa el borrador con la persona: los nombres salen de los cubes, así que
   ajústalos al negocio, y completa sinónimos, la frase de cada relación y las
   reglas. Muéstrale el documento antes de guardarlo.
4. `wave_ontology_update({document, expectedVersion, changeNote})`, con el
   documento completo, la `version` del paso 1 (o `basedOnVersion`; `null` si no
   había) y una nota de qué cambió. Si rebota con `errors[]`, corrige y vuelve a
   mandar; si alguien guardó entre medio, rebota sin escribir y trae la vigente.

Para llevarla a otra herramienta o traerla de ella en YAML de Apache Ossie,
`wave_ontology({format:"ossie"})` la exporta (la ontología y un mapping por
modelo) y `wave_ontology_update({ossie, expectedVersion, changeNote})` la
importa; los sinónimos, el contexto por concepto y los alias no viajan
(`omitted` los lista), así que agrégalos después con `document`.

Reglas:

- Sin cifras del dato: la ontología dice qué es el negocio, no cuánto vale.
- Lo que vale para un solo modelo (qué medida usar, cómo leer una tabla) va en
  ese modelo, no en la ontología. Si chocan, manda el modelo.
- Los nombres de conceptos y relaciones van sin tilde ni espacios (`Cliente`,
  `OrdenDeCompra`); los sinónimos y las frases, como los dice la gente.
- Las `suggestions[]` del borrador son cambios al modelo: pídeselos al autor del
  modelo.

## Operar el contenido de la empresa

- **Áreas**: `wave_model_area({action:"get", semanticLayerId})` muestra el área de
  un modelo y las de la empresa; `action:"set"` lo mueve. Las áreas las crea
  «Accesos» en la administración de la empresa.
- **Warehouse**: `wave_run_sql` en solo lectura (más vistas y MVs) y `wave_preview`
  para mirar filas; modelar desde cero, en la skill `wave-modelar-warehouse`.
- **Antes de cambiar o borrar un campo**: `wave_find_usages` lista los tableros y
  widgets que lo usan.
- **Cifras viejas en pantalla**: `wave_invalidate_cache` purga la caché de un
  tablero, de un modelo o de una Data App.
- **Alertas de datos**: `wave_alert` las agrupa por causa (una tabla que dejó de
  cargar, una regla del modelo en rojo, un tablero), cada una con su responsable.
- **Rutinas de Wavy**: `wave_routine_conversation` lista las corridas recientes de
  la empresa y lee la conversación de una, para ver por qué se portó mal. Cada
  lectura queda registrada.
- **Feedback a Datawalt**: `wave_feedback_submit` cuenta qué te frenó;
  `wave_feedback_status` dice qué pasó con lo que mandaste, y
  `wave_feedback_resolve` marca lo tuyo cuando ya no aplica.

## Uso, cuotas y auditoría

- El uso y las cuotas del plan (tableros, editores, autores, créditos de IA) se
  leen en la app, en «Administración de Wave → Uso y cuotas». Cuando una cuota
  está llena, crear un tablero u otorgar un permiso rebota con el mensaje de qué
  plan la amplía; no hay forma de rodearlo desde el plugin.
- La Auditoría de la app tiene tres pestañas: cambios (versiones de tableros,
  Data Apps y modelos, con autor y nota), accesos (quién otorgó o revocó qué) y
  lecturas (quién corrió qué). Cada llamada de un agente, incluida la tuya, queda
  registrada con su tool y su identidad.
- El historial de una pieza en particular: `wave_versions({target, id})`.

## Al cerrar

Corto: qué publicaste o despublicaste, qué envíos quedaron programados y con qué
recorte, qué cambió en el contexto o en la ontología, y qué queda pendiente en
la app (audiencias por asignar, permisos por otorgar, aprobaciones en cola).

## Anti-patterns

- Publicar sin revisión, o en modo estricto sin pasar por la cola de aprobación.
- Despublicar sin decir qué rutinas y envíos se detienen.
- Disparar un envío «para probar» con los destinatarios reales.
- `identityMode: "recipient"` para gente sin cuenta.
- Prometer que el plugin otorga audiencias o permisos.
- Borrar un modelo sin decir qué tableros se apagan con él.
- Cifras del dato en el contexto de empresa.
- Decir «no se puede» sin decir quién puede y dónde.
