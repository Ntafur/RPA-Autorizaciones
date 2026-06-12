# CASO 1 — Consulta nocturna de autorizaciones en portal Compensar

**Prompt del usuario:** "Necesito automatizar la consulta de estados de autorización en el portal de Compensar. Tengo un Excel con números de autorización pendientes que se actualiza a diario en SharePoint. El portal es de esos viejos tipo JSF donde los selectores se dañan. Quiero que corra solo todas las noches sin que nadie esté conectado y que al final me llegue un resumen por correo. Diséñame el flujo completo."

---

## 1. Diagrama del proceso

```mermaid
flowchart TD
    subgraph CLOUD["☁️ Power Automate Cloud"]
        A[Trigger: Recurrence<br/>diario 10:00 PM hora Colombia] --> B[Obtener filas del Excel<br/>en SharePoint - List rows]
        B --> C{¿Hay autorizaciones<br/>pendientes?}
        C -- No --> Z1[Terminar sin acción]
        C -- Sí --> D[Select: construir JSON<br/>con números de autorización]
        D --> E[Run a flow built with<br/>Power Automate Desktop<br/>modo: Unattended]
    end

    subgraph PAD["🖥️ Power Automate Desktop - máquina registrada"]
        E --> F[Abrir Chrome y<br/>login portal Compensar]
        F --> G{¿Login OK?}
        G -- No --> H[Retornar ResultadoJson<br/>estado: ERROR_LOGIN]
        G -- Sí --> I[LOOP por cada<br/>autorización]
        I --> J[Inyectar JS: escribir número<br/>por sufijo de ID JSF]
        J --> K[Enviar consulta]
        K --> L{¿Mensaje de error<br/>en página?}
        L -- Sí --> M[Registrar: autorización<br/>con error + mensaje]
        L -- No --> N[Leer estado vía JS<br/>y registrar resultado]
        M --> O{¿Errores consecutivos > 5?}
        N --> O
        O -- Sí --> P[Abortar lote:<br/>retornar parciales]
        O -- No --> I
        I -- Fin de lista --> Q[Retornar ResultadoJson<br/>con todos los resultados]
    end

    subgraph CLOUD2["☁️ Power Automate Cloud - continuación"]
        Q --> R[Parse JSON del resultado]
        P --> R
        H --> R
        R --> S[Actualizar filas del Excel<br/>con estado consultado]
        S --> T[Send an email V2:<br/>resumen HTML con totales]
        T --> U[Fin]
    end

    style CLOUD fill:#e8f4fd
    style PAD fill:#fdf3e8
    style CLOUD2 fill:#e8f4fd
```

---

## 2. Decisión de arquitectura

**Híbrido (Cloud orquesta → PAD ejecuta).** El disparador (horario nocturno) y los datos (Excel en SharePoint) viven en la nube, pero el portal de Compensar es UI legacy JSF sin API, lo que exige PAD. La ejecución sin nadie conectado requiere modo **unattended** vía Machine Runtime, y orquestar desde Cloud regala historial de ejecuciones, reintentos y notificación de fallos sin construir nada extra.

---

## 3. Documento técnico

### Flujo Cloud — "Consulta nocturna autorizaciones Compensar"

| # | Acción (nombre exacto) | Configuración clave | Variables/Salidas | Manejo de errores |
|---|---|---|---|---|
| 1 | **Recurrence** | Frecuencia: Day, a las 22:00. Zona: SA Pacific Standard Time | — | — |
| 2 | **List rows present in a table** (Excel Online Business) | Sitio SharePoint + libro + tabla `tblPendientes`. Filtro: solo filas con `Estado = 'Pendiente'` (Filter Query: `Estado eq 'Pendiente'`) | `value` (array de filas) | Retry policy por defecto |
| 3 | **Condition** | `length(outputs('List_rows_present_in_a_table')?['body/value'])` is greater than 0 | — | Rama No → terminar |
| 4 | **Select** | From: filas; Map: `{ "numAutorizacion": item()?['NumAutorizacion'] }` | `body('Select')` | — |
| 5 | **Run a flow built with Power Automate Desktop** | Desktop flow: `ConsultaCompensar`. Run mode: **Unattended**. Input `ListaJson`: `string(body('Select'))` | Output: `resultadojson` | Timeout: 2 h (Settings). Envolver pasos 5-8 en Scope "Try" |
| 6 | **Parse JSON** | Content: salida `resultadojson`. Schema: generar desde ejemplo `{"estado":"OK","procesados":0,"resultados":[{"numAutorizacion":"","estado":"","mensaje":""}]}` | propiedades tipadas | — |
| 7 | **Apply to each** sobre `resultados` → **Update a row** (Excel) | Key Column: `NumAutorizacion`; actualizar `Estado` y `Observacion` | — | Concurrencia: 1 (escritura a Excel) |
| 8 | **Send an email (V2)** | Para: tu correo. Asunto con fecha Colombia. Cuerpo HTML con totales y tabla de errores | — | — |
| 9 | **Scope "Catch"** | Configure run after del Try: has failed, has timed out | `result('Try')` para extraer el error | Correo de alerta de fallo |

### Flujo PAD — "ConsultaCompensar"

| # | Paso | Acción PAD | Detalle | Errores |
|---|---|---|---|---|
| 1 | Recibir entrada | Variable de entrada `ListaJson` (texto) | Definir en panel Variables → Input | — |
| 2 | Parsear lote | Convert JSON to custom object | → `%Lote%` | Si falla → salida ERROR_FORMATO |
| 3 | Abrir portal | Launch new Chrome | URL del portal Compensar | ON ERROR: 2 reintentos, delay 5 s |
| 4 | Login | Subflujo `Login` | Credenciales desde CyberArk/Credential Manager de Windows (acción Get credential), nunca en duro | Si falla → salida ERROR_LOGIN |
| 5 | Bucle | LOOP FOREACH sobre `%Lote%` | BLOCK por registro (un fallo no tumba el lote) | Contador errores consecutivos, freno en 5 |
| 6 | Escribir nº autorización | Run JavaScript function on web page | Selector por sufijo `[id$=':txtNumAutorizacion']` + eventos change/blur (JSF) | Retorno NO_ENCONTRADO → registrar y continuar |
| 7 | Consultar | Click via JS (`elemento.click()`) | Botón por sufijo de ID estable | — |
| 8 | Diagnóstico post-envío | Run JavaScript: ¿hay `.iceMsgsError`/`.ui-messages-error`? | Retorna JSON `{estado, mensaje}` | — |
| 9 | Leer resultado | Run JavaScript: extraer estado de la autorización del DOM re-renderizado | Esperar re-render con Wait for web page content | — |
| 10 | Acumular | Append a lista `%Resultados%` | numAutorizacion, estado, mensaje, timestamp | — |
| 11 | Salida | Variable de salida `ResultadoJson` | `Convert custom object to JSON` del acumulado | — |

**Selectores a capturar en el portal real (no viajan en el Robin):** campo número de autorización, botón consultar, contenedor de resultado, contenedor de mensajes de error. Estrategia: editar cada selector en el repositorio de elementos a CSS por sufijo (`[id$=':idEstable']`) — capturar primero con la grabadora y reemplazar el ID completo JSF.

---

## 4. Código

### 4a. Expresiones Cloud listas para pegar

- Filtro de filas pendientes (Filter Query de List rows): `Estado eq 'Pendiente'`
- Input al desktop flow: `string(body('Select'))`
- Asunto del correo: `concat('Resumen autorizaciones Compensar — ', convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time','yyyy-MM-dd'))`
- Total procesados en el cuerpo: `body('Parse_JSON')?['procesados']`
- Tabla HTML de errores: acción **Create HTML table** con From: `body('Parse_JSON')?['resultados']` filtrado antes con Filter array `@not(equals(item()?['estado'], 'OK'))`
- Mensaje de error en el Catch: `string(result('Try'))` (o filtrar por status Failed para el mensaje limpio)

### 4b. Script Robin del flujo PAD (pegar en Main; crear subflujo `Login` aparte)

> Nota: las acciones de clic/espera que dependen de selectores del repositorio se entregan como JS o como instrucción. Validar nombres de acción contra tu versión de PAD antes de dar por bueno el pegado.

```
Variables.ConvertJsonToCustomObject Json: %ListaJson% ConvertedObject=> Lote
SET Resultados TO %'[]'%
SET ErroresConsecutivos TO 0
WebAutomation.LaunchChrome.LaunchChrome Url: $'''https://URL-PORTAL-COMPENSAR''' WindowState: WebAutomation.BrowserWindowState.Maximized ClearCache: False ClearCookies: False Timeout: 60 BrowserInstance=> Browser
    ON ERROR RETRIES 2 DELAY 5
    END
CALL Login
LOOP FOREACH CurrentItem IN %Lote%
    BLOCK
        WebAutomation.ExecuteJavascript BrowserInstance: %Browser% Javascript: $'''function ExecuteScript() {
            var campo = document.querySelector("[id$=\\':txtNumAutorizacion\\']");
            if (!campo) { return "NO_ENCONTRADO"; }
            campo.value = "%CurrentItem.numAutorizacion%";
            campo.dispatchEvent(new Event("change", { bubbles: true }));
            campo.dispatchEvent(new Event("blur", { bubbles: true }));
            return "OK";
        }''' Result=> JsCampo
        IF %JsCampo% = $'''NO_ENCONTRADO''' THEN
            SET ErroresConsecutivos TO %ErroresConsecutivos + 1%
            Variables.AddItemToList Item: $'''{"numAutorizacion":"%CurrentItem.numAutorizacion%","estado":"ERROR","mensaje":"Campo no encontrado"}''' List: %Resultados%
            CONTINUE
        END
        WebAutomation.ExecuteJavascript BrowserInstance: %Browser% Javascript: $'''function ExecuteScript() {
            var btn = document.querySelector("[id$=\\':btnConsultar\\']");
            if (!btn) { return "NO_ENCONTRADO"; }
            btn.click();
            return "OK";
        }''' Result=> JsBoton
        WAIT 3
        WebAutomation.ExecuteJavascript BrowserInstance: %Browser% Javascript: $'''function ExecuteScript() {
            var err = document.querySelector(".iceMsgsError, .ui-messages-error");
            if (err && err.textContent.trim().length > 0) {
                return JSON.stringify({estado: "ERROR", mensaje: err.textContent.trim()});
            }
            var res = document.querySelector("[id$=\\':lblEstadoAutorizacion\\']");
            if (res) {
                return JSON.stringify({estado: "OK", mensaje: res.textContent.trim()});
            }
            return JSON.stringify({estado: "ERROR", mensaje: "Sin resultado visible"});
        }''' Result=> JsResultado
        Variables.ConvertJsonToCustomObject Json: %JsResultado% ConvertedObject=> Desenlace
        IF %Desenlace.estado% = $'''OK''' THEN
            SET ErroresConsecutivos TO 0
        ELSE
            SET ErroresConsecutivos TO %ErroresConsecutivos + 1%
        END
        Variables.AddItemToList Item: $'''{"numAutorizacion":"%CurrentItem.numAutorizacion%","estado":"%Desenlace.estado%","mensaje":"%Desenlace.mensaje%"}''' List: %Resultados%
        IF %ErroresConsecutivos% > 5 THEN
            EXIT LOOP
        END
    END
END
SET ResultadoJson TO $'''{"estado":"OK","procesados":%Resultados.Count%,"resultados":%Resultados%}'''
WebAutomation.CloseWebBrowser BrowserInstance: %Browser%
```

> El `WAIT 3` tras el clic es un espaciador mínimo: el paso correcto es esperar la re-renderización ICEfaces verificando la aparición del resultado (el JS de diagnóstico ya lo cubre; si el portal es lento, subir a un bucle corto de reintento del JS de diagnóstico).

---

## 5. Guía de ejecución

**Prueba local (attended primero):**
1. Corre el flujo PAD desde el diseñador con un `ListaJson` de prueba de 2-3 autorizaciones (botón Run, o F10 paso a paso en los JS).
2. Captura los 4 selectores reales del portal y ajusta los sufijos de ID en los JS (`:txtNumAutorizacion`, `:btnConsultar`, `:lblEstadoAutorizacion` son nombres de ejemplo — inspecciona el portal con F12 y usa los sufijos reales).
3. Prueba el flujo Cloud con "Test → Manually" apuntando a un Excel de prueba.

**Despliegue unattended:**
1. Registra la máquina en **Power Automate Machine Runtime** en el MISMO entorno del flujo Cloud.
2. Crea la conexión "Directly to machine" con credenciales de **Windows** (no M365). Documenta cuándo expira esa contraseña — es la causa #1 de fallos sorpresivos.
3. Verifica que nadie deje sesión abierta en esa máquina de noche (bloquea la sesión unattended).
4. Corre una prueba real en modo Unattended antes de declararlo listo: la resolución de la sesión desatendida puede cambiar el comportamiento del portal.

**Monitoreo:**
- El Scope Catch del flujo Cloud te avisa por correo si el lote falla completo.
- Revisa el historial de ejecuciones (28 días) la primera semana.
- Lo primero que se va a romper: selectores tras un cambio del portal de Compensar, y la contraseña de Windows de la conexión. El JSON de resultados con mensajes de error te dirá cuál de los dos fue.

**Licenciamiento:** modo Unattended requiere el add-on de RPA desatendido además de la licencia premium. Verifica con tu administrador de Power Platform antes de prometer la puesta en producción.
