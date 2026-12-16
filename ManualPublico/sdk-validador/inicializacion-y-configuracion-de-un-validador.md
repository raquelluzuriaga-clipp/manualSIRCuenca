---
description: >-
  Pasos técnicos y de gestión que se deben seguir para inicializar un nuevo
  dispositivo validador (el equipo en el bus o punto fijo que cobra el pasaje) y
  vincularlo al sistema central de ABT.
---

# Inicialización y Configuración de un Validador

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

#### Fases de Inicialización del Validador

**Fase 1: Preparación e Instalación del Software**

1. Descarga del SDK/Aplicación Validador: El equipo técnico descarga la versión más reciente del SDK (Software Development Kit) o la aplicación específica del validador.
2. Instalación del Software: Se procede a la instalación del SDK/Aplicación del validador en el dispositivo hardware.
3. Ejecución Inicial y Recolección de IMEI: Una vez instalado, se ejecuta la aplicación del validador por primera vez. El sistema está diseñado para:
   * Mostrar una pantalla de registro inicial.
   * Capturar y mostrar el IMEI (International Mobile Equipment Identity) único del dispositivo.
   * El técnico copia el IMEI mostrado por la aplicación.

**Fase 2: Registro en el Sistema de Gestión (Portal Web)**

4. Acceso al Portal de Gestión: El administrador del sistema accede al portal web de gestión de ABT.
5. Registro del Dispositivo: El administrador navega a la sección Gestión de Dispositivos o Validador y selecciona la opción de "Nuevo Registro".
6. Vinculación por IMEI: Se pega el IMEI copiado en el paso 3 y se registran los datos asociados al dispositivo (Ejemplo: Nombre de la unidad de transporte, ruta asignada, ubicación, etc.).
7. Asignación de Estado: Se asigna un estado inicial al validador, generalmente "Pendiente de Activación" o "Registrado".

**Fase 3: Conexión y Autenticación en el Validador**

8. Detección de Registro: Una vez que el dispositivo ha sido registrado exitosamente en el portal web (Fase 2), la aplicación del validador (que está ejecutándose) detecta automáticamente su registro en el sistema central.
9. Presentación de la Vista de Login: Tras detectar el registro, el validador cambia su pantalla inicial a la Vista de Login (Inicio de Sesión).
10. Autenticación del Operador (Login):
    * Un operador o supervisor con el rol específico de "device" (Dispositivo/Operador de Dispositivo) ingresa sus credenciales (celular/correo y contraseña) en la vista de login del validador.
    * Validación de Rol: El sistema valida que las credenciales sean correctas y que el usuario tenga el rol de "device" requerido para operar el validador.
11. Descarga de Claves de Seguridad: Si la autenticación es exitosa, el sistema central inicia la descarga de todas las claves de cifrado, parámetros operativos y reglas de negocio necesarias para que el validador funcione sin conexión (o de forma segura).
