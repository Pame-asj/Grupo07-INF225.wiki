## Quality issue 1

**Issue: Set the fields of this form explicitly instead of using `"__all__"`**

Archivo: Proyecto/AutoridadDocente/forms.py

Tipo: code smell

Severidad: mayor

Descripción: al usar `"__all__"` en un ModelForm reduce la mantenibilidad del código porque el formulario puede romperse si el modelo cambia, por lo que recomienda definir explícitamente todos los campos

Plan de acción: seguir la recomendación hecha por Sonarcloud y cambiar `"__all__"` por todos los campos correspondientes

## Quality issue 2

**Issue:**

Archivo: 

Tipo:

Severidad: 

Descripción:

Plan de acción:
