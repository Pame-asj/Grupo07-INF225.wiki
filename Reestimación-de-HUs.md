## Escala de Story Points

La inspección del código usando SonarCloud reveló problemas de mantenibilidad, estructuras de formularios, HTML incompletos y malas prácticas en ciertas secciones del código, y si bien no todas las Historias de Usuario fueron implementadas, éstas probablemente heredan estas complejidades. Considerando todo esto se ajustó la escala de Story Points con un rango mayor para reflejar mejor las tareas con gran incertidumbre por lo tanto la complejidad real del proyecto.

Ahora usaremos: **1, 2, 3, 5, 8, 13** (mayor número = más esfuerzo/incertidumbre).

---

## Reestimación de HUs


| HU | SP anterior| SP ajustada | Justificación |
|---|---:|---:|---|
| **HU001** (preguntas "libres")  | **3** | **5** | Se detectaron issues en los formularios asociados a esta área (como el uso de `fields = "__all__"`) por lo que refleja mayor complejidad de mantenibilidad |
| **HU002** (carga de resultados) | **5** | **8** | Aunque no se alcanzó a implementar, la inspección reveló varios issues con code smells y validaciones similares en código que está relacionado con esta HU por lo que implicaría una mayor complejidad en comparación a la estimada originalmente |
| **HU003** (Gráficos) | **3** | **3** | La inspección no evidenció problemas en esta sección, por lo que la complejidad real coincide con la estimación inicial |
| **HU004** (Reportes) | **5** | **8** | Aun que no se desarrolló, se mostraron problemas en plantillas HTML bases y mantenibilidad de vistas que son importantes para la generación de reportes |
| **HU005** (Google Classroom) | **2** | **2** | No está implementada y la inspección no reveló problemas relacionados por su complejidad se mantiene |

---

## Análisis de precisión  de las estimaciones

En general las estimaciones iniciales fueron un poco más optimistas de lo que realmente eran, de las HUs ya implementadas la 1 fue más compleja de lo previsto y la 3 fue acorde con la estimación, para la HU 5 se mantuvo la estimación, mientras que las otras HUs que no se alcanzaron a implementar en el semestre fueron subestimadas al no contemplar todos los problemas de mantenibilidad y fiabilidad que aparecieron durante la inspección.

---

Tiempo utilizado en reestimar y analizar los cambios:  **40 minutos**

