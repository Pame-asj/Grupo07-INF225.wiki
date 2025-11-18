## Quality issue 1

**Issue: Set the fields of this form explicitly instead of using `"__all__"`**

Archivo: Proyecto/AutoridadDocente/forms.py

Tipo: code smell

Severidad: mayor

Descripción: al usar `"__all__"` en un ModelForm reduce la mantenibilidad del código porque el formulario puede romperse si el modelo cambia, por lo que recomienda definir explícitamente todos los campos

Plan de acción: seguir la recomendación hecha por Sonarcloud y cambiar `"__all__"` por todos los campos correspondientes

## Quality issue 2

**Issue: Add a `<title>` tag to this page**

Archivo: Proyecto/AutoridadDocente/templates/base_docente.html

Tipo: bug

Severidad: mayor

Descripción: el archivo HTML no incluye la etiqueta `<title>`, afectando a la accesibilidad y experiencia de usuario. Como cada página HTML debe incluir esta etiqueta dentro del `<head>` por lo que la recomendación de Sonarcloud es agregar esta etiqueta al código.

Plan de acción: agregar la etiqueta `<title>` para mejorar la fiabilidad y usabilidad


***

## Tiempo estimado utilizado

Inspección del código, elección de las issues y documentación de resultados: **40 minutos**

Corrección de los quality issues y documentación de resultados: **20 minutos**