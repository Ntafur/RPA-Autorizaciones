# Patrones del usuario — Automatización en salud (LaCardio, Colombia)

Patrones ya probados por el usuario en su trabajo de facturación/radicación en salud (portales EPS, RIPS, facturación electrónica DIAN). Cuando el contexto de la solicitud coincida, usar estos patrones como solución por defecto.

## Tabla de contenido
1. Portales ICEfaces/JSF (Nueva EPS y similares)
2. Desenlaces post-envío: error en página vs pestaña nueva
3. Bucles de vigilancia con gestión de estado
4. Reenvío de correos con adjuntos (facturación electrónica)
5. Ejecución desatendida vía Machine Runtime
6. Contexto de dominio

---

## 1. Portales ICEfaces/JSF (Nueva EPS y similares)

Problema: los portales construidos con ICEfaces/JSF regeneran los identificadores de frames y contenedores en cada sesión/render (`j_idt##`), rompiendo los selectores grabados por PAD.

Solución establecida del usuario: **inyección de JavaScript desde PAD** (`Run JavaScript function on web page`) localizando elementos por los **IDs ICEfaces estables** — la porción final del ID compuesto JSF es estable aunque el prefijo cambie.

```javascript
function ExecuteScript() {
    // Sufijo estable del ID ICEfaces; el prefijo j_idt## es dinámico
    var campo = document.querySelector("[id$=':txtNumeroAutorizacion']");
    if (!campo) { return "NO_ENCONTRADO"; }
    campo.value = "%NumAutorizacion%";
    // ICEfaces necesita el evento para registrar el valor en el árbol de componentes
    campo.dispatchEvent(new Event('change', { bubbles: true }));
    campo.dispatchEvent(new Event('blur', { bubbles: true }));
    return "OK";
}
```

Reglas del patrón:
- Buscar siempre por sufijo `[id$=':idEstable']`, nunca por ID completo.
- Disparar `change` y `blur` tras fijar valores: ICEfaces sincroniza el estado con el servidor mediante estos eventos (partial submit); sin ellos, el formulario se envía vacío.
- Retornar strings de estado explícitos (`OK` / `NO_ENCONTRADO` / JSON) y bifurcar en PAD según el resultado.
- Para clics sobre botones ICEfaces, preferir `elemento.click()` vía JS sobre el clic de PAD cuando el selector sea inestable.
- Esperar la re-renderización: tras una acción que dispare partial submit, ICEfaces reemplaza nodos del DOM. Verificar la presencia del estado nuevo (vía otro JS o `WaitForWebPageContent`) antes del siguiente paso; nunca confiar en que el elemento previo siga vivo.

## 2. Desenlaces post-envío: error en página vs pestaña nueva

En el flujo "Autorizar Otros Servicios" (y patrón general de portales EPS), tras enviar el formulario el portal puede:
a) Mostrar un **mensaje de error** en la misma página (registro inválido, autorización inexistente), o
b) Abrir una **pestaña nueva** con el resultado/documento.

Patrón de manejo:

1. Tras el envío, ejecutar un JS de diagnóstico que retorne el estado de la página actual:
```javascript
function ExecuteScript() {
    var err = document.querySelector("[id$=':mensajesError'], .iceMsgsError, .ui-messages-error");
    if (err && err.textContent.trim().length > 0) {
        return JSON.stringify({estado: "ERROR", mensaje: err.textContent.trim()});
    }
    return JSON.stringify({estado: "SIN_ERROR"});
}
```
2. Si `SIN_ERROR`, intentar adjuntarse a la pestaña nueva: `WebAutomation.AttachToChrome` por título/URL parcial, con `ON ERROR RETRIES` (la pestaña puede tardar). Si el attach falla tras los reintentos, tratarlo como desenlace anómalo y registrar.
3. Registrar SIEMPRE el desenlace por registro (CSV o variable acumuladora): número de autorización, estado, mensaje, timestamp. Esto alimenta el reporte final y permite reanudar.
4. Cerrar la pestaña nueva al terminar con ella y re-adjuntarse a la pestaña principal antes de la siguiente iteración — dejar pestañas acumuladas degrada el navegador en bucles largos.

## 3. Bucles de vigilancia con gestión de estado

Patrón del usuario para vigilancia de portales (consultas repetidas de autorizaciones):

- `LOOP WHILE` con bandera + `WAIT` entre iteraciones.
- Frenos obligatorios: contador de errores consecutivos (>5 → salir y notificar) y/o hora de corte.
- Estado persistente fuera del flujo (CSV de procesados/pendientes o Excel) para reanudar sin reprocesar.
- Re-login defensivo: los portales EPS expiran sesión; detectar la pantalla de login (JS que busque el campo usuario) al inicio de cada iteración y re-autenticar en lugar de fallar.
- Preferir la variante orquestada (Cloud Recurrence → PAD procesa lote y termina) cuando haya Machine Runtime disponible — ver integration.md §6.

## 4. Reenvío de correos con adjuntos (facturación electrónica)

Caso establecido: reenviar correos de facturación electrónica con sus adjuntos (XML/PDF DIAN) a aseguradoras (p. ej. Seguros Mundial).

Lecciones ya aprendidas por el usuario (no repetir estos errores):
- **Error de referencia de contenido de adjuntos**: al reenviar, NO pasar el array de adjuntos del trigger directamente — mapear explícitamente `Name` = `item()?['name']` y `ContentBytes` = `item()?['contentBytes']` en modo array de la acción de envío. Si `contentBytes` llega nulo, obtenerlo con "Get attachment (V2)".
- **Adjuntos inline**: filtrar con Filter array sobre `@equals(item()?['isInline'], false)` para excluir logos/firmas. Añadir filtro por extensión (.pdf/.xml) cuando aplique.
- Trigger condition por remitente/asunto para no consumir ejecuciones con correos irrelevantes.
- Conservar trazabilidad: copiar el correo procesado a una carpeta "Procesados" (acción Move email) como confirmación visual de qué ya se reenvió.

## 5. Ejecución desatendida vía Machine Runtime

El usuario conecta flujos PAD a flujos Cloud vía Machine Runtime para ejecución desatendida. Aplicar las reglas de integration.md, con énfasis en:
- Mismo entorno Power Platform para máquina, flujo PAD y flujo Cloud.
- Credenciales de Windows en la conexión (no M365) y su fecha de expiración documentada.
- Probar el flujo en modo unattended real antes de productivizar (resolución de sesión distinta puede afectar selectores).

## 6. Contexto de dominio

Vocabulario y marcos que aparecen en las solicitudes del usuario (no requieren explicación, sí precisión):
- **RIPS**: Registros Individuales de Prestación de Servicios (JSON, Resolución 2275 de 2023). Validación SISPRO/CUV.
- **Radicación**: presentación formal de facturas + soportes a las EPS. Soportes codificados según Resolución 2284 de 2023.
- **EPS**: aseguradoras (Nueva EPS, Compensar, Famisanar, Seguros Mundial...) — cada portal tiene sus mañas; asumir UI legacy sin API salvo indicación contraria.
- **Facturación electrónica DIAN**: XML UBL + PDF; los correos de facturación llevan típicamente ambos adjuntos.
- Zona horaria para fechas: `SA Pacific Standard Time` (Colombia, UTC-5).
- Stack del usuario: PAD + Power Automate Cloud + Power BI + Copilot Studio + Dataverse; Python disponible para pre/post-procesamiento de JSON y XML fuera de Power Platform.
