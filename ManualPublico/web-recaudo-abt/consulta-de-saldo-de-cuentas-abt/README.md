---
description: >-
  Permite supervisar la liquidez total del sistema y auditar el estado
  individual de cada cuenta de usuario, garantizando la transparencia y la
  integridad del dinero digital circulante.
---

# Consulta de Saldo de Cuentas ABT

URL: [https://web-recaudo.clipp.app/#/balance-pay](https://web-recaudo.clipp.app/#/balance-pay)

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

#### Indicadores Globales (Resumen Ejecutivo)

En la parte superior del reporte, se presentan métricas consolidadas que ofrecen una visión panorámica del sistema:

* Total de Usuarios: Indica la cantidad de cuentas ABT registradas y activas en el ecosistema.
* Total de Dinero en Cuentas: La sumatoria exacta de todos los saldos disponibles de los usuarios. Representa la responsabilidad financiera total del sistema hacia los ciudadanos.

***

#### Detalle de Cuentas (Cuerpo del Reporte)

El reporte presenta una tabla detallada con los siguientes campos para cada cuenta de usuario:

<table data-header-hidden><thead><tr><th width="184.36083984375"></th><th></th></tr></thead><tbody><tr><td><strong>Campo</strong></td><td><strong>Descripción y Función</strong></td></tr><tr><td>Datos del Usuario</td><td>Información de identidad vinculada (Nombres completos, Cédula/DNI, Correo electrónico y Teléfono).</td></tr><tr><td>Saldo Actual</td><td>El monto disponible en tiempo real que el usuario posee para realizar pagos de pasaje o transferencias.</td></tr><tr><td>Versión Actual</td><td>Un número incremental que cambia con cada transacción. Es vital para el control de concurrencia y evita duplicidad de gastos.</td></tr><tr><td>Hash de Cuenta</td><td>Firma digital de seguridad única. Sirve para verificar que el saldo no ha sido manipulado externamente; si el hash no coincide con los datos, la cuenta se bloquea por seguridad.</td></tr><tr><td>Estado</td><td>Indica la condición operativa de la cuenta (ej. Activa, Suspendida, En revisión).</td></tr><tr><td>Pagos (Acción)</td><td>Botón o enlace que permite navegar directamente al historial específico de transacciones de esa cuenta para realizar auditorías detalladas.</td></tr></tbody></table>

#### Funcionalidades y Herramientas de Auditoría

1. Búsqueda Específica:
   * Permite localizar una cuenta rápidamente ingresando el número de cédula o el correo electrónico del usuario para atender reclamos de saldo.
2. Validación de Integridad:
   * El administrador puede cotejar el Saldo Actual con el historial de Pagos. La suma de los ingresos (recargas) menos los egresos (pasajes) debe coincidir matemáticamente con el saldo mostrado.
3. Monitoreo de Versiones:
   * Si una cuenta presenta una Versión Actual inusualmente alta en poco tiempo, puede indicar un uso intensivo o un posible intento de ataque por fuerza bruta que debe ser investigado.

