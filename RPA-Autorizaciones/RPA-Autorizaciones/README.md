# RPA-Autorizaciones

Skill de Claude para diseñar y construir flujos automatizados de **Microsoft Power Automate** (Desktop y Cloud), de principio a fin: diagrama del proceso → decisión de arquitectura → documento técnico → código pegable (Robin / expresiones WDL) → guía de ejecución.

Orientada a automatización administrativa en el sector salud colombiano (portales EPS, RIPS, facturación electrónica DIAN), pero utilizable para cualquier proceso.

## Contenido

```
power-automate-builder/          ← Código fuente de la skill
├── SKILL.md                     ← Flujo de trabajo y entregable estándar de 5 bloques
├── references/
│   ├── pad-desktop.md           ← Sintaxis Robin, inyección de JS, bucles, ON ERROR
│   ├── cloud-flows.md           ← Triggers, expresiones WDL, adjuntos, Try/Catch
│   ├── integration.md           ← Machine Runtime, attended/unattended, orquestación
│   └── user-patterns.md         ← Patrones ICEfaces/JSF, vigilancia, reenvío de adjuntos
└── evals/evals.json             ← Casos de prueba

power-automate-builder.skill     ← Skill empaquetada, lista para instalar en Claude
docs/casos-de-prueba/            ← Salidas de los 3 casos de prueba (iteración 1)
```

## Instalación

1. Descargar `power-automate-builder.skill`
2. En Claude: Configuración → Capacidades → Skills → Subir skill
3. Pedir a Claude cualquier flujo de Power Automate; la skill se activa automáticamente.

## Casos de prueba validados

| Caso | Escenario | Valida |
|---|---|---|
| 1 | Consulta nocturna de autorizaciones en portal EPS (JSF) desde Excel en SharePoint | Arquitectura híbrida, inyección JS por sufijo de ID, Machine Runtime unattended |
| 2 | Guardar y reenviar adjuntos de facturación filtrando imágenes inline | Filter array isInline, mapeo Name/ContentBytes, carpeta mensual con hora Colombia |
| 3 | Bucle PAD que continúa tras el fallo de un registro | Respuesta directa con BLOCK / ON BLOCK ERROR, sin formato completo |
