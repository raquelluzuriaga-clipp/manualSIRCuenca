---
description: >-
  Herramienta de seguridad y auditoría diseñada para monitorear el acceso a las
  plataformas (Web y Móvil). Permite identificar quién, cuándo y desde dónde se
  está ingresando al sistema.
---

# Reporte de Sesiones del Sistema

URL:[https://web-recaudo.clipp.app/#/statistics-session](https://web-recaudo.clipp.app/#/statistics-session)

<figure><img src="../.gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

#### 1. Configuración de la Consulta (Filtros de Auditoría)

Para obtener datos precisos de las sesiones, el administrador debe configurar los siguientes parámetros:

* Identificación del Origen: Selección del Aplicativo (Movilízate, Clipp, 1Ktaxi) y el Tipo de Usuario (Cliente).
* Especificaciones Técnicas: Filtro por App y Plataforma (Android, iOS o Web).
* Temporalidad de acceso: Definición del rango mediante Año (2025), Mes (Diciembre) y los días específicos (Del 01 al 31).
* Criterio de Agrupación: Permite organizar los resultados según la F. creación (Inicio de sesión) o F. actualización (Última actividad registrada).

#### 2. Indicadores de Actividad de Sesión

El sistema procesa la información y presenta un resumen cuantitativo de los accesos:

<table data-header-hidden><thead><tr><th width="217.06549072265625"></th><th width="129.90179443359375"></th><th></th></tr></thead><tbody><tr><td><strong>Métrica</strong></td><td><strong>Valor Reportado</strong></td><td><strong>Descripción</strong></td></tr><tr><td>Total de Sesiones</td><td>113</td><td>Sumatoria global de inicios de sesión en el periodo.</td></tr><tr><td>Distribución por Origen</td><td>66 / 113</td><td>Ejemplo de volumen de sesiones segmentadas por canal.</td></tr><tr><td>Usuarios Únicos</td><td>1111</td><td>Cantidad de identificadores únicos (Celulares) que accedieron.</td></tr></tbody></table>

#### 3. Visualización Estadística (Gráficos de Barras)

A diferencia de otros reportes, el módulo de sesiones utiliza predominantemente Gráficos de Barras para comparar el rendimiento y la estabilidad de los accesos:

* Estadística por Aplicativo: Compara el volumen de ingresos entre Clipp, Movilízate y otros aplicativos vinculados.
* Estadística por Plataforma: Muestra la preferencia de acceso de los usuarios (ej. predominancia de dispositivos Android sobre otros sistemas).
* Estadística de Login: Refleja la frecuencia de inicios de sesión exitosos a lo largo del tiempo, permitiendo identificar picos de uso del sistema.

**Funcionalidad de Lectura Detallada (Hover):**

Al igual que en el módulo financiero, se mantiene la Lectura de Etiquetas:

* Al pasar el cursor (hover) sobre cualquier barra del gráfico, se activará un cuadro con el valor exacto de sesiones.
* En esta configuración, el sistema muestra el número absoluto de ingresos; la opción de "Porcentaje" se encuentra desactivada por defecto para priorizar el conteo real de accesos.
