## HU Prioridad (segunda)
Elegimos la HU003 (Gráficos por etiquetas – Docente) como segunda prioridad porque transforma los datos en información para la toma de decisiones pedagógicas (fortalezas/debilidades, cursos y periodos). Va en conjunto con la HU001 (etiquetas y preguntas libres), por lo que valida temprano que nuestra estructura de datos y filtros funcionan de punta a punta. Aporta alto valor visible al usuario (panel simple con porcentajes correctas/incorrectas) con esfuerzo menor (3 SP usando consultas agregadas y Chart.js) y bajo riesgo técnico: no requiere flujos complejos ni integraciones externas. Además, deja lista la base para futuras HUs (gráficos para estudiantes, reportes/exportación y comparación con datos oficiales).

---

# Elección de los endpoints


Se eligieron **dos endpoints operativos** y distintos:

- `Endpoint A` **Crear ensayo (Docente):** `POST /docente/ensayos/crear/`
- `Endpoint B` **Gráficos por etiquetas (Docente):** `GET /docente/graficos/`

Cada endpoint refleja un escenario funcional diferente (HU de **gestión** y HU de **análisis**).

> Código de pruebas: `AutoridadDocente/tests/test_endpoints.py`


# Diseño de dos pruebas por endpoint

Para cada endpoint se definieron dos casos de prueba con `input`, `output` y `contexto`.

### `Endpoint A` Crear ensayo (Docente)

| Caso | Input / Contexto de ejecución | Output esperado |
|---|---|---|
| **A1 – Válido (equivalencia)** | Docente autenticado. Form con datos mínimos válidos: `titulo`, `nivel (choice)`, `colegio`. | 302 (redirect) tras creación. Ensayo existe en BD. |
| **A2 – Inválido (frontera)** | Docente autenticado. Falta campo obligatorio `titulo`. | 200 (se re-muestra el formulario) y errores en `form.errors["titulo"]`. |

### `Endpoint B` Gráficos por etiquetas (Docente)

| Caso | Input / Contexto de ejecución | Output esperado |
|---|---|---|
| **B1** Acceso sin login (excepción esperada) | Petición no autenticada a `/docente/graficos/`. | **302** (redirección a login). |
| **B2** Docente + datos (equivalencia) | Docente autenticado. Existen `Tag`, `Pregunta libre` con esa etiqueta y 1 respuesta correcta en BD de pruebas. Query: `?tags=[id_tag]`. | 200, usa template `graficos.html`. Contexto consistente: `data_labels=[tag]`, `data_correctas=[1]`, `data_incorrectas=[0]`, `total_global=1`. |

---

# Estrategias de prueba: Equivalencias y Fronteras

- **Equivalencias (casos “normales”)**: probamos con datos válidos típicos para confirmar que el flujo funciona (A1 al crear ensayo y B2 al ver gráficos).

- **Fronteras (límite de validación)**: probamos justo cuando falta un dato obligatorio (A2 sin `titulo`). Comprobar que el sistema rechaza entradas incompletas.

- **Excepción esperada (acceso)**: probamos sin iniciar sesión (B1) y verificamos la redirección al login. *Sirve para asegurar que el endpoint está protegido*.

Con estos tres tipos se cubre uso normal, errores de entrada y seguridad básica.




# Implementación

- Framework: **unittest** (vía `django.test.TestCase`).
- 1 clase por endpoint, 2 métodos de prueba por clase. `setUpClass/tearDownClass` + `setUpTestData` para crear usuarios, ensayos, preguntas, etiquetas y respuestas.

# Ejecución

<img width="1062" height="768" alt="image" src="https://github.com/user-attachments/assets/5354f9ff-b6fe-4b11-9894-92ea6de0bfa2" />


## Evidencia de registro — HU003 (Gráficos por etiquetas)
- **Vista + Template de Gráficos (Chart.js)** — implementación, filtros por etiquetas y render de barras apiladas. `01 h : 10 m`
- **Agregación de datos** — consulta por etiquetas (correctas/incorrectas), contexto y tabla resumen. `00 h : 50 m`
- **Seeder de resultados** — comando `seed_resultados` para sumar intentos y respuestas de prueba. `00 h : 50 m`
- **Integración de navegación + ajuste de template** — link “Gráficos” y corrección JS con `json_script`. `01 h : 20 m`

**Tiempo total HU003:** **03 h : 00 m**

---

## Evidencia de registro — Pruebas (unittest) por endpoints
- **Diseño de casos** — selección de 2 endpoints y 2 pruebas por endpoint (equivalencias/frontera/acceso). `00 h : 40 m`
- **Implementación de tests** — `TestCrearEnsayoEndpoint` y `TestGraficosEndpoint` con `setUpClass`/`setUpTestData`. `01 h : 40 m`
- **Ejecución y evidencia** — corrida de pruebas, verificación de resultados y captura para la wiki. `00 h : 30 m`

**Tiempo total Pruebas:** **02 h : 50 m**

