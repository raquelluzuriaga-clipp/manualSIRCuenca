---
description: >-
  Este proceso comienza después de que el  sistema ha descargado las claves de
  seguridad. Garantiza que el validador tenga los parámetros necesarios para su
  funcionamiento.
---

# Sincronización Inicial de Datos del Validador

<figure><img src="../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

#### Pasos de la Sincronización Inicial

1. Activación de la Sincronización:
   * Después de iniciar sesión correctamente, el validador muestra la interfaz de información del dispositivo (Placa, Alias, Estado Activo).
   * El operador presiona el botón Vincular Dispositivo. Esta acción inicia el proceso de descarga de datos.
2. Descarga y Almacenamiento de Datos Operativos:
   * El sistema central (a través de los servicios backend) inicia la transferencia de información necesaria para la operación diaria.
   * Estos datos se almacenan en la base de datos local del validador (SQLite) y en el almacén de claves (Key Store Android).
3. Visualización de los Datos Sincronizados:
   * El validador procesa la descarga y despliega la información sincronizada en su interfaz.
   * En las pantallas del validador se observa cómo los campos se pueblan con los datos recibidos (Ejemplo: el campo Balance se actualiza con un valor numérico alto; el campo DNI se actualiza con listas de IDs).
4. Finalización del Proceso:
   * Una vez completada la sincronización de todos los datos necesarios, el validador está completamente inicializado y listo para comenzar a operar, procesar pasajes y realizar la validación de medios de pago.

#### Tablas de Datos Sincronizadas

La sincronización inicial se enfoca en descargar tablas de datos esenciales para la operación segura y funcional del validador.

* Tarifario
  * Contiene las políticas tarifarias vigentes.
  * Este dato se refleja en el campo Tarifario del validador.
* Balance
  * Contiene la información de las billeteras o cuentas de fondos.
  * Este dato se refleja en el campo Balance del validador.
* DNI o ID Tarjeta (Listas Blancas)
  * Contiene las listas blancas de los medios de pago autorizados (Ejemplo: Cédulas de Identidad/DNI).
  * Este dato se refleja en el campo DNI del validador.
* Transacciones
  * Contiene un registro inicial de transacciones o el estado necesario para la operación.
  * Este dato se refleja en el campo Transacciones realizadas del validador.
