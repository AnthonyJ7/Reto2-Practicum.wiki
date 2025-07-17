
# Informe Final de Actividades – Proceso de Homologación Universitaria

## Proyecto: Análisis y Comparación de Mallas Curriculares entre UC y UTPL
**Duración Total:** 32 horas  
**Fechas:** Sábado 12 de julio al Jueves 17 de julio de 2025

---

## Día 1 – Sábado 12 de julio (6 horas)
### Objetivo:
Iniciar con el procesamiento de las mallas curriculares de la Universidad Católica de Cuenca (UC) y la Universidad Técnica Particular de Loja (UTPL), y crear una base técnica para medir el grado de equivalencia entre sus asignaturas.

### Actividades:
- **Análisis manual de las mallas curriculares**: Se revisaron los documentos en formato PDF e imagen, organizando las asignaturas por carrera y por ciclo.
- **Instalación del entorno de trabajo en Python**, incluyendo:
  ```bash
  pip install sentence-transformers pandas numpy
  ```
- **Elección de `sentence-transformers`**: Esta librería permite convertir texto (en este caso, nombres de asignaturas) a vectores semánticos, facilitando la comparación del significado entre títulos distintos pero equivalentes conceptualmente.
- **Modelo seleccionado**: Se usó `paraphrase-multilingual-MiniLM-L12-v2`, ideal para comparar frases en español con precisión.
- **Desarrollo de código en Python**: Se generaron embeddings para las asignaturas de UC y UTPL, y se calcularon sus similitudes por carrera.
- **Justificación de enfoque por carrera**: Comparar todas las asignaturas juntas entre carreras distintas puede generar falsos positivos. Por eso, se segmentó por carrera (ej. solo Derecho con Derecho), aumentando la precisión.

**Evidencias:**
![Evidencia - Extracción de mallas y embeddings](incluir_imagen_1_aqui)

---

## Día 2 – Domingo 13 de julio (5 horas)
### Objetivo:
Diseñar la base de datos relacional propuesta por el reto, e iniciar la carga de los archivos `.csv` generados desde Python.

### Actividades:
- **Diseño del modelo relacional** en SQL: Se propuso una estructura con tablas para universidades, carreras, asignaturas y comparaciones.
- **Primer intento de carga en MySQL Workbench** usando el “Table Data Import Wizard”.
- **Problemas detectados**:
  - Error de codificación `charmap codec can't decode byte 0x81`.
  - Excel y Workbench abrían mal los archivos `.csv` si no estaban en `utf-8`.
- **Solución**:
  - Revisión de los `.csv` en Sublime Text.
  - Reexportación desde Python con:
    ```python
    df.to_csv("archivo.csv", encoding="utf-8-sig")
    ```

**Evidencias:**
![Evidencia - Script SQL y errores codificación](incluir_imagen_2_aqui)

---

## Día 3 – Lunes 14 de julio (5 horas)
### Objetivo:
Automatizar la carga de los `.csv` a la base de datos MySQL para evitar problemas manuales y asegurar consistencia.

### Actividades:
- **Instalación de librerías necesarias**:
  ```bash
  pip install pymysql sqlalchemy
  ```
- **Desarrollo de un script `cargar_todo.py`**: Permitió cargar todos los archivos comparativos a MySQL de forma automatizada.
- **Solución del error de autenticación** con SQLAlchemy (`Access denied for user 'root'`).
- **Carga exitosa de todas las carreras**: Se crearon las tablas `comparacion_derecho`, `comparacion_psicologia`, etc.
- **Validación visual**: Consultas `SELECT` verificaron que los scores y asignaturas se insertaron correctamente.

**Evidencias:**
![Evidencia - carga MySQL desde Python](incluir_imagen_3_aqui)

---

## Día 4 – Martes 15 de julio (5 horas)
### Objetivo:
Estructurar formalmente los datos de asignaturas por carrera para responder al formato “registro de información” solicitado por el reto.

### Actividades:
- **Revisión detallada de las mallas curriculares de UC** por ciclo.
- **Clasificación de asignaturas**: Tipo (básica, profesional, integración), número de créditos, código, modalidad.
- **Registro de asignaturas en archivo Excel** `malla_curricular_UC.xlsx`, respetando los campos:
  - UNIVERSIDAD_NOMBRE, CARRERA_NOMBRE, PERIODO_CICLO, ASIGNATURA_NOMBRE, etc.
- **Agrupación por carrera**: Un Excel por universidad fue suficiente gracias a la separación por filas.

**Evidencias:**
![Evidencia - Excel de asignaturas por ciclo](incluir_imagen_4_aqui)

---

## Día 5 – Miércoles 16 de julio (5 horas)
### Objetivo:
Convertir el sistema de comparación en una herramienta conversacional útil y accesible para el estudiante.

### Actividades:
- **Exploración de la función “Crear GPT”** de ChatGPT.
- **Creación del GPT personalizado “Homologador UC–UTPL”**.
- **Redacción del prompt del sistema**:
  - Rol como asistente académico.
  - Criterios de score.
  - Lógica de respuesta clara y útil.
- **Carga de archivos `.csv` por carrera** como base del conocimiento.
- **Diseño de ejemplos de conversación**:
  - _“¿Puedo homologar Derecho Penal I?”_
  - _“¿Qué asignatura de UTPL es similar a Psicopatología UC?”_

**Evidencias:**
![Evidencia - GPT personalizado en OpenAI](incluir_imagen_5_aqui)

---

## Día 6 – Jueves 17 de julio (6 horas)
### Objetivo:
Documentar y presentar todas las actividades en un informe técnico reproducible.

### Actividades:
- Revisión completa de actividades realizadas desde el día 1 al 5.
- Redacción del informe final en Markdown, día por día.
- Inserción de justificaciones técnicas, evidencias y código.
- Validación del cumplimiento del reto (puntos 1 al 5).
- Exportación del archivo: `informe_final_homologacion_completo.md`

**Evidencias:**
![Evidencia - Informe final estructurado](incluir_imagen_6_aqui)

---

## Cronograma de Actividades

| Día                   | Horas | Actividad                                                                 |
|----------------------|-------|---------------------------------------------------------------------------|
| Sábado 12 de julio   | 6 h   | Análisis de mallas + embeddings semánticos con Python                     |
| Domingo 13 de julio  | 5 h   | Estructura SQL + correcciones codificación y carga manual de CSV          |
| Lunes 14 de julio    | 5 h   | Carga automática de CSV en MySQL con SQLAlchemy                           |
| Martes 15 de julio   | 5 h   | Construcción del Excel estructurado UC por ciclo                          |
| Miércoles 16 de julio| 5 h   | Creación del GPT personalizado y pruebas con estudiante simulado          |
| Jueves 17 de julio   | 6 h   | Redacción técnica del informe final                                       |

---

## Conclusión

Este informe documenta detalladamente el proceso técnico y académico desarrollado para crear una herramienta de homologación entre UC y UTPL. Se combinaron análisis semántico, estructuración tabular, automatización de cargas y una interfaz de IA conversacional para ofrecer una solución práctica a estudiantes en proceso de transición académica.

---

## Firma

**Nombre del estudiante:**  
**Carrera:**  
**Fecha:**  
