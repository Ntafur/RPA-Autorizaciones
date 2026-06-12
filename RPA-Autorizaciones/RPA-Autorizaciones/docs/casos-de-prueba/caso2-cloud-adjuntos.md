# CASO 2 — Guardar adjuntos en SharePoint por mes y reenviar sin imágenes de firma

**Prompt del usuario:** "Ayúdame a crear un flujo en Power Automate que cuando llegue un correo de notificaciones@factuhospital.com con facturas adjuntas (PDF y XML), guarde los adjuntos en una carpeta de SharePoint organizada por mes y reenvíe el correo a auditoria@miempresa.com, pero sin las imágenes de la firma del correo."

---

## 1. Diagrama del proceso

```mermaid
flowchart TD
    A[Trigger: When a new email arrives V3<br/>con trigger condition:<br/>remitente + tiene adjuntos] --> B[Filter array:<br/>excluir isInline = true<br/>y solo .pdf / .xml]
    B --> C{¿Quedaron<br/>adjuntos válidos?}
    C -- No --> Z[Terminar:<br/>era solo firma/imágenes]
    C -- Sí --> D[Apply to each adjunto:<br/>Create file en SharePoint<br/>carpeta /Facturas/AAAA-MM]
    D --> E[Send an email V2 a auditoría<br/>adjuntos mapeados name + contentBytes]
    E --> F[Move email a carpeta<br/>Procesados]
    F --> G[Fin]

    subgraph CATCH["Scope Catch - run after: failed/timed out"]
        H[Correo de alerta con result del Try]
    end
```

---

## 2. Decisión de arquitectura

**Solo Cloud.** Todo ocurre entre Outlook y SharePoint — servicios con conector nativo, sin UI legacy de por medio. No hay razón para involucrar PAD.

---

## 3. Documento técnico

| # | Acción (nombre exacto) | Configuración clave | Manejo de errores |
|---|---|---|---|
| 1 | **When a new email arrives (V3)** | Folder: Inbox. **Include Attachments: Yes**. **Only with Attachments: Yes**. Trigger condition (Settings): ver §4 — filtra por remitente ANTES de consumir ejecución | — |
| 2 | **Filter array** (renombrar a `Filtrar_adjuntos_validos`) | From: adjuntos del trigger. Condición: no inline Y extensión .pdf o .xml (modo avanzado, ver §4) | — |
| 3 | **Condition** | `length(body('Filtrar_adjuntos_validos'))` > 0. Rama No → Terminate (Succeeded) con razón "solo imágenes inline" | — |
| 4 | **Scope "Try"** envuelve 5-7 | — | — |
| 5 | **Apply to each** sobre `body('Filtrar_adjuntos_validos')` → **Create file** (SharePoint) | Folder Path: `/Shared Documents/Facturas/@{convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time','yyyy-MM')}`. File Name: `item()?['name']`. File Content: `base64ToBinary(item()?['contentBytes'])` | Concurrencia 1 si hay riesgo de nombres duplicados; Retry policy por defecto |
| 6 | **Send an email (V2)** | To: auditoria@miempresa.com. Subject: `concat('FW: ', triggerOutputs()?['body/subject'])`. Body: cuerpo original. Attachments en **modo array**: salida del Filter array con mapeo Name/ContentBytes (ver §4 — NO pasar el array del trigger directo) | — |
| 7 | **Move email (V2)** | Message Id del trigger → carpeta "Procesados" (trazabilidad visual de qué ya se reenvió) | — |
| 8 | **Scope "Catch"** | Configure run after de Try: has failed, has timed out → **Send an email (V2)** de alerta con `string(result('Try'))` | — |

**Nota sobre la carpeta mensual:** "Create file" crea la carpeta si no existe en la mayoría de configuraciones de SharePoint moderno; si tu tenant no lo permite, anteponer una acción "Create new folder" con la misma expresión de ruta.

**Nota sobre adjuntos grandes:** si algún `contentBytes` llega vacío (correos muy grandes), insertar "Get attachment (V2)" dentro del Apply to each con `messageId` del trigger y `attachmentId` = `item()?['id']`, y usar su salida como contenido.

---

## 4. Código — expresiones listas para pegar

**Trigger condition** (Settings del trigger → Trigger conditions):
```
@and(equals(triggerOutputs()?['body/hasAttachments'], true), contains(toLower(triggerOutputs()?['body/from']), 'notificaciones@factuhospital.com'))
```

**Filter array** (editar en modo avanzado):
```
@and(equals(item()?['isInline'], false), or(endsWith(toLower(item()?['name']), '.pdf'), endsWith(toLower(item()?['name']), '.xml')))
```

**Ruta de carpeta mensual (Create file → Folder Path):**
```
/Shared Documents/Facturas/@{convertTimeZone(utcNow(),'UTC','SA Pacific Standard Time','yyyy-MM')}
```

**Contenido del archivo (Create file → File Content):**
```
base64ToBinary(item()?['contentBytes'])
```

**Adjuntos del reenvío (Send an email V2 → Attachments, clic en el icono ⊤ para cambiar a modo array):**
```
@body('Filtrar_adjuntos_validos')
```
…y si tu versión del conector exige el mapeo explícito (lo más seguro), usar antes una acción **Select**:
- From: `body('Filtrar_adjuntos_validos')`
- Map: `Name` → `item()?['name']` | `ContentBytes` → `item()?['contentBytes']`
y pasar `body('Select')` al campo Attachments. **Este mapeo es el paso que evita el error clásico de "attachment content reference" o adjuntos que llegan vacíos.**

**Cuerpo del correo reenviado:**
```
triggerOutputs()?['body/body']
```

---

## 5. Guía de ejecución

1. **Prueba**: envíate un correo de prueba desde una cuenta que simule el remitente (o ajusta temporalmente la trigger condition a tu propio correo), con un PDF + un XML + una firma con imagen. Verifica: (a) la carpeta `Facturas/2026-06` recibe solo los 2 archivos, (b) el reenvío llega a auditoría con 2 adjuntos y sin las imágenes de firma.
2. **El caso borde a probar**: un correo del remitente con SOLO la firma (sin facturas) — debe terminar en la rama "No" sin reenviar nada.
3. **Producción**: revisa de quién es la conexión de Outlook con la que quedó el flujo (si es tu cuenta personal y te vas de vacaciones, el flujo sigue corriendo como tú; para producción, considerar un buzón compartido).
4. **Monitoreo**: el Scope Catch te alerta de fallos. El historial de ejecuciones guarda 28 días. La acción "Move email" a Procesados te da una verificación visual rápida de qué se reenvió.
5. **Lo que se romperá primero**: cambios en el dominio del remitente o en el formato del asunto (si más adelante agregas filtro por asunto), y permisos de la carpeta SharePoint.
