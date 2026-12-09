Proceso de respaldo de PostgreSQL
===================================

:author: Jonatan Ahumada Fernández
:contact: box@jade.lat
:date: primera versión 2026-12-09

Objetivo
--------

Establecer el procedimiento mediante el cual se generan, transfieren y conservan copias de respaldo de las bases de datos PostgreSQL utilizadas por Rodam WebLab.

El proceso busca mantener copias recuperables de la información, disponer de una copia externa al servidor de producción y aplicar políticas periódicas de conservación para administrar el almacenamiento disponible.

Alcance
-------

El proceso comprende las siguientes actividades:

* Generación periódica de copias de respaldo de PostgreSQL.
* Almacenamiento temporal de las copias en el servidor de producción.
* Transferencia de los archivos a Object Storage.
* Aplicación de políticas de conservación sobre las copias locales.
* Aplicación de políticas de conservación sobre las copias remotas.

Vision general 
-----------------------

.. image:: ../assets/RW-103-arquitectura-respaldo.png

El proceso está implementado mediante scripts Bash independientes, ejecutados automáticamente por tareas programadas mediante ``cron``.

La generación de respaldos y su administración posterior están desacopladas:

* ``pg_backup.sh`` realiza la generación de los respaldos. Tanto de la base de datos individual como del cluster 
* ``backup_migration.sh`` transfiere los archivos locales a Object Storage.
* ``backup_local_cleaning.sh`` aplica las políticas de conservación sobre los archivos locales.
* ``backup_remote_cleaning.sh`` aplica las políticas de conservación sobre los archivos remotos.
* ``backup_common.sh`` proporciona funciones compartidas para el manejo de archivos, fechas y transferencias.

Los scripts de migración y limpieza utilizan la configuración centralizada de ``rodam.env``, que contiene los parámetros necesarios para acceder al almacenamiento remoto y definir las políticas de conservación.

Procedimiento
-------------

1. Generación de respaldos
~~~~~~~~~~~~~~~~~~~~~~~~~~~ 

El script ``pg_backup.sh`` realiza la generación periódica de copias de las bases de datos PostgreSQL.

Los respaldos se generan en formato SQL comprimido mediante GZIP y se almacenan inicialmente en el directorio local:

``/home/dev/backups/``

Los archivos generados incorporan la fecha de ejecución en su nombre, lo que permite identificar y administrar individualmente cada copia.

Esta actividad es ejecutada mediante ``postgres.crontab``.

2. Transferencia a almacenamiento remoto
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El script ``backup_migration.sh`` identifica los archivos de respaldo disponibles en el almacenamiento local y realiza su transferencia a Object Storage.

La transferencia utiliza Rclone y los parámetros de autenticación definidos en ``rodam.env``.

Durante la migración, los archivos reciben el nombre correspondiente a su convención de almacenamiento remoto. De esta manera, las copias quedan identificadas mediante una nomenclatura uniforme, independiente de su nombre original.

La actividad es ejecutada mediante ``dev.crontab``.

3. Conservación de respaldos locales
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El script ``backup_local_cleaning.sh`` aplica las políticas de conservación sobre los archivos almacenados en el directorio local de respaldos.

La política determina cuáles archivos deben conservarse y cuáles pueden eliminarse, de acuerdo con su antigüedad y los parámetros definidos en ``rodam.env``.

Esta actividad permite controlar el consumo de almacenamiento del servidor de producción.

4. Conservación de respaldos remotos
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El script ``backup_remote_cleaning.sh`` aplica las políticas de conservación sobre los archivos almacenados en Object Storage.

La evaluación se realiza a partir de la fecha identificada en el nombre de cada archivo y los parámetros de conservación establecidos en ``rodam.env``.

Los archivos que cumplen los criterios de eliminación son retirados del almacenamiento remoto.

Esta actividad es ejecutada periódicamente mediante ``dev.crontab``.

Programación y automatización
-----------------------------

Las actividades se distribuyen entre dos configuraciones de ``cron``:

* ``postgres.crontab``: programa la generación de respaldos mediante ``pg_backup.sh``.
* ``dev.crontab``: programa la transferencia a Object Storage y las tareas de conservación local y remota.

La programación debe mantener una secuencia compatible con el ciclo de vida de los respaldos: generación, transferencia y posterior aplicación de las políticas de conservación.

Configuración
-------------

Los parámetros operativos se centralizan en ``rodam.env``. Entre ellos se encuentran:

* Credenciales y parámetros de acceso a Object Storage.
* Directorio local de respaldos.
* Destino remoto de los archivos.
* Parámetros de conservación local.
* Parámetros de conservación remota.
* Opciones de ejecución de las tareas de mantenimiento.

Esta separación permite modificar los parámetros operativos sin introducir cambios en la lógica de los scripts.

Registros
---------

Las actividades de migración y conservación generan registros de ejecución en:

``/home/dev/django-project/mysite/logs/backup_cleaning.log``

Estos registros permiten consultar las operaciones realizadas sobre los archivos, incluyendo las transferencias y las decisiones de conservación o eliminación.

Los registros constituyen evidencia técnica de la ejecución de las tareas automatizadas y facilitan la investigación de incidencias operativas.

Postcondiciones
---------------

Al finalizar satisfactoriamente el ciclo de respaldo:

* Se dispone de copias SQL comprimidas generadas a partir de PostgreSQL.
* Las copias destinadas al almacenamiento externo se encuentran transferidas a Object Storage.
* Los archivos locales y remotos se encuentran sujetos a sus respectivas políticas de conservación.
* Las operaciones de mantenimiento cuentan con registros de ejecución.

Anexos
------

* Diagrama de arquitectura: ``RW-103-arquitectura-respaldo.plantuml``.
* Scripts de respaldo y mantenimiento: directorio ``/home/dev/scripts/``.
* Configuración de tareas programadas: ``dev.crontab`` y ``postgres.crontab``.
