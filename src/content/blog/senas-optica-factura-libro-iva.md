---
title: 'Señas en una óptica: cuándo se factura y cómo entra al Libro IVA'
description: 'Guía para ópticas y sus contadores: cómo registrar la seña de un trabajo, cuándo emitir la factura con CAE y en qué período entra al Libro IVA Digital.'
publishedAt: 2026-12-27
category: 'Facturación electrónica'
tags:
  - Ópticas
  - Señas
  - Libro IVA Digital
  - Contadores
author: 'Santiago Pérez'
faqs:
  - q: '¿La seña de un trabajo óptico se factura al cobrarla o al entregar?'
    a: 'Depende del criterio que defina el contador para la operación. ProFactur permite dejar la venta pendiente de facturar y emitir la factura con CAE al entregar el trabajo. Si para la óptica la seña debe facturarse al cobrarse (por ejemplo, porque congela el precio), conviene definirlo con el contador antes de elegir cómo registrarla.'
  - q: '¿Una venta pendiente de facturar entra al Libro IVA Digital?'
    a: 'No. Entra cuando recibe su CAE, con la fecha de la factura. Una seña de diciembre que se entrega en enero aparece en el Libro IVA de enero.'
  - q: '¿Se emiten dos facturas, una por la seña y otra por el saldo?'
    a: 'No. La seña crea una venta por el total de la orden. El saldo se cobra con un recibo imputado a esa venta, y al entregar se factura esa misma venta por el total.'
  - q: '¿Qué pasa si la obra social cubre el 100 % del trabajo?'
    a: 'Una orden en $0 se registra como comprobante interno, porque ARCA no autoriza comprobantes sin importe. Los comprobantes internos no integran el Libro IVA Digital.'
  - q: '¿El contador puede ver las recetas de los pacientes?'
    a: 'No. El rol Contador ve ventas, recibos, cajas, compras, Libro IVA y contabilidad, pero no tiene acceso a pacientes, recetas ni órdenes de trabajo.'
draft: false
---

En una óptica, el cobro y la entrega casi nunca coinciden. El paciente encarga los anteojos y deja una seña. El trabajo pasa unos días en el laboratorio y recién después se entrega y se cobra el saldo. Para el contador, la pregunta es concreta: **¿cuándo se factura y en qué mes se declara?**

Esta nota explica cómo registra ProFactur cada momento del trabajo, para que óptica y estudio contable lean los mismos números.

## El recorrido de un trabajo, en tres momentos

| Momento | Qué se registra | Libro IVA Digital |
|---|---|---|
| **Seña** | Una venta por el **total** de la orden, *pendiente de facturar*, con la seña como primer pago | No entra: todavía no hay comprobante |
| **Saldo** | Un recibo imputado a esa misma venta | No aplica |
| **Entrega** | La misma venta recibe número y **CAE**, con la fecha de la entrega | Entra en el período de la factura |

Una sola venta recorre todo el trabajo, de la seña a la entrega. No hay una factura por la seña y otra por el saldo: se factura **una vez, por el total**, cuando el trabajo se entrega.

## Por qué la fecha de la factura manda

ProFactur guarda dos fechas en la venta. Una es la **fecha operativa**, cuando se cobró la seña. La otra es la **fecha fiscal**, cuando se emitió el CAE. El Libro IVA Digital toma la fecha fiscal, así que una seña de diciembre que se entrega en enero se declara en **enero**.

Eso explica una diferencia que a veces sorprende. Los reportes comerciales del sistema, como las ventas del día, el inicio de la óptica o el ranking de productos, cuentan la venta en diciembre, porque usan la fecha de la venta e incluyen lo pendiente de facturar. El Libro IVA la cuenta en enero. **Los dos números están bien: miden cosas distintas.**

> Si para la óptica la seña debe facturarse en el momento del cobro (por ejemplo, porque congela el precio del trabajo), conviene definirlo con el contador antes de elegir cómo se registra la venta. El modo "Facturar al entregar" difiere la factura hasta la entrega.

## Comprobante interno y órdenes en $0

Al cobrar la seña también se puede registrar la operación como **comprobante interno**. En ese caso no pasa por ARCA y no integra el Libro IVA.

Las órdenes que la obra social cubre al 100 % quedan en **$0**. Siempre se registran como comprobante interno, porque ARCA no autoriza comprobantes sin importe.

## Bonificaciones y devoluciones

- La **bonificación del saldo** (hasta el 20 % del total) se aplica antes de facturar, así que la factura ya sale por el importe bonificado.
- Una vez emitida la factura, cualquier corrección se hace con [nota de crédito](/blog/nota-de-credito-electronica), igual que en cualquier comercio.

## Qué ve el contador

El rol **Contador** ve:

- las ventas, los recibos, las cajas y las compras de toda la empresa;
- el Libro IVA Digital, con la descarga de los TXT del período;
- la contabilidad.

**No ve** pacientes, recetas ni órdenes de trabajo: los datos de salud quedan fuera de su alcance. Las comisiones a vendedores y médicos son un reporte de gestión que no genera asientos. Si el estudio las necesita para liquidar, el administrador le pasa el PDF.

## Para seguir leyendo

- [Sistema para ópticas: de la receta a la entrega](/blog/sistema-para-opticas)
- [La guía del módulo Óptica, con la sección para el contador](https://profactur.com/docs/modulo-optica#contador)
- [Qué es el CAE y por qué importa](/blog/que-es-el-cae)

¿Llevás la contabilidad de una óptica y querés ver cómo queda cada operación? [Escribinos por WhatsApp](https://wa.me/5491157528188?text=Hola%2C%20soy%20contador%20de%20una%20%C3%B3ptica%20y%20quiero%20conocer%20ProFactur).
