# Integración PAD ↔ Cloud — Referencia técnica

## Tabla de contenido
1. Arquitectura híbrida: cuándo y cómo
2. Machine Runtime: registro y conexión
3. Invocar un flujo de escritorio desde Cloud
4. Variables de entrada/salida
5. Attended vs Unattended
6. Patrones de orquestación
7. Trampas frecuentes

---

## 1. Arquitectura híbrida: cuándo y cómo

El patrón híbrido estándar: **Cloud detecta y orquesta, PAD ejecuta sobre la UI**.

```
[Evento: correo/horario/registro nuevo]
        │ (Cloud trigger)
        ▼
[Flujo Cloud: validar, preparar datos]
        │ acción "Run a flow built with Power Automate Desktop"
        ▼
[Flujo PAD en la máquina registrada: portal web/app legacy]
        │ variables de salida
        ▼
[Flujo Cloud: registrar resultado, notificar, siguiente paso]
```

Usar híbrido cuando el disparador o los datos viven en la nube (correo, SharePoint, Dataverse) pero la ejecución requiere UI (portal sin API).

## 2. Machine Runtime: registro y conexión

1. En la máquina que ejecutará PAD, abrir la app **Power Automate Machine Runtime** (se instala con PAD) e iniciar sesión con la cuenta organizacional.
2. Registrar la máquina en el **entorno** correcto de Power Platform (el mismo entorno donde vive el flujo Cloud — error clásico: máquina en Default, flujo en otro entorno → la máquina no aparece).
3. Verificar en make.powerautomate.com → Monitor → Machines que la máquina figura como disponible.
4. La **conexión** desde Cloud se crea al agregar la acción de escritorio: tipo "Directly to machine", seleccionando máquina (o grupo de máquinas para balanceo) + credenciales de la sesión de Windows (usuario y contraseña de la cuenta local/dominio — no la cuenta M365 necesariamente).

Requisitos de red: la máquina necesita salida HTTPS a los servicios de Power Platform; no requiere puertos de entrada. Para apps on-premises accedidas por conectores Cloud (SQL local, recursos de red), eso es el **on-premises data gateway** — componente distinto de Machine Runtime; no confundirlos.

## 3. Invocar un flujo de escritorio desde Cloud

Acción: **"Run a flow built with Power Automate Desktop"** (conector Desktop flows).

Parámetros:
- **Desktop flow**: el flujo PAD (debe estar guardado en el mismo entorno).
- **Run mode**: `Attended` (usa la sesión activa del usuario) o `Unattended` (crea sesión propia; requiere licencia unattended y que NADIE tenga sesión activa bloqueando — ver sección 5).
- Inputs: las variables de entrada definidas en el flujo PAD aparecen como campos.
- Outputs: disponibles en pasos posteriores como propiedades dinámicas.

Timeout por defecto de la acción: 24 horas; ajustable en Settings de la acción. Para bucles de vigilancia largos, mejor que PAD procese lotes cortos y Cloud orqueste la repetición (ver sección 6).

## 4. Variables de entrada/salida

En el diseñador de PAD, panel Variables → secciones "Input/output variables":

- **Entrada**: datos que Cloud envía (número de autorización, ruta de archivo, JSON con lote de registros). Tipo texto es el más interoperable; para estructuras, pasar JSON string y parsear en PAD con `Variables.ConvertJsonToCustomObject`.
- **Salida**: resultado hacia Cloud (estado OK/ERROR, mensaje, JSON con resultados por registro). Patrón recomendado: UNA variable de salida `ResultadoJson` con `{"estado": "...", "procesados": n, "errores": [...]}` — más mantenible que multiplicar variables sueltas.

## 5. Attended vs Unattended

| | Attended | Unattended |
|---|---|---|
| Sesión | Usa la sesión de Windows activa del usuario | El servicio crea y gestiona la sesión |
| Usuario presente | Sí (la máquina no debe estar bloqueada en algunos escenarios de UI) | No |
| Licencia | Premium por usuario | Premium + add-on unattended por bot |
| Caso | Pruebas, procesos diurnos supervisados | Vigilancia nocturna, lotes masivos |

Reglas para unattended:
- La cuenta de Windows usada por la conexión debe poder iniciar sesión en esa máquina y NO estar ya conectada (sesión existente bloquea el inicio).
- Pantalla/resolución: la sesión unattended se crea con una resolución por defecto; selectores basados en coordenadas o ventanas maximizadas pueden comportarse distinto que en pruebas attended. Probar el flujo en unattended antes de declararlo listo.
- Políticas de dominio (bloqueo de pantalla, banners de inicio de sesión interactivo) pueden impedir la creación de sesión — coordinar con TI.

## 6. Patrones de orquestación

- **Lote orquestado**: Cloud obtiene la lista de registros pendientes (Dataverse/SharePoint/Excel online), llama a PAD por lote (no por registro — el overhead de sesión por llamada es alto), PAD devuelve resultados, Cloud marca procesados. La cola de pendientes vive en la nube, no en la máquina.
- **Vigilancia con corte**: en lugar de un PAD corriendo en LOOP infinito, un flujo Cloud con Recurrence cada N minutos que llama a PAD para "procesar lo que haya". Ventajas: historial de ejecuciones, reintentos y alertas gratis del lado Cloud; PAD siempre termina (sin procesos zombis).
- **Cola con estado**: estados por registro (Pendiente → EnProceso → OK/Error) en la fuente de datos. PAD marca EnProceso al tomar y estado final al terminar; un registro EnProceso "viejo" indica un fallo a mitad de camino y se puede reencolar desde Cloud.
- **Notificación de fallos**: el flujo Cloud envuelve la llamada a PAD en Try/Catch (ver cloud-flows.md §5) y notifica con el error de la acción de escritorio, que incluye el error de PAD.

## 7. Trampas frecuentes

- Flujo PAD y flujo Cloud en entornos distintos → la acción no encuentra el desktop flow.
- Credenciales de la conexión a máquina = credenciales de **Windows**, no de M365; expiran con las políticas de contraseña del dominio (causa #1 de fallos sorpresivos en producción — documentar fecha de expiración).
- Llamadas concurrentes a la misma máquina se encolan (una sesión unattended por máquina salvo Windows Server con multiusuario); si Cloud dispara más rápido de lo que PAD procesa, la cola crece silenciosamente — limitar concurrencia del flujo Cloud.
- Archivos: PAD escribe en disco local de la máquina; Cloud no lo ve. Para entregar archivos a Cloud, PAD debe subirlos (carpeta sincronizada de OneDrive/SharePoint) o devolver el contenido en la variable de salida (base64, solo para archivos pequeños).
