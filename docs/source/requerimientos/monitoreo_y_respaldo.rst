========================
Arquitectura de monitoreo
========================

:author: Jonatan Ahumada Fernández
:contact: box@jade.lat
:date: primera versión 2026-12-07, último build el |date|

Este documento describe la arquitectura técnica que permite recopilar,
procesar, almacenar y consultar información sobre el comportamiento
de la infraestructura de producción de Rodam Análisis.

Su propósito es documentar los componentes de la solución, sus
responsabilidades, las relaciones entre ellos y los mecanismos
utilizados para mantener la disponibilidad de la evidencia histórica.

El documento complementa el procedimiento de monitoreo, que establece
las actividades de planificación, evaluación y documentación de
resultados desde la perspectiva del sistema de gestión de calidad.

Visión general
==============


.. image:: ../assets/RW-640-monitorizacion.png
   :align: center

La arquitectura de monitoreo utiliza mecanismos automatizados de
captura y procesamiento ejecutados directamente en el servidor
de producción.

Se distinguen dos fuentes principales de información:

1. **Métricas del servidor:** observaciones periódicas de recursos
   de procesamiento y memoria.
2. **Registros de acceso de Apache:** información sobre las solicitudes
   HTTP recibidas por la aplicación y su distribución.

Los resultados se consolidan en archivos CSV locales. Posteriormente,
los registros se migran al almacenamiento remoto existente para
conservar evidencia histórica.

La ejecución y el mantenimiento de los mecanismos están programados
mediante cron.

Componentes principales
----------------------

La arquitectura comprende los siguientes componentes:

- Scripts Bash para captura, procesamiento y mantenimiento.
- Scripts Python para análisis de registros de Apache.
- Registros de acceso de Apache.
- Archivos CSV de métricas.
- Configuración de los mecanismos de almacenamiento.
- Tareas programadas mediante cron.
- Almacenamiento local y remoto.

Flujo general
-------------



El flujo puede resumirse de la siguiente manera:

1. Los mecanismos de captura obtienen información de las fuentes
   disponibles.
2. Los mecanismos de procesamiento generan estadísticas y registros
   consolidados.
3. Los resultados se almacenan en archivos CSV locales.
4. Las tareas de mantenimiento migran periódicamente los archivos
   históricos al almacenamiento remoto.
5. Los registros históricos se utilizan como fuente de evidencia
   para la elaboración de los informes de monitoreo.

Fuentes de información
======================

Métricas del servidor
---------------------

Las métricas del servidor se obtienen mediante herramientas del
sistema operativo y de inspección de procesos.

El mecanismo de captura registra observaciones periódicas sobre
la utilización de recursos.

Las métricas contempladas inicialmente son:

- Utilización de CPU.
- Utilización y disponibilidad de memoria.
- Consumo de memoria RSS de los procesos de Apache.

Estas observaciones permiten identificar condiciones de presión
sostenida sobre los recursos y variaciones en el comportamiento de
los procesos que atienden las solicitudes.

Registros de acceso de Apache
----------------------------

El análisis del tráfico HTTP utiliza los registros de acceso de Apache:

``/var/log/apache2/access.log``

Estos registros proporcionan información sobre las solicitudes
recibidas por el servidor, incluyendo su origen, recurso solicitado
y momento de recepción.

A partir de esta información se obtienen indicadores relacionados con:

- Cantidad de solicitudes por endpoint.
- Cantidad de solicitudes por dirección IP.
- Solicitudes por segundo (RPS).
- Distribución del tráfico entre distintas fuentes.
- Estimaciones indirectas de concurrencia.

Los resultados dependen de la información efectivamente registrada
por Apache y de los criterios de procesamiento implementados.

Las solicitudes recibidas no representan necesariamente usuarios
humanos o sesiones activas. Por tanto, los indicadores derivados
de estos registros deben interpretarse de acuerdo con su significado
técnico.

Captura y procesamiento
=======================

Captura de métricas del servidor
--------------------------------

El script ``medir_servidor.sh`` obtiene periódicamente las métricas
del servidor.

Su ejecución está programada cada cinco minutos.

Los resultados se registran en:

``/monitoring/metricas_servidor.csv``

El archivo conserva observaciones individuales, incluyendo la
referencia temporal necesaria para su procesamiento posterior.

Consolidación diaria del servidor
---------------------------------

El script ``servidor_reporte_dias.sh`` procesa las observaciones
acumuladas y genera estadísticas diarias.

Este procesamiento permite reducir el volumen de información que
debe evaluarse durante la revisión mensual, conservando indicadores
que describen el comportamiento de cada jornada.

Los estadísticos utilizados inicialmente son:

- Máximo.
- Mínimo.
- Promedio.
- Variabilidad.

Análisis de solicitudes HTTP
----------------------------

El procesamiento de los registros de Apache se realiza mediante
dos componentes:

``apache_analysis.sh``
   Obtiene y prepara la información de los registros de acceso
   de Apache para su análisis.

``stats.py``
   Procesa la información preparada y calcula estadísticas
   relacionadas con las solicitudes recibidas.

Los resultados se registran en:

``/monitoring/metricas_apache.csv``

El procesamiento se ejecuta diariamente y permite obtener indicadores
que complementan las observaciones de recursos del servidor.

Archivos de salida
------------------

Los archivos CSV constituyen la salida principal de los mecanismos
de captura y procesamiento.


``metricas_servidor.csv``
    Observaciones periódicas de recursos del servidor.

``metricas_apache.csv``
    Estadísticas derivadas de los registros de acceso de Apache.
Los archivos deben conservar la información temporal necesaria para
identificar el periodo al que corresponden.

Los cambios en su estructura deben evaluarse considerando su impacto
sobre los mecanismos de procesamiento y la comparabilidad histórica.

Automatización
==============

La ejecución de los mecanismos se programa mediante cron.

La programación contempla las siguientes actividades:

+----------------+------------------------------------------+------------------------------------------+
| Frecuencia     | Actividad                                | Componente                               |
+================+==========================================+==========================================+
| Cada 5 minutos | Captura de métricas del servidor         | ``medir_servidor.sh``                    |
+----------------+------------------------------------------+------------------------------------------+
| Diaria         | Consolidación de estadísticas del        | ``servidor_reporte_dias.sh``             |
|                | servidor                                 |                                          |
+----------------+------------------------------------------+------------------------------------------+
| Diaria         | Análisis de registros de Apache          | ``apache_analysis.sh`` y ``stats.py``    |
+----------------+------------------------------------------+------------------------------------------+
| Mensual        | Migración de registros de monitoreo      | ``backup_migration.sh``                  |
+----------------+------------------------------------------+------------------------------------------+
| Mensual        | Limpieza de registros acumulativos      | ``backup_cleaning.sh``                    |
+----------------+------------------------------------------+------------------------------------------+
| Mensual        | Limpieza de archivos históricos locales | ``backup_cleaning.sh`` o mecanismo        |
|                |                                          | correspondiente                          |
+----------------+------------------------------------------+------------------------------------------+

La programación exacta se mantiene en el crontab del usuario que
ejecuta las tareas.

Dependencias entre tareas
-------------------------

Las tareas de captura deben ejecutarse con una frecuencia que permita
obtener observaciones suficientes para el análisis posterior.

Las tareas de mantenimiento mensual tienen una dependencia
importante: la migración debe completarse satisfactoriamente antes
de limpiar los registros acumulativos.

La limpieza de los archivos activos debe condicionarse al resultado
de la migración correspondiente.

Esta dependencia evita eliminar información local que todavía no
haya sido transferida al almacenamiento histórico.

Almacenamiento y migración
==========================

Almacenamiento local
--------------------

Los archivos activos se almacenan en el directorio:

``/monitoring/``

Este directorio contiene los registros acumulativos utilizados por
los mecanismos de captura y procesamiento.

Los archivos permanecen disponibles localmente durante el periodo
de operación correspondiente.

Almacenamiento remoto
---------------------

La arquitectura utiliza el almacenamiento remoto existente para
conservar los registros históricos de monitoreo.

La transferencia se realiza mediante la infraestructura de respaldo
compartida, que utiliza rclone y el almacenamiento compatible con
S3 de Linode.

Los archivos históricos se organizan de acuerdo con su tipo y periodo.

La convención de nombres utiliza el periodo mensual:

``metricas_<tipo>_YYYYMM.csv``

Por ejemplo:

``metricas_servidor_202610.csv``
``metricas_apache_202610.csv``

La ubicación lógica de los archivos históricos es:

``monitoring/``

Migración mensual
-----------------

La migración mensual permite conservar los registros correspondientes
al periodo anterior.

El mecanismo utiliza las funciones comunes de transferencia del
sistema de respaldo.

La operación debe cumplir las siguientes condiciones:

- Identificar los archivos correspondientes al periodo que se desea
  archivar.
- Evitar volver a migrar archivos históricos.
- Transferir los archivos al destino remoto correspondiente.
- Identificar las fallas de transferencia.
- No eliminar los registros acumulativos cuando la migración falle.

La transferencia utiliza el mecanismo de carga con protección frente
a sobrescrituras accidentales, mediante ``copyto --ignore-existing``.

Por tanto, la existencia de un archivo remoto no demuestra por sí
sola que su contenido corresponda a una transferencia completa y
correcta. Los mecanismos de verificación deben considerarse al
evaluar la integridad del archivo histórico.

Limpieza de registros
---------------------

Los registros acumulativos deben limpiarse después de completar
satisfactoriamente la migración correspondiente.

La limpieza de archivos históricos locales responde a una política
de retención diferente.

Se distinguen, por tanto, dos operaciones:

- **Limpieza de registros acumulativos:** evita que los archivos
  activos crezcan indefinidamente.
- **Limpieza de archivos históricos locales:** elimina copias locales
  de periodos anteriores de acuerdo con la política de retención.

La eliminación de archivos históricos no debe comprometer la
disponibilidad de la evidencia conservada en el almacenamiento remoto.

Configuración
=============

Los scripts utilizan archivos de configuración para desacoplar
los parámetros operacionales de su implementación.

La configuración de los mecanismos de respaldo y migración se
mantiene mediante el archivo de entorno:

``/home/dev/.config/rodam.env``

La ubicación y los valores efectivos pueden variar según el entorno
de ejecución.

Entre los parámetros configurables se encuentran:

- Ubicación de los registros.
- Destino de almacenamiento remoto.
- Configuración de rclone.
- Parámetros de migración.
- Periodos de conservación.
- Parámetros de ejecución y pruebas.

La configuración de credenciales debe mantenerse separada del código
fuente y protegida de acuerdo con los controles de acceso aplicables.

Scripts y responsabilidades
============================

Monitoreo
---------

+-----------------------------+------------------------------------------------+
| Script                      | Responsabilidad                                |
+=============================+================================================+
| ``medir_servidor.sh``       | Captura periódica de métricas del servidor     |
+-----------------------------+------------------------------------------------+
| ``servidor_reporte_dias.sh``| Consolidación de estadísticas diarias del      |
|                             | servidor                                       |
+-----------------------------+------------------------------------------------+
| ``apache_analysis.sh``      | Preparación y análisis de registros de Apache  |
+-----------------------------+------------------------------------------------+
| ``stats.py``                | Cálculo de estadísticas derivadas del tráfico  |
|                             | HTTP                                           |
+-----------------------------+------------------------------------------------+

Infraestructura compartida de almacenamiento
---------------------------------------------

La arquitectura de monitoreo reutiliza mecanismos desarrollados
originalmente para el sistema de respaldo.

+------------------------------+--------------------------------------------------------------+
| Script                       | Responsabilidad                                              |
+==============================+==============================================================+
| ``backup_common.sh``         | Funciones comunes de configuración, transferencia y manejo   |
|                              | de archivos                                                  |
+------------------------------+--------------------------------------------------------------+
| ``backup_migration.sh``      | Migración periódica de archivos al almacenamiento remoto     |
+------------------------------+--------------------------------------------------------------+
| ``backup_cleaning.sh``       | Limpieza de archivos de acuerdo con los parámetros de        |
|                              | retención                                                    |
+------------------------------+--------------------------------------------------------------+
| ``backup_remote_cleaning.sh``| Limpieza de archivos históricos en el almacenamiento remoto  |
+------------------------------+--------------------------------------------------------------+

La reutilización de estos componentes permite mantener una
implementación consistente de las operaciones de almacenamiento
sin acoplar la lógica de medición a la lógica de transferencia.

Los scripts de monitoreo mantienen sus responsabilidades de captura
y procesamiento, mientras que los componentes compartidos se ocupan
de las operaciones generales de almacenamiento y mantenimiento.

Integridad y disponibilidad de la evidencia
============================================

Los archivos generados por los mecanismos de monitoreo constituyen
la fuente de información para la evaluación periódica.

La arquitectura debe permitir:

- Identificar el periodo al que corresponde cada archivo.
- Mantener disponibles los registros necesarios para el análisis.
- Detectar fallas de captura y procesamiento.
- Identificar fallas de transferencia.
- Evitar la eliminación prematura de registros.
- Conservar la relación entre archivos activos y archivos históricos.

La disponibilidad de un archivo no demuestra por sí misma que sus
datos sean completos o correctos.

La suficiencia e integridad de la evidencia deben evaluarse durante
la ejecución del procedimiento de monitoreo.

Mantenimiento y cambios
=======================

Los scripts, parámetros de configuración y tareas programadas forman
parte de la infraestructura que soporta el proceso.

Los cambios que puedan afectar la captura, procesamiento,
almacenamiento o interpretación de las métricas deben gestionarse
mediante los controles de cambio aplicables.

Las modificaciones deben evaluarse considerando su impacto sobre:

- La continuidad de las series históricas.
- La estructura de los archivos CSV.
- La comparabilidad entre periodos.
- La definición y cálculo de las métricas.
- La disponibilidad de la evidencia.
- La ejecución de las tareas programadas.

Cuando un cambio afecte la metodología de medición, debe documentarse
para evitar comparaciones incorrectas entre periodos.

Las actualizaciones de la aplicación o de los componentes del servidor
que requieran reinicio o recarga de Apache deben seguir el procedimiento
operacional establecido.

Limitaciones conocidas y evolución
==================================

La arquitectura corresponde a una primera implementación del sistema
de monitoreo.

Se identifican los siguientes aspectos susceptibles de mejora:

- Incorporar el registro sistemático de descargas de certificados.
- Completar la medición de solicitudes por dirección IP.
- Refinar los indicadores de concurrencia.
- Mejorar la caracterización del tráfico externo.
- Formalizar mecanismos de verificación de integridad de archivos
  migrados.
- Definir y documentar los periodos de retención local y remota.
- Establecer criterios para identificar interrupciones o insuficiencia
  de las observaciones.
- Evaluar la incorporación de nuevos indicadores de desempeño.

Los cambios deben mantener la trazabilidad entre los riesgos
operacionales definidos en el procedimiento de monitoreo y los
mecanismos técnicos utilizados para evaluarlos.
