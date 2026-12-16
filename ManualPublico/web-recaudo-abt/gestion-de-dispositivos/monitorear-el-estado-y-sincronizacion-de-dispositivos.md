---
description: >-
  Permite supervisar el estado de sincronización y los indicadores clave de
  desempeño (KPI) de cada validador en la red, incluyendo saldos, tarifas,
  formas de pago (listas blancas) y ubicación.
---

# Monitorear el Estado y Sincronización de Dispositivos

<figure><img src="../../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

### Proceso para Monitorear el Estado y Sincronización de Dispositivos (RF-WEB) 📈

INTRODUCCIÓN:

El módulo Gestión / Dispositivo permite a los administradores supervisar el estado de sincronización y los indicadores clave de desempeño (KPI) de cada validador en la red, incluyendo saldos, formas de pago (listas blancas) y ubicación.

***

#### A. Monitorear el Estado de Sincronización y Procesos

<figure><img src="../../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

La tabla principal en la sección Gestión / Dispositivo muestra el estado de varios procesos de sincronización para cada validador:

* Online: Indica si el usuario inició sesión y comenzó la sincronización. Se representa con un círculo verde o rojo.
* Init: Indica que el dispositivo completó la sincronización inicial. Se representa con un círculo verde o rojo.
* Estado: Muestra el estado general del dispositivo.
* Actualizar Balance Saldo de billeteras (% Billetera): Muestra el porcentaje de la actualización del saldo de las billeteras digitales.
* Actualizar formas de pago - F.D.P (% F.D.P): Muestra el porcentaje de la actualización de las formas de pago o listas blancas.
* Actualizar tarifas (Políticas tarifarias): Muestra el estado de la actualización de las tarifas.
* Última transacción: Indica la fecha y hora de la última transacción registrada por el dispositivo.

***

#### B. Consultar Detalle de Sincronización

<figure><img src="../../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

Siga estos pasos para ver información detallada de los procesos de sincronización:

1. Asegúrese de estar en la sección Gestión / Dispositivo.
2. En la tabla, localice la columna % Billetera o % F.D.P (Formas de Pago - Listas Blancas).
3. Haga clic en el porcentaje (ejemplo: _0.11%_) de la fila del dispositivo que desea consultar.
4. Se abrirá una ventana emergente con el detalle de la sincronización.
5. Para % Billetera, la ventana muestra la cantidad de billeteras Por descargar y las Descargadas.
6. Para % F.D.P, la ventana muestra los totales del proceso de descarga de las Formas de Pago.

***

#### C. Consultar Detalle de Tarifas

<figure><img src="../../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

Siga estos pasos para ver el detalle de las tarifas aplicadas a un dispositivo:

1. Asegúrese de estar en la sección Gestión / Dispositivo.
2. En la tabla, localice la columna Tarifas.
3. Haga clic en el número (ejemplo: _5_) que indica la cantidad de tarifas asociadas a la fila del dispositivo.
4. Se abrirá una ventana emergente titulada Detalle de las tarifas.
5. La ventana muestra la Tarifa (ejemplo: _Normal_, _Estudiantil_), el Valor, y las Reglas (Políticas) de la tarifa.

***

#### D. Consultar Última Conexión y Ubicación (Geolocalización)

<figure><img src="../../.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>

Siga estos pasos para ver la ubicación más reciente del dispositivo:

1. Asegúrese de estar en la sección Gestión / Dispositivo.
2. Presione el ícono de ubicación (parecido a un _pin_ de mapa) ubicado en la columna Acciones al inicio de la fila del dispositivo.
3. Al presionar el ícono, se mostrará una ventana emergente sobre el mapa en el lado derecho de la pantalla.
4. Esta ventana muestra la Ubicación en tiempo real del equipo, incluyendo el Alias, la Placa, la Latitud, y la Longitud de la última ubicación reportada.
5. El dispositivo también se marca con un punto rojo en el mapa para indicar su posición.
