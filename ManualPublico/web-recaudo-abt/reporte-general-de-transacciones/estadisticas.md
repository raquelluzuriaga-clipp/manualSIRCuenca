---
description: >-
  Transforma los datos del reporte de transacciones en gráficos interactivos
  para facilitar el monitoreo de ingresos y egresos en tiempo real.
---

# Estadísticas

URL: [https://web-recaudo.clipp.app/#/transaction](https://web-recaudo.clipp.app/#/transaction)

<figure><img src="../../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

#### 1. Configuración de la Consulta (Filtros)

Para generar las estadísticas, el administrador debe definir los parámetros de búsqueda en la parte superior:

* Segmentación Geográfica: Selección de Aplicativo (Movilízate), País (Ecuador) y Ciudad (Loja).
* Segmentación Técnica: Filtros por Billetera, Pasarela, Tipo y Motivo de la transacción.
* Periodo de Análisis: Selección obligatoria de Año (2025), Mes (Diciembre) y rango de días (ej. Del 17 al 18).
* Zona Horaria: Ajuste del reporte según la hora local para mayor precisión cronológica.

#### 2. Indicadores Clave de Desempeño (KPIs)

Basado en los filtros aplicados, el sistema calcula automáticamente los totales financieros del periodo:

<table data-header-hidden><thead><tr><th width="212.21307373046875"></th><th width="162.032958984375"></th><th></th></tr></thead><tbody><tr><td><strong>Indicador</strong></td><td><strong>Valor ejemplo</strong></td><td><strong>Descripción</strong></td></tr><tr><td>Movimiento de Egreso</td><td>339.30</td><td>Total debitado de las cuentas (pagos de pasaje/servicios).</td></tr><tr><td>Movimiento de Ingreso</td><td>378.10</td><td>Total acreditado a las cuentas (recargas de saldo).</td></tr><tr><td>Transacciones Realizadas</td><td>21</td><td>Volumen total de operaciones procesadas con éxito.</td></tr><tr><td>Deducción (Comisión)</td><td>0.00</td><td>Sumatoria de comisiones aplicadas en el rango de fechas.</td></tr></tbody></table>

#### 3. Visualización Gráfica e Interactividad

El panel presenta cuatro dimensiones de análisis mediante gráficos dinámicos. El usuario puede alternar la vista entre Gráfico de anillo, barras, línea o circular según su preferencia.

**Dimensiones de Análisis:**

* Tipo de Transacción: Proporción entre Ingresos y Egresos.
* Motivo de la Transacción: Clasificación por concepto (ej. Recarga PDV vs. Pago Validador).
* Pasarela de la Transacción: Distribución del uso de canales (ej. Validador, Red de Recargas, App).

**Funcionalidad de Lectura Detallada (Hover):**

El sistema permite una inspección precisa mediante la Lectura de Etiquetas:

* Al pasar el cursor (hover) sobre cualquier segmento del anillo o barra del gráfico, aparecerá automáticamente un cuadro emergente (tooltip).
* Este cuadro muestra el valor exacto en moneda y el porcentaje relativo que representa ese segmento sobre el total.

