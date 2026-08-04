---
title: 'IA en ProFactur: preguntale a tu facturación en español'
description: 'ProFactur suma IA: asistente integrado con el proveedor que elijas y conexión MCP para Claude o ChatGPT. Consultas en español, solo lectura, sin costo extra.'
publishedAt: 2026-08-04
category: 'Integraciones y API'
tags:
  - Inteligencia artificial
  - Asistente IA
  - MCP
  - Claude
  - ChatGPT
author: 'Victoria Suárez'
faqs:
  - q: '¿Cuánto cuesta usar la IA en ProFactur?'
    a: 'ProFactur no cobra nada adicional por ninguna de las dos funciones. El asistente integrado usa tu propia clave de API (el consumo lo pagás directo a OpenAI, Anthropic o Google según sus tarifas), y la conexión MCP usa la cuenta de Claude.ai o ChatGPT que ya tenés.'
  - q: '¿La IA puede modificar mis datos o emitir comprobantes?'
    a: 'No. Tanto el asistente integrado como la conexión MCP acceden a tus datos en modo solo lectura, por diseño. Pueden responder consultas sobre ventas, cobranzas o stock, pero no pueden crear, editar ni borrar nada en tu cuenta.'
  - q: '¿Qué datos puede ver la IA cuando conecto mi Claude o ChatGPT?'
    a: 'Únicamente los datos de tu empresa, y solo a través de las consultas disponibles: resumen de ventas, cobranzas, cuentas por cobrar, productos más vendidos, ventas por caja, alertas de stock y el panorama general del mes. No existe forma de consultar datos de otra empresa.'
  - q: '¿Puedo desconectar la IA cuando quiera?'
    a: 'Sí. Desde la configuración de ProFactur podés retirar el consentimiento en cualquier momento: eso revoca de inmediato la clave de conexión y todas las autorizaciones activas de Claude o ChatGPT. El asistente integrado se desactiva simplemente quitando tu clave de API.'
draft: false
---

¿Cuánto facturé este mes? ¿Quién me debe plata? ¿Cuál fue mi producto más vendido? Hasta ahora, responder esas preguntas era abrir reportes, filtrar fechas y cruzar pantallas. Desde hoy podés **preguntárselo a ProFactur en español y obtener la respuesta al instante** — con la inteligencia artificial que vos elijas.

Son dos funciones distintas dentro del mismo [sistema de facturación electrónica](/blog/como-elegir-sistema-de-facturacion) integrado con ARCA que ya usás todos los días, y las dos comparten el mismo principio: **tus datos se consultan en modo solo lectura, con tu autorización explícita y sin costo adicional de ProFactur**.

## Asistente integrado: elegís vos el proveedor de IA

Dentro de ProFactur ahora tenés un asistente conversacional que responde preguntas sobre tu negocio: ventas, cobranzas, stock, cuentas por cobrar. Le preguntás en español, como le preguntarías a tu contador.

Lo distinto es cómo está pensado: **no te obligamos a usar una IA en particular**. Desde la configuración elegís tu proveedor preferido —OpenAI, Claude (Anthropic) o Gemini (Google)— y cargás tu propia clave de API. ProFactur consulta tus datos y se los pasa al modelo que elegiste, con tu clave.

Eso tiene dos consecuencias concretas:

- **Sin costo adicional de ProFactur.** El consumo de IA lo pagás directo a tu proveedor, según sus tarifas. Nosotros no intermediamos ni recargamos nada.
- **Control total.** La clave es tuya, se guarda encriptada, y elegís también qué modelo usar dentro de tu proveedor. Si mañana querés cambiar de OpenAI a Gemini, es un select en la configuración.

## Conectá tu Claude o ChatGPT directo a tu facturación

La segunda función va un paso más allá. Si ya usás Claude.ai o ChatGPT en tu día a día, ahora podés **conectarlos directamente a tu cuenta de ProFactur** — sin salir de la conversación que ya tenés con ellos.

La conexión usa **MCP** (Model Context Protocol), el estándar abierto que permite que un asistente de IA acceda a fuentes de datos externas de forma controlada. En la práctica funciona así: agregás ProFactur como conector en tu Claude o ChatGPT, autorizás el acceso desde una pantalla de ProFactur (con tu usuario y tu contraseña, como cuando vinculás cualquier aplicación), y listo. Desde ese momento podés preguntarle a tu IA de siempre:

- ¿Cuánto facturé esta semana?
- ¿Qué clientes me deben y cuánto?
- ¿Cuál es mi producto más vendido del mes?
- ¿Qué caja vendió más hoy?
- ¿Qué productos están por quedarse sin stock?

Y la respuesta sale de tus datos reales, al momento.

### Qué puede consultar exactamente

La conexión no expone tu base de datos: expone un conjunto cerrado de consultas de lectura.

| Consulta | Qué responde |
| --- | --- |
| Resumen de ventas | Facturación por período, solo [comprobantes con CAE](/blog/que-es-el-cae) — cuadra con lo informado a ARCA |
| Estado de cobranzas | Qué cobraste y qué está pendiente |
| Cuentas por cobrar | Quién te debe y cuánto, al día de hoy |
| Productos más vendidos | Ranking por unidades o importe |
| Ventas por caja | Comparativa entre puntos de venta |
| Alertas de stock | Productos bajo el mínimo |
| Estado general | Panorama del mes en una sola consulta |

Nada más. No hay forma de pedirle otra cosa, porque las consultas que no existen no se pueden invocar.

Una aclaración para no confundir herramientas: esto no reemplaza a la [API de facturación electrónica](/blog/api-de-facturacion-electronica). La API automatiza la emisión de comprobantes desde tus sistemas; la conexión MCP te deja *preguntar* sobre tu negocio desde tu IA. Son complementarias.

## La seguridad, primero

Sabemos que conectarle una IA a tu facturación genera preguntas. Estas son las reglas con las que está construido, y ninguna es opcional:

- **Solo lectura, por diseño.** No existe ninguna operación de escritura: la IA no puede [emitir facturas electrónicas](/blog/como-hacer-una-factura-electronica), modificar clientes ni tocar tu stock. No es una restricción configurable que alguien pueda desactivar — las herramientas de escritura directamente no existen.
- **Consentimiento explícito.** La conexión no funciona hasta que vos la autorizás desde tu cuenta, y podés retirar ese consentimiento cuando quieras. Retirarlo revoca al instante todas las conexiones activas.
- **Aislamiento total entre empresas.** Cada conexión queda atada a una sola empresa. Las consultas no aceptan identificadores de otras cuentas: no existe forma de que una conexión vea datos ajenos, ni por error ni a propósito.
- **Auditoría completa.** Cada consulta que hace la IA queda registrada: qué se preguntó, cuándo y con qué conexión. Ese registro es inmutable y lo podés revisar.

## Cómo activarlo

Las dos funciones se activan desde la configuración de tu cuenta de ProFactur:

1. **Asistente integrado:** elegí tu proveedor (OpenAI, Claude o Gemini), pegá tu clave de API y seleccioná el modelo. Desde ese momento el asistente responde en la propia interfaz de ProFactur.
2. **Conexión Claude/ChatGPT:** generá tu conexión desde la sección de conexiones IA, agregá ProFactur como conector en Claude.ai o ChatGPT y autorizá el acceso. La primera pregunta la podés hacer un minuto después.

Las dos funciones ya están disponibles para todas las empresas que facturan con ProFactur en Argentina. Y si todavía no lo usás, [creá tu cuenta](https://profactur.com/registro) y probá el asistente con tus propios datos.

> La IA más útil no es la que más promete, sino la que responde con tus datos reales y no puede romper nada. Así está construida la IA de ProFactur: solo lectura, con tu permiso y con el proveedor que vos elijas.
