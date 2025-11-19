## Análisis de Pruebas de carga

El endpoint elegido fue `/docente/preguntas/` el cual corresponde a la HU001

La prueba A fue realizada con 20 usuarios y funcionaba de manera estable, en 30 segundos se procesaron 2.442 solicitudes con un error de 0% y el tiempo de respuesta promedio fue de 206 ms con un máximo de 338 ms.

En cambio, la prueba B hecha con 50 usuarios concurrentes generó más de 212.000 solicitudes de las cuales el 98,86% terminaron en error, como se puede ver en el gráfico "Time vs Thread" los tiempos de respuesta se mantuvieron razonables hasta aproximadamente los 30 usuarios y después empiezan a aparecer fallos masivos, esto también se puede observar en el gráfico "Response Time Overview", por lo que se evidencia que el sistema no escala correctamente.

Como el sistema soporta hasta 30 usuarios concurrentes, pero colapsa con más, es probable que hayan limitaciones de concurrencia del entorno de ejecución, lo cual se puede deber a la falta de optimización de las vistas y consultas o a las limitaciones del servidor de desarrollo de Django al ejecutar "pyhton3 manage.py runserver", que es single-thread y no soporta el paralelismo o concurrencia real por lo que al aumentar la cantidad de usuarios el servidor se saturó, dejó de aceptar nuevas conexiones y generó timeouts.
 
---
## Tiempos utilizados:

Realización de pruebas: **1 hora**

Análisis: **30 minutos**