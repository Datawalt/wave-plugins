---
name: wave-modelar-warehouse
description: Entiende un warehouse antes de modelarlo, con las tools de reconocimiento en vez de SQL a mano — inventario de lo que no está modelado, describir las tablas candidatas en una llamada, medir el grano y la clave de cada una, separar hechos de dimensiones, validar cada join con su cardinalidad real, crear la vista o MV que el modelo necesita, y proponer el modelo con supuestos explícitos e importarlo. Úsala cuando la persona diga "modela este warehouse", "qué tablas hay que no estén en el modelo", "¿este join duplica?", "cuál es la clave de esta tabla", "crea un modelo para esta área" o arranque un modelo nuevo para una empresa.
metadata:
  mcp-server: wave
  version: 1.2.0
---

# wave-modelar-warehouse

Modelar un warehouse a ciegas cuesta diez consultas por tabla y una cuadratura que
no cierra al final. Esta skill lo hace en orden, con las cuatro tools de
reconocimiento que devuelven el dato estructurado y en una llamada:

| Pregunta | Tool |
|---|---|
| ¿Qué hay, qué se cargó y cuándo? ¿Qué no está modelado? | `wave_warehouse_inventory` |
| ¿Qué tiene esta tabla: tipos, nulos, distintos, fechas, claves candidatas? | `wave_profile({target:'table'})` |
| ¿Esta clave es única? ¿Cuánto duplica? | `wave_profile({target:'keys'})` |
| ¿Este join es N:1 o multiplica? ¿Cuántas filas quedan sin pareja? | `wave_join_check` |

Las cuatro corren sobre tablas crudas: no pasan por el RLS del modelo. Lo que ves
depende de tu rol, y el servidor solo te muestra las tools que puedes usar:

- **«Todo el contenido» de la empresa** (o el staff de Datawalt): todas las bases del
  warehouse de la empresa, con valores (muestras, min/max, duplicados más repetidos;
  solo agregados si la empresa enmascara datos personales). Lo que la tool no
  responde se cierra con `wave_run_sql`, en solo lectura.
- **Admin de un área o autor de un modelo**: agregados, y solo en las bases donde tus
  modelos ya tienen tablas. No tienes `wave_run_sql`: lo que el agregado no responde
  se mide con `wave_profile` y `wave_join_check`, o se pide a quien tiene «Todo el
  contenido».
- **Solo lectura**: no ves estas tools. Puedes leer los modelos con `wave_schema`; para
  modelar, pide el permiso a quien administra Wave en tu empresa.

Está pensada para el modelo NUEVO. Para extender un modelo que ya existe, el recorrido
corto está en la skill `wave-model`.

## Pre-flight

1. `wave_whoami` → tu alcance, `companies[]` y `companyRequired`. Con varias
   empresas, toda llamada lleva `company`.
2. `wave_list({target:"semantic_layers"})` → qué modelos ya existen y su
   `DataSource.id`, el `dataSourceId` de las demás llamadas. Un modelo existente se
   extiende; no se duplica. Si la empresa todavía no tiene modelos, la conexión al
   warehouse se configura en la app, no desde el agente: pide el `dataSourceId` a
   quien la configuró. Si el data source es `por_usuario`, el warehouse filtra por tu
   credencial: lo que no ves, no existe para este modelo.
3. Anota lo que vas midiendo (tablas, granos, joins, supuestos) en la conversación o
   en el pedido (`wave_pedido`): es lo que muestras en el paso 6.

## El recorrido

### 1. Inventario: qué hay y qué falta modelar

```json
wave_warehouse_inventory({ dataSourceId, unmodeledOnly: true, minRows: 1, limit: 300 })
```

- `unmodeledOnly` deja solo lo que ninguna fuente de un modelo activo toca; `minRows`
  saca lo vacío. Sin filtros, el inventario entero ordena lo más viejo primero: una
  tabla que dejó de cargar no se modela, se reporta.
- Agrupa por base (`database`) y por prefijo de nombre: el ERP suele dejar familias
  (`oinv`/`inv1`, `ordr`/`rdr1`). Anota la familia, no la tabla suelta.
- `freshness: never_materialized` es un hallazgo para quien carga los datos, no una
  candidata.
- El barrido se cachea 5 minutos: si acabas de crear una tabla, espera o pide `ddl`.

### 2. Describir las candidatas en una llamada

```json
wave_profile({ target: "table", dataSourceId, tables: ["ventas.pedidos", "ventas.detalle_pedidos", "maestros.clientes"] })
```

Hasta 10 tablas por llamada; acota con `columns` si una tabla es muy ancha (entran
las primeras 40). Por tabla lee, en este orden:

- **`rows`** y **`dateRange`**: el tamaño y el período que cubre. Un fact sin columna
  de fecha es una foto, no un historial.
- **`candidateKeys`**: columnas cuyos distintos cubren todas las filas, sin nulos. Si
  no hay ninguna, el grano es compuesto o la tabla tiene duplicados; lo decide el
  paso 3.
- **`numbersStoredAsText`**: montos o cantidades guardados como texto. Van al cube
  con `toFloat64OrNull(...)` (o el cast del motor) y a la lista de supuestos.
- Por columna: `nullPct` alto en una clave foránea anticipa filas sin pareja en el
  join; `distinct` chico en una columna de texto es una dimensión degenerada que
  puede vivir en el fact; `min`/`max` de una fecha dice si hay fechas futuras o
  basura (`1900-01-01`).

Los distintos son aproximados (`distinctApprox: true`); para decidir una clave, el
paso 3 los mide exactos.

### 3. Grano y clave de cada tabla

```json
wave_profile({ target: "keys", dataSourceId, tableName: "ventas.detalle_pedidos", keyColumns: ["pedido_id", "linea"] })
```

- `unique: true` con `rowsWithNullKey: 0` es el grano. Declara `entities.primary` del
  cube con esas columnas.
- `duplicateRows > 0`: mira `topDuplicates`. Dos filas idénticas son una carga
  repetida (se reporta, no se modela encima); dos filas distintas con la misma clave
  son un grano más fino que el que creías (agrega la columna que las distingue y
  vuelve a medir).
- Una tabla que no tiene clave única con ninguna combinación razonable no es una
  dimensión: o es un fact, o es una vista que ya agrega.

### 4. Hechos y dimensiones

Con el grano de cada tabla:

- **Hecho** (fact): grano = un evento o una línea (pedido, línea, movimiento,
  lectura), tiene fecha y montos o cantidades. Una medida por hecho, en el cube que
  lo produce.
- **Dimensión**: grano = una entidad (cliente, producto, sucursal, fecha), clave única,
  atributos descriptivos. Vive una vez y se comparte.
- Lo que tiene clave única pero también montos (un maestro con saldo) es una foto:
  cube con medidas `semi_additive` o una decisión explícita de no sumar en el tiempo.

### 5. Validar cada join con su cardinalidad real

```json
wave_join_check({ dataSourceId, left: "ventas.detalle_pedidos", right: "maestros.productos", on: [{ left: "producto_id", right: "id" }] })
```

Siempre con el hecho en `left` y la dimensión en `right`:

- `cardinality: many_to_one` y `fanOut <= 1` es el join sano: `suggestedRelationship`
  va tal cual al `joins` del cube del hecho.
- `fanOut > 1` o `many_to_many`: el join multiplica. No se declara. O la dimensión
  tiene duplicados (vuelve al paso 3 sobre `right`), o la clave es compuesta
  (agrega columnas a `on`), o falta una tabla puente.
- `unmatchedLeftPct > 0`: filas del hecho sin dimensión. Con `LEFT` quedan sin
  atributo, con `INNER` desaparecen de las sumas. Decide y anótalo como supuesto;
  `unmatchedLeftSample` te da las claves para preguntar a quien conoce el dato.
- `unmatchedRightPct` alto en una dimensión es normal (clientes sin ventas); en un
  hecho contra otro hecho no lo es.

### 6. Proponer con supuestos explícitos

Antes de escribir YAML, muestra a la persona:

- las tablas elegidas y las descartadas con su motivo (vacías, sin cargar, sin
  clave, duplicadas);
- el grano de cada cube y su `entities.primary`;
- cada join con su cardinalidad medida y `fanOut`;
- los supuestos: columnas de texto convertidas a número, filas sin pareja, fechas
  fuera de rango, familias del ERP que se unieron en una vista.

Las cifras medidas van a la conversación o al pedido, nunca a `description` ni
`ai_context` del modelo (cero cifras del dato en metadata).

### 7. Importar

1. `wave_validate_semantic_layer({ yaml, dataSourceId })`: con `dataSourceId` corre
   el preflight de fuentes y el compile-smoke contra el warehouse.
2. Modelo nuevo: `wave_import_semantic_layer({ yaml, dataSourceId, changeNote, areaId })`.
   El área decide quién administra el modelo. «Todo el contenido» lo crea en cualquier área
   (sin `areaId` queda en «Directorio») y después lo mueve con `wave_model_area`
   (`action: get` muestra su área y las de la empresa, `set` lo mueve). Quien administra un área lo crea en
   la suya; si administra varias, el error del import le lista cuáles.
   Modelo existente: `wave_branch_create` + `wave_branch_save` del YAML completo +
   `wave_branch_publish`, para que los tableros que dependen pasen por el gate retro.
3. `wave_model_assertions` con al menos una assertion por hecho (el margen no es
   negativo, las unidades no superan el stock) y `wave_check` con `data: true` sobre
   los tableros, antes de dar el modelo por listo.

### 8. Una vista o MV que el modelo necesita

Si el cruce o el pre-cálculo no cabe en el modelo y hace falta una vista o una MV en el
ClickHouse de la empresa, `wave_warehouse_view({ sql })` la crea, la reemplaza o la borra
(una sola sentencia `CREATE [OR REPLACE] [MATERIALIZED] VIEW`, `DROP VIEW` o
`ALTER TABLE <mv> MODIFY QUERY`). La tiene quien edita un modelo de la empresa o tiene
«Todo el contenido». Quien solo edita modelos lee tablas que ya son fuente de modelos que
ve: si rebota por una tabla ajena, esa tabla primero tiene que entrar a un modelo suyo. Prueba
la consulta con una lectura antes de escribir (`wave_run_sql` con «Todo el contenido»; si no
lo tienes, `wave_profile` sobre las tablas que lee), y cita el pedido en la conversación: la
escritura queda auditada a tu nombre.

Una MV es una decisión de rendimiento: créala cuando una consulta medida lo justifica, y
después fija su SLA con `wave_frescura` para que un refresco caído avise al responsable
del modelo.

## Anti-patterns

- Describir tablas con `wave_run_sql` una columna a la vez cuando `target:'table'`
  las trae todas.
- Seguir sin decirlo cuando tu rol no alcanza: si falta una tool, di quién la tiene en
  tu empresa en vez de rodearla.
- Declarar un join sin `wave_join_check`: el gate de fan-out del import solo corre
  si el cube destino declara `entities.primary`, y un join que multiplica compila
  limpio.
- Tomar `rows` del inventario como conteo exacto en una tabla `Replacing*`: es un
  techo (`rowsApprox`); el exacto sale de `target:'keys'`.
- Modelar una vista sin mirar sus tablas base: `unmodeledOnly` cuenta la vista como
  modelada, no sus tablas, y la frescura de la vista es la de ellas.
- Poner los distintos, los rangos o los porcentajes medidos en la metadata del
  modelo.
