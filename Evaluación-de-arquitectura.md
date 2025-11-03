## Evaluación de Arquitectura

### Concern 1: Integridad de contenidos y control de acceso

**Explicación:**  
Los profesores deben poder crear y editar ensayos, mientras que los alumnos solo pueden responderlos y visualizar su retroalimentación. Además, todo cambio debe quedar trazado para garantizar responsabilidad y transparencia.

**Atributos de calidad impactados:**
- **Seguridad:** restringe acciones según roles (profesor/alumno).
- **Integridad:** evita alteraciones no autorizadas en los contenidos.
- **Mantenibilidad:** permite la actualización controlada de materiales educativos.

**Decisiones de arquitectura:**
- Implementar autenticación basada en roles con diferentes niveles de permisos.
- Registrar cada modificación en el sistema con metadatos de usuario y *timestamp*.
- Almacenar versiones de ensayos previas para asegurar trazabilidad.

**Impacto en la arquitectura:**  
La decisión de usar control de acceso por roles implica la inclusión de un módulo de autenticación y autorización central (posiblemente basado en Google Workspace). Esto refuerza la seguridad y control de cambios, pero aumenta la complejidad en la gestión de sesiones y permisos.

---

### Concern 2: Calidad y confiabilidad de gráficos

**Explicación:**  
Los reportes históricos deben mostrar datos correctos, consistentes y actualizados, manteniendo tiempos de respuesta adecuados incluso al aumentar la cantidad de registros.

**Atributos de calidad impactados:**
- **Exactitud:** garantiza que los gráficos reflejen fielmente los datos almacenados.
- **Rendimiento:** asegura tiempos de carga razonables.
- **Escalabilidad:** permite procesar mayores volúmenes de información a futuro.

**Decisiones de arquitectura:**
- Implementar verificación de integridad de datos antes de generar reportes.
- Utilizar una base de datos de reportes agregados o cacheados para consultas grandes, separada de la base transaccional.
- Generar resúmenes automáticos para optimizar consultas frecuentes.

**Impacto en la arquitectura:**  
Estas decisiones introducen una separación entre base de datos operativa y analítica, mejorando rendimiento y escalabilidad. Sin embargo, implica mayor esfuerzo en sincronización de datos y mantenimiento de consistencia entre ambas fuentes.

---

### Concern 3: Consistencia e integridad de calificaciones

**Explicación:**  
Las calificaciones deben ser precisas, trazables y reproducibles. Cualquier nota publicada debe poder ser verificada posteriormente mediante el mismo criterio de corrección.

**Atributos de calidad impactados:**
- **Consistencia:** asegura que el cálculo de notas sea atómico y confiable.
- **Reproducibilidad:** permite recalcular resultados usando las mismas reglas.
- **Disponibilidad:** confirma que las notas se guardan correctamente al enviarse.

**Decisiones de arquitectura:**
- Registrar cada envío de ensayo y su nota en la base de datos.
- Guardar las rúbricas y criterios de evaluación junto a cada resultado.
- Permitir recalcular notas en caso de revisión o actualización de criterios.

**Impacto en la arquitectura:**  
Se requiere una arquitectura centrada en la persistencia confiable de datos, con transacciones atómicas para evitar estados parciales. Esto mejora la consistencia y auditabilidad, aunque puede afectar el rendimiento en momentos de alta concurrencia.

---

## Trade-offs identificados

1. **Seguridad y trazabilidad vs. complejidad del sistema:**  
   Se privilegia la seguridad y la trazabilidad mediante un control de acceso por roles y registro de modificaciones. Este enfoque mejora la responsabilidad sobre los contenidos y evita alteraciones no autorizadas, pero aumenta la complejidad del sistema y la carga asociada a la autenticación y gestión de permisos.

2. **Rendimiento analítico vs. consistencia temporal:**  
   Se opta por separar la base de datos operativa de la base de datos destinada a reportes. Esta decisión mejora el rendimiento y la escalabilidad al generar gráficos y consultas analíticas, pero introduce el riesgo de inconsistencia temporal entre ambas fuentes de datos y requiere mecanismos adicionales de sincronización.

3. **Consistencia y verificabilidad vs. disponibilidad y almacenamiento:**  
   Se prioriza la consistencia y reproducibilidad de las calificaciones utilizando transacciones atómicas y almacenamiento de rúbricas junto a los resultados. Esto asegura confiabilidad y capacidad de verificación, aunque puede afectar la disponibilidad del sistema en escenarios de alta concurrencia y aumentar el uso de almacenamiento.

4. **Auditoría exhaustiva vs. volumen histórico y mantenimiento:**  
   Se implementa la persistencia de versiones históricas y auditorías de cambios para mantener un registro completo de modificaciones. Esta medida fortalece la integridad y transparencia del sistema, pero incrementa el volumen de datos históricos y la necesidad de tareas de mantenimiento periódico.


### Evidencia de registro (trabajo y tiempo)
- Concern 1 (Integridad y control de acceso): explicación, atributos, decisiones e impacto: `00 h : 45 m`
- Concern 2 (Calidad y confiabilidad de gráficos): explicación, atributos, decisiones e impacto: `00 h : 40 m`
- Concern 3 (Consistencia e integridad de calificaciones): explicación, atributos, decisiones e impacto: `00 h : 40 m`
- Trade-offs identificados: redacción de 4 trade-offs y justificación: `00 h : 45 m`
- Índice (resumen): síntesis y verificación de correspondencia con contenidos: `00 h : 10 m`
- Revisión — Consistencia terminológica y ortografía del contenido (solo secciones del hito): `00 h : 20 m` 
- Verificación — Estructura de encabezados y enlaces internos entre secciones: `00 h : 10 m` 

**Tiempo total: ** **03 h : 30 m**
