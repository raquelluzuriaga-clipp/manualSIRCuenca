---
description: >-
  El reporte de transacciones le permite revisar todo el historial de
  movimientos (ingresos y egresos) del punto de recargas.
---

# Consultar el Reporte de Transacciones de la Cuenta ABT

URL: [https://web-recaudo.clipp.app/#/recharge-points](https://web-recaudo.clipp.app/#/recharge-points)

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

#### Pasos para Consultar el Historial de Venta de Saldo

1. Acceso al Sistema PDV:
   * Inicie sesión en la plataforma o aplicación designada para el Punto de Venta / Agente de Recaudo.
2. Ubicación de la Sección de Reportes:
   * En la parte inferior de la vista.
3. Filtrado Inicial (Opcional):
   * Por defecto va a estar filtrado el día actual.
4.  Aplicación de Filtros:

    #### 1. Filtro por Rango de Fechas (Manual)

    Este filtro permite al agente especificar con precisión el período que desea consultar, ideal para la conciliación de cierres parciales o rangos específicos.

    * Año: Permite seleccionar el año de las transacciones mediante un menú desplegable (Ejemplo: 2025).
    * Mes: Permite seleccionar el mes de las transacciones mediante un menú desplegable (Ejemplo: Diciembre).
    * Del / Al: Campos numéricos que permiten seleccionar el día de inicio y el día de fin del rango de consulta (Ejemplo: Del 10 al 14).

    #### 2. Filtro Rápido Transaccional

    Este menú desplegable proporciona accesos directos a los períodos de consulta más comunes, actualizando el reporte inmediatamente sin necesidad de ingresar los datos manualmente.

    * Hoy: Muestra todas las transacciones realizadas durante el día actual (Ejemplo: domingo, 14 de diciembre).
    * Ayer: Muestra todas las transacciones realizadas durante el día anterior.
    * Mes actual: Muestra todas las transacciones desde el primer día hasta el último día del mes en curso.
    * Mes anterior: Muestra todas las transacciones del mes inmediatamente anterior al actual.
    * Mes posterior: Muestra todas las transacciones del mes inmediatamente posterior al actual (Este filtro se puede utilizar para la planificación o verificación de transacciones futuras si el sistema lo permite).

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

5. Revisión del Detalle de Venta:

* El reporte mostrará una lista de las transacciones de venta. Cada entrada incluirá:
  * Fecha registro: Indica cuándo se realizó la venta de saldo (Fecha y hora exacta).
  * Tipo: Debe ser Egreso, ya que el saldo salió de la cuenta del Punto de Venta para ser acreditado al cliente.
  * Egreso: El valor exacto que se restó de la cuenta del PDV. Este es el monto que se acreditó al cliente.
  * C. Anterior: El saldo que tenía el PDV antes de realizar la venta de saldo.
  * C. Nuevo: El saldo restante del PDV después de la venta.
  * Concepto/Motivo: Debe indicar claramente que se trató de una Recarga realizada, Venta de Saldo o un concepto similar.
  * Pasarela / Billetera: Indica el canal por el que se procesó (usualmente "Recarga" o el nombre del canal de agente).

6. Exportación (Opcional):

* Si es necesario para la contabilidad, utilice la opción de Exportar (a menudo en formato CSV o PDF) para guardar el reporte fuera del sistema.
