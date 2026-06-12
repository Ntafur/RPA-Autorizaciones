# Power Automate Desktop (PAD) — Referencia técnica

## Tabla de contenido
1. Sintaxis Robin (lo esencial para generar scripts pegables)
2. Variables y tipos
3. Automatización web
4. Inyección de JavaScript (el patrón clave para portales difíciles)
5. Bucles, condicionales y subflujos
6. Manejo de errores
7. Automatización de UI de escritorio
8. Trampas frecuentes

---

## 1. Sintaxis Robin

PAD almacena los flujos en **Robin**, un lenguaje textual. Cualquier bloque de acciones copiado en el diseñador (Ctrl+C) se convierte en texto Robin, y viceversa: texto Robin válido pegado con Ctrl+V dentro de un subflujo se convierte en acciones. Esto permite entregar flujos completos como texto.

Forma general de una acción:

```
Modulo.Accion Parametro1: valor Parametro2: valor Salida=> VariableSalida
```

Ejemplo real (mensaje en pantalla):

```
Display.ShowMessageDialog.ShowMessage Title: $'''Aviso''' Message: $'''Proceso terminado''' Icon: Display.Icon.Information Buttons: Display.Buttons.OK DefaultButton: Display.DefaultButton.Button1 IsTopMost: False ButtonPressed=> ButtonPressed
```

Reglas críticas para que el pegado funcione:

- **Strings literales** van como `$'''texto'''` (triple comilla simple con prefijo `$`). Dentro se pueden interpolar variables: `$'''Factura %NumFactura% procesada'''`.
- **Variables** siempre entre porcentajes: `%MiVariable%`. Las expresiones también: `%Contador + 1%`, `%Lista.Count%`, `%Texto.Length%`.
- **Enums** se escriben con su ruta completa (`Display.Icon.Information`, `Web.Browser.Chrome`).
- Cada acción ocupa **una sola línea lógica**. No insertes saltos de línea decorativos dentro de una acción.
- Los nombres de módulo/acción deben ser exactos. Si no tienes certeza del nombre Robin de una acción, es preferible entregar el paso como instrucción de diseñador ("agrega la acción X y configura...") que inventar una línea Robin que no pegará. Decláralo explícitamente cuando lo hagas.

Estructuras de control en Robin:

```
IF %Resultado% = $'''ERROR''' THEN
    # acciones
ELSE
    # acciones
END

LOOP FOREACH CurrentItem IN %MiLista%
    # acciones
END

LOOP LoopIndex FROM 1 TO 10 STEP 1
    # acciones
END

# Bucle de vigilancia (while):
LOOP WHILE (%Continuar%) = ($'''True''')
    # acciones
END
```

Comentarios: `# texto` no es comentario en Robin; el comentario real es la acción `Comment`. Para anotar, usa:

```
# Esto NO es válido en Robin. Usar:
Comment Comment: $'''Texto del comentario'''
```

## 2. Variables y tipos

- Crear/asignar: `SET MiVariable TO $'''valor'''` o `SET Contador TO 0`.
- Tipos principales: Texto, Numérico, Booleano, Lista, Datatable, Datarow, Instancia de navegador, Fecha y hora.
- Acceso a datatable: `%MiTabla[fila][columna]%` o `%MiTabla[fila]['NombreColumna']%`.
- Propiedades: `%MiLista.Count%`, `%MiTexto.Length%`, `%FilaActual.ColumnsNames%`.
- Variables de entrada/salida del flujo (para invocación desde Cloud) se definen en el panel de variables del diseñador, no en Robin pegable — documentarlas aparte cuando el flujo sea híbrido.

## 3. Automatización web

Acciones núcleo (módulo `WebAutomation`):

- `WebAutomation.LaunchChrome.LaunchChrome` / `LaunchEdge` — abre el navegador y devuelve `Browser=> %Browser%`. Parámetro clave: `Url`.
- `WebAutomation.Click.Click` — clic sobre un elemento identificado por selector del repositorio de elementos de UI.
- `WebAutomation.PopulateTextField.PopulateTextField` — escribir en un campo.
- `WebAutomation.GetDetailsOfElement` — leer texto/atributos.
- `WebAutomation.WaitForWebPageContent` — esperar a que aparezca un elemento (preferible a esperas fijas).
- `WebAutomation.GoToWebPage` — navegar dentro de la misma instancia.

Los **selectores** viven en el repositorio de elementos del flujo y NO viajan completos dentro del Robin pegable. Por eso, para flujos web entregados como texto:

1. Entrega el Robin con la estructura (bucles, lógica, JS), y
2. Documenta los selectores como instrucciones: qué elemento capturar y qué estrategia de selector usar (ver siguiente sección para portales con IDs dinámicos).

Selectores CSS personalizados: en el repositorio de elementos se puede editar el selector y usar CSS (p. ej. `input[id$=':txtNumAutorizacion']` — termina-con, ideal para IDs JSF tipo `formulario:j_idt123:txtNumAutorizacion`).

## 4. Inyección de JavaScript

La acción `WebAutomation.ExecuteJavascript` ("Run JavaScript function on web page") ejecuta JS en la página y devuelve un valor. Es la herramienta de elección cuando:

- Los selectores de PAD fallan por IDs/frames dinámicos (ICEfaces, JSF, Angular con IDs generados).
- Se necesita leer estado complejo de la página (¿apareció un mensaje de error?, ¿cuántas filas tiene la tabla de resultados?).
- Hay que disparar eventos que PAD no simula bien (eventos `change`/`blur` que frameworks JSF requieren para registrar el valor).

Formato requerido: el código DEBE estar envuelto en una función que retorna un string:

```
WebAutomation.ExecuteJavascript BrowserInstance: %Browser% Javascript: $'''function ExecuteScript() {
    var el = document.querySelector("[id$=\\':txtAutorizacion\\']");
    if (el) { el.value = "%NumAutorizacion%"; el.dispatchEvent(new Event("change", {bubbles:true})); return "OK"; }
    return "NO_ENCONTRADO";
}''' Result=> JsResult
```

Notas:
- El retorno SIEMPRE es texto. Para devolver varios datos, retornar JSON string y parsear en PAD con `Variables.ConvertJsonToCustomObject`.
- Para frameworks JSF/ICEfaces, después de fijar `.value` disparar el evento que el framework escucha (`change`, a veces `blur` o `keyup`), o el valor no se enviará con el formulario.
- Buscar por sufijo de ID (`[id$='...']`) es la estrategia estable cuando el prefijo del ID es dinámico.
- Si la página usa iframes, `ExecuteJavascript` corre en el documento principal; para entrar a un iframe: `document.querySelector("iframe").contentDocument.querySelector(...)` (mismo origen requerido).

## 5. Bucles, condicionales y subflujos

- **Subflujos**: dividir por responsabilidad (Main solo orquesta; subflujos: `Login`, `ProcesarRegistro`, `ManejarError`). En Robin, llamar con `CALL NombreSubflujo`. Al pegar, los subflujos deben existir con ese nombre.
- **Bucle de vigilancia** (patrón surveillance): `LOOP WHILE` sobre una bandera + `WAIT` de N segundos entre iteraciones + condición de salida explícita (hora límite, lista vacía, contador de errores consecutivos). Siempre incluir un freno: un contador máximo de iteraciones o errores evita bucles zombis.
- **Estado del bucle**: para procesos largos, persistir el estado fuera del flujo (escribir a un archivo CSV/Excel "procesados" o a Dataverse) para poder reanudar tras un fallo sin reprocesar.

```
SET ErroresConsecutivos TO 0
LOOP WHILE (%Continuar%) = ($'''True''')
    # ... procesar siguiente registro ...
    IF %ErroresConsecutivos% > 5 THEN
        SET Continuar TO $'''False'''
    END
    WAIT 10
END
```

## 6. Manejo de errores

Dos niveles:

1. **Por acción** (`ON ERROR` adjunto a la acción): reintentos (`RETRIES n DELAY s`), continuar, o saltar a etiqueta.

```
WebAutomation.Click.Click BrowserInstance: %Browser% Control: appmask['Pagina']['BotonBuscar']
    ON ERROR RETRIES 3 DELAY 2
        GOTO ManejoError
    END
```

2. **Por bloque** (acciones `BLOCK` / `ON BLOCK ERROR`): equivalente a try/catch para un grupo de acciones. Útil para envolver "procesar un registro" y que el bucle continúe con el siguiente registro ante un fallo.

Patrón recomendado para bucles de procesamiento masivo: dentro del bucle, BLOCK alrededor del procesamiento del registro; en el handler, registrar el fallo (append a CSV con el ID del registro y el mensaje `%LastError%` no existe como tal — capturar contexto manualmente) y `CONTINUE` al siguiente. Nunca dejar que un registro malo tumbe todo el lote.

## 7. Automatización de UI de escritorio

Módulo `UIAutomation` para apps Windows (clic, escribir, leer): mismas ideas que web pero con selectores de UI Automation tree. Para apps legacy hostiles: `MouseAndKeyboard.SendKeys` y clics por coordenadas relativas a la ventana como último recurso (documentar que es frágil). Para Excel preferir SIEMPRE el módulo `Excel` (instancia, leer/escribir celdas, guardar) sobre automatizar la UI de Excel.

## 8. Trampas frecuentes

- Robin mal escapado: dentro de `$'''...'''`, las comillas simples del JS deben escaparse (`\\'`) o usarse comillas dobles en el JS.
- Esperas fijas (`WAIT 5`) como sincronización: usar `WaitForWebPageContent` / `Wait for window` siempre que exista; las fijas solo como espaciador de cortesía en bucles de vigilancia.
- El portapapeles de PAD respeta indentación de bloques (`IF...END`): un `END` faltante invalida todo el pegado.
- Selectores grabados con IDs completos JSF (`form:j_idt87:boton`): se rompen en la siguiente sesión. Cambiar a estrategia de sufijo o JS antes de dar por terminado el flujo.
- Instancias de navegador perdidas tras navegación con apertura de pestaña nueva: re-adjuntar con `WebAutomation.AttachToChrome` por título/URL de la pestaña nueva.
