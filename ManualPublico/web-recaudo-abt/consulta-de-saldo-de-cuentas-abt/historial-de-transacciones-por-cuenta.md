---
description: El Reporte de Pagos es la vista granular de una cuenta ABT específica.
---

# Historial de Transacciones por Cuenta

URL: [https://web-recaudo.clipp.app/#/balance-pay](https://web-recaudo.clipp.app/#/balance-pay)

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

#### Campos del Reporte de Pagos

Cada registro en este historial contiene los siguientes datos clave para el análisis:

* Fecha y Hora del Registro: El momento exacto en que el sistema procesó la transacción. Es fundamental para cronometrar el uso del servicio por parte del usuario.
* Tipo de Movimiento:
  * Ingreso (Crédito): Aumenta el saldo de la cuenta (Ej. Recargas realizadas en PDV, transferencias recibidas o bonos).
  * Egreso (Débito): Disminuye el saldo de la cuenta (Ej. Pago de pasajes en validadores, transferencias enviadas).
* Valor / Monto: La cantidad exacta de dinero que entró o salió de la cuenta.
* Concepto o Motivo: Descripción breve del origen del movimiento.
  * Pago Bus NQS: Indica un cobro de pasaje en un validador.
  * Recarga realizada: Indica una compra de saldo en un punto de venta.
* Saldo Anterior (S. Anterior): El saldo que tenía el usuario justo antes de que ocurriera la transacción.
* Saldo Nuevo (S. Nuevo): El saldo resultante después de procesar el movimiento.

Este reporte detallado permite realizar tres tipos de validaciones críticas:

1. Conciliación Matemática: Permite verificar que la operación Saldo Anterior ± Monto = Saldo Nuevo se cumpla en cada fila. Si esta lógica falla, se identifica un error en el núcleo del sistema.
2. Detección de Saldos Negativos y Concurrencia: A través de este reporte se puede auditar si un usuario logró realizar múltiples pagos de pasaje de forma simultánea (ataque de concurrencia), lo que podría llevar la cuenta a un saldo negativo excesivo no permitido por las reglas de negocio.
3. Auditoría de Versiones: Cada transacción está ligada a una versión incremental de la cuenta. Este reporte permite ver si hay "saltos" en las versiones, lo que indicaría que alguna transacción no se registró correctamente en el historial pero sí afectó el saldo.
