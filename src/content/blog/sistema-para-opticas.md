---
title: 'Sistema para ópticas: de la receta a la entrega con factura electrónica'
description: 'Qué tiene que resolver un sistema de gestión para ópticas en Argentina: pacientes, recetas, órdenes de trabajo con laboratorio, seña, saldo, factura con CAE al entregar y comisiones.'
publishedAt: 2026-12-27
category: 'Guías de uso ProFactur'
tags:
  - Ópticas
  - Órdenes de trabajo
  - Recetas
  - Gestión comercial
author: 'Victoria Suárez'
faqs:
  - q: '¿Qué diferencia a una óptica de un comercio común a la hora de facturar?'
    a: 'Que la venta no termina en el mostrador. El cliente encarga un trabajo, deja una seña, el pedido pasa por un laboratorio y recién días después se entrega y se cobra el saldo. El sistema tiene que seguir ese trabajo de punta a punta y facturar en el momento correcto.'
  - q: '¿Puedo cobrar la seña hoy y emitir la factura cuando entrego?'
    a: 'Sí. En ProFactur la seña genera una venta "pendiente de facturar" por el total de la orden. Cuando entregás el trabajo, esa misma venta recibe su número y su CAE de ARCA: no se emite una segunda factura.'
  - q: '¿Cómo se evita fabricar un cristal fuera de rango?'
    a: 'Al armar la orden, el sistema sugiere primero los cristales cuyo rango cargado cubre la graduación de la receta. Los demás se pueden elegir igual, pero quedan marcados con un aviso para confirmar con el laboratorio.'
  - q: '¿Qué pasa con los datos de salud de los pacientes?'
    a: 'Los datos personales del paciente se guardan cifrados, solo los usuarios con permiso clínico ven las recetas y el sistema registra cada acceso a una ficha. El cajero cobra pero no ve la historia clínica.'
  - q: '¿Cómo activo el módulo Óptica?'
    a: 'Se activa por cuenta a pedido: escribinos por WhatsApp y lo dejamos listo, con las familias de productos Armazón, Cristal y Tratamiento creadas para cargar tu catálogo.'
draft: false
---

En una óptica, la venta casi nunca termina en el mostrador. El paciente llega con una receta y elige un armazón. Después se definen los cristales y los tratamientos, el paciente deja una **seña**, el trabajo va al **laboratorio** y unos días más tarde vuelve, se entrega y se cobra el **saldo**. Si el sistema solo sabe emitir facturas, todo lo que pasa entre la seña y la entrega queda en cuadernos, planillas o en la memoria de alguien.

Esta guía repasa qué tiene que resolver un sistema para ópticas y cómo lo hace el **módulo Óptica de ProFactur**, que convive con la facturación electrónica de siempre.

![Inicio de la óptica en ProFactur con trabajos para hoy, atrasados, en laboratorio y listos para entregar](/images/optica/tablero.webp)

## 1. El paciente y su receta, ordenados

Todo empieza por la ficha del paciente. La búsqueda se hace por **DNI, nombre o teléfono**, y en la ficha se ven sus recetas y todos sus trabajos. La ficha guarda también la **cobertura** (particular, PAMI, IOMA u otra obra social) y **cómo conoció la óptica**, un dato que después alimenta el tablero de inicio.

La receta se carga ojo por ojo, de lejos y de cerca: esfera, cilindro, eje, adición, prisma, altura y DNP. Hay dos detalles que en el día a día ahorran problemas:

- **Validaciones con aviso.** Si la adición no coincide entre lejos y cerca, o si la graduación de cerca no da lejos más la adición, el sistema lo marca para revisarlo contra la receta de papel.
- **Recetas que no se pisan.** Una receta guardada no se edita: se *corrige*, y cada corrección es una versión nueva con su motivo. Las órdenes ya hechas conservan la receta con la que se fabricaron.

## 2. La orden de trabajo, paso a paso

El corazón del módulo es la **orden de trabajo**. Se arma con un asistente de siete pasos: paciente, receta, armazón, cristales, tratamientos, resumen y seña. Nada se guarda hasta el final.

![Paso Cristales: arriba los cristales que entran en el rango de la graduación](/images/optica/cristales.webp)

El paso de **cristales** marca la diferencia. Arriba aparecen los cristales cuyo rango cubre la graduación de esa receta, y abajo los que quedan fuera, marcados con un aviso. En el mismo paso se cargan las **medidas de montaje** de cada ojo (DNP de lejos, de cerca y altura). En el resumen se elige el laboratorio, y la **fecha prometida** se calcula sola con los días de entrega de ese taller.

## 3. Seña, laboratorio y entrega

Cada orden pasa por cinco estados: **Presupuestada → Confirmada → En laboratorio → Lista para entregar → Entregada**. Avanza en un solo sentido y cada cambio queda en una línea de tiempo con fecha y usuario.

- **La seña** se cobra en la caja con el carrito ya armado, y la orden pasa sola a *Confirmada*.
- **El laboratorio** recibe una orden impresa con la graduación, las medidas y las firmas de entrega y recepción. El paciente figura solo con sus iniciales.
- **El saldo** entra con un recibo imputado a la misma venta. Si corresponde, se puede bonificar hasta un 20 %, siempre antes de facturar.
- **La entrega** exige el saldo en cero, y en ese momento la venta recibe su **CAE**.

El inicio del módulo responde las preguntas de todos los días: qué se entrega hoy, qué se atrasó, qué está en el taller y qué espera al cliente.

## 4. Vendedores, médicos y comisiones

Muchas ópticas pagan comisión a sus vendedores y a los médicos que derivan pacientes. El módulo guarda el porcentaje de cada persona, con un porcentaje especial para multifocales. A fin de mes, el reporte toma las órdenes entregadas, calcula sobre el **neto sin IVA** de la venta, descuenta las notas de crédito y se descarga en PDF.

## 5. Cada uno ve lo que le toca

- El **óptico** atiende, carga recetas y órdenes, y cobra.
- El **cajero** cobra, pero no ve la historia clínica.
- El **contador** ve ventas, recibos, Libro IVA y contabilidad, pero no los datos de los pacientes.

Los datos personales del paciente se guardan cifrados.

Si te preguntás cómo impactan las señas en el IVA, lo explicamos en [Señas en una óptica: cuándo se factura y cómo entra al Libro IVA](/blog/senas-optica-factura-libro-iva).

## Cómo empezar

El módulo Óptica se activa por cuenta. Podés ver todas sus pantallas en [profactur.com/opticas](https://profactur.com/opticas) y la guía paso a paso en la [documentación del módulo](https://profactur.com/docs/modulo-optica). Si querés verlo con datos de ejemplo, [escribinos por WhatsApp](https://wa.me/5491157528188?text=Hola%2C%20tengo%20una%20%C3%B3ptica%20y%20quiero%20conocer%20el%20m%C3%B3dulo%20%C3%93ptica).
