# Power Automate Cloud — Referencia técnica

## Tabla de contenido
1. Tipos de flujo y triggers
2. Expresiones WDL (Workflow Definition Language)
3. Manejo de correos y adjuntos (patrón de alto uso)
4. Apply to each y concurrencia
5. Manejo de errores (Configure run after + Try/Catch)
6. JSON de acciones y definición del flujo
7. Trampas frecuentes

---

## 1. Tipos de flujo y triggers

| Tipo | Trigger típico | Uso |
|---|---|---|
| Automatizado | "When a new email arrives (V3)", "When an item is created" | Reaccionar a eventos |
| Programado | "Recurrence" | Lotes diarios/horarios |
| Instantáneo | "Manually trigger a flow", botón | Ejecución bajo demanda |

Triggers de correo: usar **trigger conditions** (en configuración del trigger) para filtrar ANTES de consumir una ejecución. Ejemplo — solo correos con adjuntos de cierto remitente:

```
@and(equals(triggerOutputs()?['body/hasAttachments'], true), contains(triggerOutputs()?['body/from'], 'facturacion@'))
```

## 2. Expresiones WDL

Las expresiones van en la barra de fórmulas de cualquier campo. Las más usadas:

- Acceso a datos: `triggerOutputs()?['body/subject']`, `outputs('Nombre_accion')?['body/valor']`, `items('Apply_to_each')?['campo']`, `body('Accion')`
- Texto: `concat()`, `replace()`, `split()`, `substring()`, `toLower()`, `trim()`, `slice()`, `lastIndexOf()`
- Lógica: `if(condicion, siVerdadero, siFalso)`, `equals()`, `and()`, `or()`, `not()`, `empty()`, `coalesce(a, b)`
- Fechas: `utcNow()`, `convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time','yyyy-MM-dd')` (zona horaria de Colombia), `addDays()`, `formatDateTime()`
- Colecciones: `length()`, `first()`, `last()`, `union()`, `join(array, ';')`
- Conversión: `int()`, `string()`, `json()`, `base64()`, `base64ToBinary()`, `decodeBase64()`

Regla de oro: el operador `?` (safe navigation) en accesos a propiedades evita fallos cuando la propiedad no existe (`?['body/attachments']`). Usarlo por defecto.

## 3. Manejo de correos y adjuntos

Patrón completo para reenviar/procesar adjuntos (uno de los casos más comunes y con más trampas):

1. **Trigger** "When a new email arrives (V3)" con `Include Attachments = Yes` y trigger condition por remitente/asunto.
2. Los adjuntos del trigger vienen en `triggerOutputs()?['body/attachments']` — array con `name`, `contentBytes` (base64), `contentType`, `isInline`.
3. **Filtrar adjuntos inline** (firmas, logos incrustados) con una acción **Filter array**:
   - From: `triggerOutputs()?['body/attachments']`
   - Condición: `@equals(item()?['isInline'], false)`
   - Opcional, solo PDF/XML: añadir `@or(endsWith(toLower(item()?['name']), '.pdf'), endsWith(toLower(item()?['name']), '.xml'))`
4. **Reenviar con adjuntos** ("Send an email (V2)"): en Attachments, cambiar a modo array (icono T) y pasar el body del Filter array, **mapeando los campos**: el envío espera `Name` y `ContentBytes` — referenciar `item()?['name']` y `item()?['contentBytes']`. Error clásico: pasar el array del trigger sin mapear → "attachment content reference" inválido o adjuntos vacíos.
   - Si el trigger no trae `contentBytes` (correos grandes), usar "Get attachment (V2)" con `messageId` + `attachmentId` para obtener el contenido real.
5. Para guardar a SharePoint/OneDrive: "Create file" con File Content = `base64ToBinary(item()?['contentBytes'])` cuando la acción espera binario.

## 4. Apply to each y concurrencia

- Cualquier referencia a un campo dentro de un array genera automáticamente un "Apply to each". Si aparecen bucles anidados inesperados, revisar si se puede operar sobre el array completo (Filter array, Select) en lugar de iterar.
- **Select** transforma arrays sin bucle (mapear `name`/`contentBytes` de adjuntos, por ejemplo) — mucho más rápido que Apply to each con Compose adentro.
- Concurrencia: por defecto secuencial (1). Subirla (hasta 50) acelera lotes independientes, pero PROHIBIDO si se usa una variable con "Set variable" dentro del bucle (condición de carrera) — usar "Append to array variable" (es thread-safe) o mantener concurrencia 1.

## 5. Manejo de errores

Patrón Try/Catch con scopes:

1. **Scope "Try"** — la lógica principal.
2. **Scope "Catch"** — configurado con *Configure run after* = "has failed", "has timed out" (y opcionalmente "is skipped") respecto a Try.
3. En Catch: notificar (Teams/correo) incluyendo `result('Try')` (array con los resultados de cada acción del scope — filtrarlo por `Failed` para extraer el mensaje de error real) y el enlace a la ejecución: `concat('https://make.powerautomate.com/environments/', workflow()?['tags']?['environmentName'], '/flows/', workflow()?['name'], '/runs/', workflow()?['run']?['name'])`.
4. Opcional **Scope "Finally"** con run after = todos los estados de Catch.

Reintentos: las acciones tienen *Retry policy* en Settings (default: 4 reintentos exponenciales en errores 408/429/5xx). Para llamadas a sistemas inestables, ajustar ahí antes de construir reintentos manuales.

## 6. JSON de acciones y definición del flujo

- Acciones individuales se pueden copiar como JSON ("Copy to my clipboard" en el menú ⋯ de la acción) y pegar en otro flujo (pestaña "My clipboard" al agregar acción, o Ctrl+V en el diseñador nuevo). Al generar JSON de acción para pegar, respetar la estructura:

```json
{
  "id": "uuid-cualquiera",
  "brandColor": "#007ee5",
  "icon": "https://...",
  "isTrigger": false,
  "operationName": "Filter_array",
  "operationDefinition": {
    "type": "Query",
    "inputs": {
      "from": "@triggerOutputs()?['body/attachments']",
      "where": "@equals(item()?['isInline'], false)"
    },
    "runAfter": {}
  }
}
```

- La definición completa del flujo es exportable como paquete .zip (Solution o paquete legacy); editar el `definition.json` interno es viable pero frágil — preferir entregar acciones individuales + instrucciones de ensamblaje.
- En la práctica, el entregable más útil suele ser: lista ordenada de acciones con nombre exacto + cada expresión WDL lista para pegar en su campo. El JSON completo solo cuando el usuario lo pida o el flujo sea muy grande.

## 7. Trampas frecuentes

- `triggerBody()` vs `triggerOutputs()?['body/...']`: equivalentes, pero mezclarlos dificulta leer el flujo; elegir uno.
- Nombres de acción con espacios se referencian con guion bajo en expresiones: la acción "Filter array" es `body('Filter_array')`.
- Renombrar una acción DESPUÉS de referenciarla rompe las expresiones que la citan por el nombre viejo. Nombrar bien desde el inicio.
- Zona horaria: `utcNow()` es UTC; para fechas de radicación/registro en Colombia, convertir siempre con `convertTimeZone(...,'SA Pacific Standard Time',...)`.
- Límites: 28 días de historial de ejecución por defecto; flujos con trigger de correo pueden demorar hasta el intervalo de sondeo del plan; "Apply to each" tiene tope de items según licencia (5,000 en planes básicos, 100,000 en premium).
- Conexiones: un flujo compartido corre con las conexiones embebidas — verificar de quién es la conexión de Outlook antes de productivizar (riesgo de que corra "como" un usuario que se va de la organización).
