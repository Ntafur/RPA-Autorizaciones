---
name: power-automate-builder
description: Diseña y construye flujos automatizados de Microsoft Power Automate, tanto Desktop (PAD) como Cloud, de principio a fin — desde el diagrama del proceso hasta el código y las instrucciones técnicas de desarrollo y ejecución. Usa esta skill siempre que el usuario mencione Power Automate, PAD, flujos de nube, RPA con Microsoft, automatización de portales web, automatización de correos/adjuntos en Outlook, conectar flujos de escritorio con la nube (Machine Runtime), o pida "automatizar" un proceso administrativo repetitivo aunque no nombre la herramienta explícitamente. También aplica cuando pida diagramar un proceso para luego automatizarlo, generar scripts Robin, o expresiones/definiciones JSON de Power Automate Cloud.
---

# Power Automate Builder

Skill para llevar una necesidad de automatización desde la idea hasta un flujo ejecutable en Power Automate Desktop (PAD), Power Automate Cloud, o una arquitectura híbrida.

## Entregable estándar

Salvo que el usuario pida solo una parte, toda solicitud de "crear/diseñar un flujo" produce estos 5 bloques, en este orden:

1. **Diagrama del proceso** — flowchart del flujo propuesto (ver "Diagramación" abajo).
2. **Decisión de arquitectura** — PAD, Cloud o híbrido, con una justificación breve (1-3 frases). No saltarse este paso: elegir mal la plataforma es el error más caro.
3. **Documento técnico** — tabla o lista paso a paso: acción exacta de Power Automate, parámetros clave, variables que crea/consume, y manejo de errores por paso.
4. **Código/script** — lo más cercano posible a "copiar y pegar":
   - Para PAD: script **Robin** (el lenguaje interno de PAD). Los bloques Robin copiados como texto se pegan directamente en el diseñador de PAD con Ctrl+V. Ver `references/pad-desktop.md` antes de escribir Robin — la sintaxis es estricta y un script mal formado no se pega.
   - Para Cloud: expresiones WDL (Workflow Definition Language) listas para pegar en cada acción, y cuando aporte valor, el JSON de acciones individuales (pegable vía "Mis portapapeles" en el diseñador clásico). Ver `references/cloud-flows.md`.
5. **Guía de ejecución** — cómo probarlo, depurarlo y ponerlo en producción: ejecución attended/unattended, Machine Runtime, gateway, licenciamiento relevante, y qué monitorear.

Si la solicitud es pequeña (p. ej. "dame la expresión para filtrar adjuntos inline"), responde directo sin el ritual completo — el formato de 5 bloques es para flujos, no para dudas puntuales.

## Flujo de trabajo

### Paso 1 — Entender el proceso

Antes de diagramar, asegúrate de tener claro:

- **Disparador**: ¿qué inicia el proceso? (llegada de correo, horario, botón manual, cambio en SharePoint/Dataverse, llamada desde otro flujo)
- **Sistemas tocados**: ¿web legacy sin API? → casi seguro PAD. ¿Servicios con conector (Outlook, SharePoint, Teams, Dataverse, SQL)? → Cloud. ¿Ambos? → híbrido.
- **Volumen y frecuencia**: decenas de registros diarios vs. miles; esto cambia el diseño de bucles y la necesidad de ejecución desatendida.
- **Resultado esperado y qué pasa cuando falla**: a quién se notifica, si se reintenta, si se deja registro.

Si falta información crítica (sobre todo el disparador o los sistemas involucrados), pregunta. Si la información es razonablemente inferible, asume y declara la suposición en una línea.

### Paso 2 — Diagramar

Genera un flowchart del proceso con:

- El disparador como nodo inicial
- Decisiones como rombos (incluyendo las rutas de error — un diagrama sin ruta de error está incompleto)
- Subprocesos/subflujos como nodos agrupados
- Una marca clara de la frontera PAD ↔ Cloud cuando el flujo sea híbrido (p. ej. subgraphs separados)

Usa la herramienta de diagramación disponible en el entorno (Mermaid es el formato más portable: sirve para FigJam, Lucid o render directo). Si no hay herramienta visual, entrega el código Mermaid en un bloque para que el usuario lo renderice.

### Paso 3 — Decidir arquitectura

Regla rápida:

| Señal | Plataforma |
|---|---|
| Interacción con UI (portales web sin API, apps de escritorio, Excel local) | **PAD** |
| Disparadores por eventos (correo entrante, item creado), conectores SaaS, aprobaciones | **Cloud** |
| Cloud detecta el evento + PAD ejecuta en el portal legacy | **Híbrido** (Cloud llama a PAD vía Machine Runtime) |
| Necesita correr sin nadie conectado | Unattended → revisar licencia y `references/integration.md` |

### Paso 4 — Documento técnico

Para cada paso del diagrama, especifica:

- **Acción de Power Automate** con su nombre exacto en el producto (p. ej. "Run JavaScript function on web page", "When a new email arrives (V3)", "Apply to each"), porque el usuario la buscará por ese nombre.
- **Parámetros no obvios** — no documentes lo evidente; documenta lo que haría fallar el flujo si se configura mal (concurrencia en Apply to each, timeout de selectores, codificación de adjuntos).
- **Variables**: nombre, tipo, dónde nace, dónde muere. En PAD usa convención `%NombreDescriptivo%`; en Cloud, nombres camelCase.
- **Manejo de errores por paso**: en PAD, bloques `ON ERROR` o etiquetas + GOTO; en Cloud, "Configure run after" y scopes Try/Catch. Ver detalles en los archivos de referencia.

### Paso 5 — Generar el código

Lee el archivo de referencia correspondiente ANTES de escribir código (no de memoria — la sintaxis Robin y las expresiones WDL tienen trampas que los archivos documentan):

- `references/pad-desktop.md` — sintaxis Robin, automatización web/UI, inyección de JavaScript, bucles y subflujos, manejo de errores.
- `references/cloud-flows.md` — triggers, expresiones WDL, manejo de adjuntos, Apply to each, scopes de error, JSON de acciones.
- `references/integration.md` — conexión PAD ↔ Cloud: Machine Runtime, variables de entrada/salida, attended vs unattended, gateway.

Advierte siempre que el código generado es un punto de partida: los selectores de UI y los IDs de conexión deben validarse contra el entorno real del usuario.

### Paso 6 — Guía de ejecución

Cierra con instrucciones concretas:

- **Prueba local**: ejecutar paso a paso en el diseñador (PAD: F10/Run from action; Cloud: "Test" con disparador manual o histórico).
- **Despliegue**: registro de la máquina en Machine Runtime si es híbrido/desatendido; revisión de conexiones embebidas vs. del usuario.
- **Monitoreo**: historial de ejecuciones (28 días en Cloud por defecto), notificación de fallos (un flujo Cloud que vigile fallos del flujo principal es un patrón barato y efectivo).
- **Mantenimiento**: qué se va a romper primero (típicamente: selectores de UI tras un cambio del portal, credenciales expiradas, cambios de esquema en correos).

## Patrones del usuario (LaCardio / sector salud Colombia)

Cuando el contexto sea el trabajo del usuario en facturación/radicación en salud (portales EPS, RIPS, facturación electrónica), lee `references/user-patterns.md`. Contiene patrones ya probados por el usuario:

- Portales ICEfaces/JSF con IDs de frame dinámicos → localización de elementos por inyección de JavaScript desde PAD usando IDs ICEfaces estables.
- Manejo de desenlaces post-envío (mensaje de error en página vs. apertura de pestaña nueva).
- Bucles de vigilancia (surveillance loops) con gestión de estado.
- Flujos Cloud de reenvío de correos con adjuntos: referencias de contenido de adjuntos y filtrado de adjuntos inline.
- Conexión PAD ↔ Cloud vía Machine Runtime para ejecución desatendida.

Estos patrones son preferencias establecidas: cuando apliquen, úsalos como solución por defecto en lugar de proponer alternativas desde cero.

## Estilo de salida

- Responde en el idioma del usuario (típicamente español); mantén nombres de acciones, propiedades y código en su forma original en inglés.
- Código en bloques con el lenguaje correcto (`robin` no existe como lenguaje de resaltado — usa bloque sin lenguaje o `text` para Robin; `json` para definiciones Cloud).
- Sé honesto sobre los límites: si una acción o propiedad puede haber cambiado de nombre entre versiones de PAD, dilo y sugiere dónde verificarlo en el producto.
