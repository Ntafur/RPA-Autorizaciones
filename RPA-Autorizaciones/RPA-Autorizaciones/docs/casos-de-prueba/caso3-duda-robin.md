# CASO 3 — Bucle PAD que se detiene cuando una factura falla

**Prompt del usuario:** "En PAD tengo un bucle que procesa una lista de facturas pero cuando una falla se detiene todo el flujo. ¿Cómo hago para que registre el error y siga con la siguiente factura? Dame el código."

---

El patrón es envolver el procesamiento de cada factura en un **bloque de error** (`BLOCK` / `ON BLOCK ERROR`) dentro del bucle: funciona como un try/catch por registro, así un fallo registra el error y el bucle continúa con la siguiente factura en lugar de tumbar todo el flujo.

Estructura para pegar en PAD (Ctrl+V dentro del subflujo), adaptando la parte de "procesar factura" a tus acciones reales:

```
SET FacturasConError TO %'[]'%
LOOP FOREACH CurrentFactura IN %ListaFacturas%
    BLOCK ProcesarFactura
        # === Aquí van tus acciones actuales de procesamiento ===
        # (las que hoy están directamente dentro del LOOP)
    ON BLOCK ERROR
        Variables.AddItemToList Item: $'''%CurrentFactura% | %CurrentDateTime%''' List: %FacturasConError%
        CONTINUE
    END
END
IF %FacturasConError.Count% > 0 THEN
    File.WriteText File: $'''C:\\Automatizacion\\Logs\\facturas_con_error.csv''' TextToWrite: %FacturasConError% AppendNewLine: True IfFileExists: File.IfFileExists.Append Encoding: File.FileEncoding.UTF8
END
```

Detalles que importan:

1. **`ON BLOCK ERROR` + `CONTINUE`**: el `CONTINUE` salta a la siguiente iteración del bucle. Sin él, el bloque captura el error pero el flujo sigue con la línea siguiente dentro de la misma iteración, que probablemente también falle.
2. **Registrar contexto, no solo el fallo**: guarda el identificador de la factura (`%CurrentFactura%` o la propiedad que la identifique, p. ej. `%CurrentFactura.NumFactura%`) y un timestamp. PAD no expone un "último error" global confiable dentro del handler, así que captura tú el contexto que necesitas para reprocesar.
3. **El log en archivo (CSV)** te permite reprocesar después solo las fallidas: cargas ese CSV como lista de entrada y corres el mismo flujo.
4. Si dentro del procesamiento tienes acciones individuales que fallan por razones transitorias (un clic que a veces no encuentra el elemento por lentitud del portal), añádeles además su propio `ON ERROR RETRIES 3 DELAY 2` — el reintento por acción resuelve lo transitorio, y el BLOCK captura lo definitivo.

Para crear el bloque desde el diseñador (si prefieres no pegar Robin): arrastra la acción **"On block error"** (grupo Flow control) dentro del bucle, mueve tus acciones de procesamiento adentro, y en la configuración del handler marca la opción de continuar la ejecución desde el final del bloque — luego añade el "Continue" del bucle.
