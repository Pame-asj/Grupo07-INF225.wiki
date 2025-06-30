### Los aspectos que lograron ser trabajados (los cuales deben ser coherentes con las HU documentadas).

Durante el desarrollo del proyecto se implementaron las funcionalidades descritas por las Historias de Usuario documentadas, abarcando tanto la perspectiva del estudiante como la del docente:

- Acceso a ensayos filtrados por curso y colegio del estudiante.

- Visualización y selección de ensayos disponibles para ser respondidos.

- Resolución de ensayos por parte del estudiante, con almacenamiento de sus respuestas.

- Gestión de ensayos por parte de la autoridad docente (creación, edición y publicación).

- Retroalimentación automática: visualización de puntaje, porcentaje de respuestas correctas, y comparación entre respuestas del estudiante y las correctas.

- Filtro de ensayos disponibles por tema o nivel de dificultad.

Estas funcionalidades fueron implementadas conforme a los criterios de aceptación definidos en las HU, y se encuentran en funcionamiento dentro del sistema.

### Identificar las principales funcionalidades y la o las historias de usuario con las que se asocian (matriz de trazabilidad).

| Funcionalidad                                                             | HU001 | HU002 | HU004 | HU005 |
| ------------------------------------------------------------------------- | :---: | :---: | :---: | :---: |
| Visualización de ensayos disponibles según colegio y nivel del estudiante |   X   |       |       |   X   |
| Resolución de ensayos y registro automático de respuestas y puntaje       |   X   |       |   X   |       |
| Gestión de ensayos por parte del docente                                  |       |   X   |       |       |
| Visualización de resultados anteriores del estudiante                     |       |       |   X   |       |
| Comparación detallada entre respuestas correctas e incorrectas            |       |       |   X   |       |
| Filtros por tema y dificultad para ensayos disponibles                    |       |       |       |   X   |


### Indicar si lograron cumplir con los objetivos que como grupo se plantearon. Como grupo deben ser capaces de responder la pregunta: ¿Fue un éxito el proyecto?

Como grupo consideramos que se logró cumplir con los objetivos planteados, ya que se desarrolló una plataforma web local, que permite como objetivo principal ayudar a estudiantes practicar ensayos PAES, añadiendo criterios que personalizan el flujo de los estudiantes, según su colegio y nivel, por otra parte los docentes pueden administrar estos ensayos de forma sencilla. Las funcionalidades implementadas dieron pie a completar lo indicado en las Historias de Usuario y en la definición de los criterios de aceptación.

### Dependiendo de la apreciación que tengan como grupo respecto al punto anterior, indiquen los principales puntos que influyeron en el resultado del proyecto.

- Claridad en la planificación: Las Historias de Usuario fueron bien definidas y respaldadas por el ayudante Felipe, facilitando el desarrollo.

- Diseño modular: Plataformas como Django, y el diseño modular que permite http, hizo el proyecto fácil de modificar y escalable.

- Integración con datos reales (API SIP): Asegura integridad y autenticidad en el manejo de colegios, cursos y usuarios.

- Validación temprana con pruebas de usuario que orientaron el desarrollo hacia una mejor experiencia de uso.