<img width="1083" height="529" alt="image" src="https://github.com/user-attachments/assets/20ab74fb-890f-42fe-922e-99b9b14394ba" />

A este modelo de dominio actualizado con los nuevos requisitos del cliente se le han hecho las siguientes modificaciones:
* Para abarcar el requerimiento de importar resultados históricos, se puede usar la entidad Resultados que ya se tenía, pero se le han añadido los atributos Fuente y Fecha para cubrir lo histórico.
* Para el requerimiento de poder marcar preguntas como "en blanco", se añadió el atributo EsBlanco en Pregunta, y se agregó una nueva entidad Etiqueta con su atributo Nombre la cual se asocia a Pregunta.
* Para el requerimiento de crear gráficos por tipo de pregunta y datos históricos se crea la entidad Respuesta con sus atributos esCorrecta y Tiempo, la cual se relaciona con Estudiante y Pregunta, para registrar cómo un estudiante respondió a cada pregunta y mejorar el análisis de los resultados.
* Para el requerimiento de la sincronización con Google Classroom se creó la entidad Clase Externa que tiene como atributo Id plataforma y Plataforma, y se relaciona con la entidad Curso.