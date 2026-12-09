Plan de monitoreo de infraestructura
==================================
:author: Jonatan Ahumada Fernández
:contact: box@jade.lat
:date:  primera versión 2026-12-07, último build el |date|

Objetivo
--------

Establecer los criterios y actividades necesarios para elaborar reportes periódicos de monitoreo de la infraestructura de WebLab.

El monitoreo busca dar una apreciación cualitativa de los riesgos identificados, sustentada en las métricas cuantitativas disponibles. El reporte permite observar el comportamiento de la infraestructura, identificar situaciones que requieren atención y documentar las limitaciones de la información obtenida.

Motivación
---------

El proceso de monitoreo se formalizó a raíz del incidente RW-629, el primer incidente de infraestructura registrado en la historia de WebLab. Su propósito inicial es dar seguimiento al comportamiento de la infraestructura después de las modificaciones realizadas para atender dicho incidente.

Los riesgos considerados fueron identificados y categorizados por el desarrollador con base en su experiencia con la aplicación y tomando como guía el apéndice O3 de GAMP 2022.

La identificación de estos riesgos no es exhaustiva. Los riesgos adicionales y las mejoras metodológicas que se identifiquen durante la elaboración de los reportes podrán incorporarse al backlog, de acuerdo con su costo, beneficio y priorización por parte de la entidad regulada.

Alcance
------

El monitoreo comprende los riesgos relacionados con el desempeño, los recursos, la carga de red y las solicitudes externas que llegan a la infraestructura de WebLab.

Se consideran las siguientes fuentes de información:

- Métricas de utilización del servidor recopiladas mediante scripts de monitoreo.
- Registros de acceso de Apache y sus estadísticas derivadas.
- Información de descargas de certificados consultada en la aplicación.

El reporte se elabora a partir de los datos disponibles para el periodo evaluado. La disponibilidad y continuidad de las fuentes pueden variar; por tanto, no todos los riesgos necesariamente contarán con información suficiente en todos los periodos.

Riesgos y métricas
------------------

Los riesgos considerados en el proceso son los siguientes:

.. list-table::
   :header-rows: 1
   :widths: 5 30 20 40 35

   * - ID
     - Riesgo
     - Categoría GAMP
     - Métrica o indicador
     - Fuente
   * - 1
     - Presión de CPU sostenida
     - Desempeño y recursos
     - Estadísticos diarios y mensuales de utilización de CPU
     - ``medir_servidor.sh``, ``servidor_reporte_dias.sh``
   * - 2
     - Presión de memoria sostenida
     - Desempeño y recursos
     - Estadísticos diarios y mensuales de utilización de memoria
     - ``medir_servidor.sh``, ``servidor_reporte_dias.sh``
   * - 3
     - Acumulación de worker size en proceso de carga
     - Desempeño y recursos
     - Estadísticos diarios y mensuales del RSS de los procesos de Apache y cantidad de workers predominantes
     - ``medir_servidor.sh``, ``servidor_reporte_dias.sh``
   * - 4
     - Fuga de requests por endpoint a nivel de la aplicación
     - Desempeño y recursos
     - Máximo diario de solicitudes por endpoint
     - ``access.log``, ``apache_analysis.sh``, ``stats.py``
   * - 5
     - Número de usuarios simultáneos
     - Red y carga
     - Número de IP distintas identificadas por día; máximo diario y promedio mensual
     - ``access.log``, ``apache_analysis.sh``, ``stats.py``
   * - 6
     - Picos de RPS
     - Red y carga
     - Estadísticos diarios de RPS y promedio mensual de los máximos diarios
     - ``access.log``, ``apache_analysis.sh``, ``stats.py``
   * - 7
     - Picos de RPS externas
     - Intrusión
     - Días con solicitudes identificadas como sondeos externos y RPS máximo asociado
     - ``access.log``, ``apache_analysis.sh``, ``stats.py``
   * - 8
     - Número de descargas de certificado
     - Red y carga
     - Cantidad de descargas durante el periodo y promedio diario cuando corresponda
     - Dashboard de carga diaria de la aplicación
   * - 9
     - Sobrecarga de requests por una misma fuente
     - Red y carga
     - Estadísticos diarios y mensuales de solicitudes identificadas por dirección IP
     - ``access.log``, ``apache_analysis.sh``, ``stats.py``

Las categorías corresponden a la clasificación utilizada para organizar los riesgos del monitoreo. No constituyen por sí mismas una declaración de criticidad GxP.

Consideraciones sobre las métricas
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **Usuarios simultáneos:** el número de IP distintas por día es un indicador indirecto de actividad. No representa una medición directa de concurrencia ni permite establecer por sí solo cuántos usuarios estuvieron conectados simultáneamente.
- **Solicitudes externas:** la identificación de solicitudes externas se basa en la interpretación de las rutas y patrones observados en los registros de Apache. Es un indicador inferencial y no una clasificación exhaustiva del tráfico.
- **Descargas de certificados:** esta información se consulta en el dashboard de carga diaria. En el estado actual del proceso, no se dispone de un registro histórico automatizado y consolidado de esta métrica.
- **Solicitudes por fuente:** las solicitudes se agrupan por dirección IP. La dirección IP no permite identificar inequívocamente a una persona o usuario de la aplicación.
- **Solicitudes por endpoint:** los máximos diarios permiten identificar rutas con una cantidad elevada de solicitudes, pero no determinan por sí solos si existe un problema arquitectónico.

Frecuencia y periodo de monitoreo
---------------------------------

Las métricas del servidor se recopilan automáticamente cada cinco minutos. A partir de estas observaciones se generan estadísticas diarias que sirven como base para el análisis del periodo.

Las métricas derivadas de los registros de Apache se obtienen mediante el procesamiento de los registros de acceso y la generación de estadísticas diarias.

La información de descargas de certificados se consulta manualmente en el dashboard de carga diaria.

El reporte consolida la información disponible por mes. Para cada elaboración se debe indicar expresamente el intervalo de fechas cubierto, incluyendo los periodos parciales cuando corresponda.

Metodología de elaboración del reporte
--------------------------------------

1. Identificar el periodo
~~~~~~~~~~~~~~~~~~~~~~~~~

   Establecer las fechas inicial y final del periodo que se va a evaluar. Registrar cualquier particularidad que afecte su cobertura, como el inicio reciente de una medición, la ausencia de registros o cambios relevantes en la infraestructura.

2. Recopilar las métricas del servidor
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Consultar los datos recopilados por los scripts de monitoreo y sus estadísticas diarias.

   Para los riesgos de CPU y memoria, considerar las observaciones individuales disponibles y sus estadísticas descriptivas:

   - Promedio.
   - Mínimo y máximo.
   - Desviación estándar.
   - Percentil 95.
   - Proporción de observaciones iguales o superiores al 80 %.

   Para el riesgo asociado al tamaño de los workers, considerar:

   - RSS promedio, mínimo y máximo.
   - Desviación estándar del RSS.
   - Cantidad de workers predominantes.

   Los valores deben interpretarse teniendo en cuenta la configuración de la infraestructura durante el periodo. Un cambio en la cantidad de workers o en los recursos disponibles puede afectar la comparabilidad entre meses.

3. Recopilar las métricas de Apache
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Consultar las estadísticas obtenidas a partir de los registros de acceso de Apache.

   Según la disponibilidad de los datos, considerar:

   - Para las solicitudes por endpoint: el mayor conteo diario y la ruta correspondiente.
   - Para el número de usuarios: promedio, máximo y mínimo de IP distintas por día.
   - Para los picos de RPS: promedio, mediana y máximo de los máximos diarios; considerar también el RPS promedio diario cuando esté disponible.
   - Para las solicitudes externas: cantidad y proporción de días en que se identificaron sondeos, junto con el RPS máximo asociado.
   - Para las solicitudes por fuente: promedio, mediana, máximo, mínimo y desviación estándar de las solicitudes agrupadas por IP.

   Cuando sea relevante, inspeccionar los registros disponibles para contextualizar los máximos observados. Tener presente que la rotación de los registros puede limitar la posibilidad de reconstruir eventos históricos.

4. Consultar las descargas de certificados
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Consultar la información disponible en el dashboard de carga diaria de la aplicación.

   Consolidar el número de descargas correspondiente al periodo. Cuando se disponga de información suficiente, calcular el promedio diario.

   Indicar expresamente que esta métrica se obtiene mediante consulta manual y que no cuenta con un registro histórico automatizado y consolidado en el proceso actual.

5. Consolidar los resultados
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Organizar los resultados por mes y por riesgo. Para cada uno, registrar:

   - El identificador y nombre del riesgo.
   - La métrica disponible.
   - Los valores estadísticos obtenidos.
   - Un comentario que describa el comportamiento observado.

   Cuando no existan datos suficientes, indicarlo expresamente. No sustituir la ausencia de información por una interpretación favorable.

6. Interpretar los resultados
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Analizar los resultados de cada riesgo considerando:

   - La magnitud y frecuencia de los valores observados.
   - La evolución respecto de los periodos anteriores.
   - La presencia de máximos o episodios atípicos.
   - Los cambios de infraestructura y de configuración que puedan explicar diferencias entre periodos.
   - La relación posible entre los indicadores y los incidentes o modificaciones de la aplicación.
   - Las limitaciones de las fuentes y de los métodos de medición.

   La interpretación debe distinguir entre los datos observados y las hipótesis que se formulen para explicarlos. Cuando la información no permita establecer una causa, dejar constancia de esa incertidumbre.

   No se deben establecer conclusiones de causalidad únicamente a partir de coincidencias temporales entre métricas y eventos.

7. Emitir un veredicto por riesgo
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Asignar a cada riesgo un veredicto cualitativo sustentado en los resultados y su interpretación.

   Se utilizan los siguientes veredictos:

   - **Controlado:** la información disponible no evidencia una condición que requiera atención inmediata durante el periodo evaluado.
   - **Necesita atención:** se observan condiciones que requieren seguimiento, investigación o posibles acciones mitigadoras.
   - **No evaluable:** la información disponible es insuficiente para emitir una apreciación fundamentada.

   Cada veredicto debe acompañarse de una justificación. El veredicto no reemplaza el análisis de los datos ni constituye una garantía de ausencia de riesgo.

8. Identificar acciones de mejora
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   Cuando el análisis identifique situaciones que requieran seguimiento, registrar las posibles acciones mitigadoras.

   También se podrán documentar mejoras del propio proceso de monitoreo, como nuevas métricas, automatización de consultas o conservación de información histórica.

   Las mejoras propuestas deben distinguirse de las capacidades que ya están implementadas. Su ejecución queda sujeta a priorización y evaluación de costo/beneficio.

Estructura del reporte
----------------------

El reporte periódico debe contener, como mínimo, las siguientes secciones:

1. **Objetivo:** propósito del reporte y riesgos considerados.
2. **Alcance:** periodo cubierto y disponibilidad de información.
3. **Reporte de riesgos por mes:** resultados cuantitativos y comentarios por riesgo.
4. **Indagaciones específicas:** análisis complementarios relacionados con incidentes, cambios de infraestructura o comportamientos observados.
5. **Conclusión:** veredicto y justificación para cada riesgo.
6. **Mejoras posibles:** acciones mitigadoras y oportunidades de mejora del proceso de monitoreo.

El reporte debe conservar las observaciones sobre datos faltantes, limitaciones metodológicas y cambios de infraestructura que condicionen la interpretación de los resultados.

Postcondiciones
---------------

Al finalizar la elaboración del reporte se debe contar con:

- Una consolidación de las métricas disponibles para el periodo.
- Una apreciación cualitativa de cada riesgo evaluable.
- La identificación explícita de los riesgos que no pudieron evaluarse.
- Una justificación para los veredictos emitidos.
- Un registro de las posibles acciones mitigadoras y mejoras identificadas.

Limitaciones conocidas
----------------------

El proceso se encuentra en una etapa inicial de implementación. Por tanto, sus resultados están sujetos a las siguientes limitaciones:

- No existe una línea base histórica completa que permita comparar el comportamiento actual con el de la infraestructura antes de los cambios realizados para atender RW-629.
- Las métricas de Apache dependen de los registros de acceso disponibles y de su conservación.
- La identificación de usuarios mediante direcciones IP es indirecta y puede producir atribuciones incorrectas.
- La identificación de tráfico externo se basa en inferencias derivadas de los registros.
- Las descargas de certificados se consultan manualmente y no se conservan actualmente como una serie histórica automatizada.
- La consolidación y el análisis del reporte son actividades manuales.

Estas limitaciones deben considerarse al interpretar los resultados. Su resolución podrá abordarse progresivamente mediante las mejoras identificadas durante el monitoreo.
