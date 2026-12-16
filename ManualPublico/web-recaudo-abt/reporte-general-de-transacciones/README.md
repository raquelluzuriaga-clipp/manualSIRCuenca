---
description: >-
  Centraliza cada evento que ocurre en el ecosistema, sin importar el canal
  (App, Web Agente, Validador u Operación Administrativa).
---

# Reporte General de Transacciones

URL: [https://web-recaudo.clipp.app/#/transaction](https://web-recaudo.clipp.app/#/transaction)

<figure><img src="../../.gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>

#### Estructura y Campos del Reporte

Para facilitar su análisis, los campos se agrupan en tres categorías principales:

**1. Identificación y Contexto**

* ID Transacción: Código único (UUID) para rastreo técnico. Útil para localizar un movimiento específico en la base de datos.
* Fecha registro: Marca de tiempo exacta (ISO 8601). En el ejemplo: 2025-12-05 21:42:16.
* Aplicativo / País / Ciudad: Ubicación lógica y geográfica de la operación.
* Estado: Código de respuesta del servidor (Ej. 200 significa operación exitosa).

**2. Dinámica Financiera (El Corazón del Reporte)**

Aquí es donde se diferencia una recarga de un pago:

* Tipo:&#x20;
  * Egreso: El dinero sale de la cuenta del usuario (Pago de pasaje).
  * Ingreso: El dinero entra a la cuenta del usuario (Recarga de saldo).
* Egreso / Ingreso: Valores numéricos del movimiento.
* S. Anterior: Saldo que tenía la cuenta antes de la transacción.
* S. Nuevo: Saldo resultante después de la transacción.
* Comisión / Descuento: Valores adicionales aplicados (Ej. comisiones por uso de pasarela).

**3. Detalles Operativos**

* Concepto / Motivo: Descripción humana de la transacción.
* Billetera: La cuenta interna afectada (Ej. Pay).
* Pasarela: El canal técnico procesador (Ej. Validador para pasajes o Payphone/DeUna para recargas).

#### Análisis del Ejemplo: Pago de Pasaje (Débito)

A continuación un ejemplo de una transacción de débito.

<table data-header-hidden><thead><tr><th width="146.95086669921875"></th><th width="186.4263916015625"></th><th></th></tr></thead><tbody><tr><td><strong>Campo</strong></td><td><strong>Valor en el Ejemplo</strong></td><td><strong>Interpretación</strong></td></tr><tr><td>Tipo</td><td>Egreso</td><td>Se restó dinero de la cuenta del cliente.</td></tr><tr><td>Dato Cliente</td><td>Pasaje | 0.10</td><td>Identifica que el cobro es por una tarifa de 0.10.</td></tr><tr><td>Egreso</td><td>0.10</td><td>El monto exacto debitado.</td></tr><tr><td>S. Anterior</td><td>10.00</td><td>El usuario tenía 10 dólares antes de subir al bus.</td></tr><tr><td>S. Nuevo</td><td>9.90</td><td>Al usuario le quedan 9.90 dólares tras el pago.</td></tr><tr><td>Concepto</td><td>Pago en validador: 3</td><td>El cobro se realizó en el validador con ID #3.</td></tr><tr><td>Pasarela</td><td>Validador</td><td>La transacción fue física, detectada por el hardware del bus</td></tr></tbody></table>
