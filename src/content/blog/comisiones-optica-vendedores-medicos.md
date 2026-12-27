---
title: 'Comisiones en una óptica: cómo liquidar a vendedores y médicos sin planillas'
description: 'Cómo calcular las comisiones de vendedores y de los médicos que derivan pacientes en una óptica: base neta sin IVA, órdenes entregadas, multifocales y notas de crédito.'
publishedAt: 2026-12-27
category: 'Guías de uso ProFactur'
tags:
  - Ópticas
  - Comisiones
  - Reportes
  - Gestión comercial
author: 'Valentina Ríos'
faqs:
  - q: '¿Sobre qué base se calculan las comisiones?'
    a: 'Sobre el neto sin IVA de la venta de cada orden entregada en el período. Así la comisión no depende del IVA ni del medio de pago.'
  - q: '¿Comisiona una orden que todavía está en el laboratorio?'
    a: 'No. Comisionan las órdenes entregadas. Las que están confirmadas pero todavía no se entregaron aparecen aparte, como "En curso", para saber qué va a comisionar el mes próximo.'
  - q: '¿Puedo pagar un porcentaje distinto por multifocales?'
    a: 'Sí. Cada vendedor o médico tiene su porcentaje general y un porcentaje especial que se aplica a las órdenes con cristales multifocales.'
  - q: '¿Qué pasa si hay una devolución?'
    a: 'La nota de crédito resta en el período en que se emite. Si la orden ya comisionó el mes anterior, la corrección aparece en el mes de la nota de crédito.'
  - q: '¿Las comisiones generan asientos contables?'
    a: 'No. El reporte de comisiones es una herramienta de gestión: muestra cuánto corresponde pagar a cada persona y se descarga en PDF para liquidar.'
draft: false
---

En muchas ópticas, fin de mes llega con la misma tarea: revisar los trabajos entregados, separar qué vendió cada uno, qué pacientes derivó cada médico y calcular porcentajes en una planilla. Basta un trabajo devuelto o un multifocal con otra comisión para que los números no cierren.

El **módulo Óptica de ProFactur** guarda en cada orden quién vendió y quién derivó, y calcula las comisiones solo.

## 1. Cargá a quién se le paga comisión

En **Óptica → Vendedores y médicos**, cada persona tiene:

- su **categoría** (vendedor o médico) y su matrícula, si es médico;
- un **porcentaje de comisión**;
- un **porcentaje especial para multifocales**, si lo pagás distinto.

Al armar una orden de trabajo, en el resumen se eligen el vendedor y el médico que derivó. El médico se completa solo desde la receta. Si alguien escribió un nombre a mano, la pantalla lo lista para que lo asocies a una persona de la lista.

## 2. Las reglas del cálculo

El reporte de **Comisiones** sigue reglas simples:

- **Solo comisionan las órdenes entregadas** en el período elegido. Un trabajo en el laboratorio todavía no comisiona.
- **La base es el neto sin IVA** de la venta, así el impuesto no infla la comisión.
- **Las notas de crédito restan** en el período en que se emiten.
- Las órdenes con **comprobante interno** también comisionan y se marcan como "Interno".

![Reporte de comisiones por persona y por orden](/images/optica/comisiones.webp)

## 3. Qué muestra el reporte

- **Totales del período**: órdenes entregadas, base neta y comisión total de vendedores y de médicos.
- **Por persona**: órdenes, base neta, porcentaje aplicado y comisión.
- **Detalle por orden**: persona, orden, fecha de entrega, paciente, comprobante, base, porcentaje y comisión.
- **En curso**: las órdenes confirmadas que todavía no se entregaron, para anticipar el mes próximo.

Con **Imprimir / PDF** te queda el documento listo para liquidar o para mandarle al contador.

## 4. Quién lo ve

El reporte de comisiones es del **administrador**. El óptico atiende y arma las órdenes, pero no ve cuánto cobra cada uno. Las comisiones tampoco generan asientos contables: si el estudio las necesita, el administrador le pasa el PDF.

## Para seguir leyendo

- [Sistema para ópticas: de la receta a la entrega](/blog/sistema-para-opticas)
- [Señas en una óptica: cuándo se factura y cómo entra al Libro IVA](/blog/senas-optica-factura-libro-iva)
- [Guía del módulo Óptica](https://profactur.com/docs/modulo-optica#comisiones)

¿Querés dejar de liquidar comisiones a mano? [Escribinos por WhatsApp](https://wa.me/5491157528188?text=Hola%2C%20quiero%20conocer%20el%20m%C3%B3dulo%20%C3%93ptica%20de%20ProFactur) y te mostramos el módulo con datos de ejemplo.
