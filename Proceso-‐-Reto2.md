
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

- **Extracción Mallas Curriculares "Universidad Católica de Cuenca"**

<img width="951" height="181" alt="image" src="https://github.com/user-attachments/assets/aea9e8bf-e25d-4b86-852b-2f82d534583a" />

- **Extracción Mallas Curriculares "Universidad Técnica Particular de Loja"**

<img width="949" height="190" alt="image" src="https://github.com/user-attachments/assets/9f5d3498-446f-4699-9231-af8cf67e1bc1" />

**Extracción con ChatGPT:**

- **Fase 1: Contexto de la actividad**

<img width="687" height="473" alt="image" src="https://github.com/user-attachments/assets/0289095a-cfef-4559-b348-6329cd12f4e4" />

- **Fase 2: Carga de Mallas Curriculares por carrera y Universidad**

<img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/35aa7d9e-c6ce-4086-9863-d9497b613ffe" />

<img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/5a94ba82-0ad1-4d3e-a86d-5bf771e0a17a" />

- **Fase 3: Petición del Código Python**

<img width="875" height="388" alt="image" src="https://github.com/user-attachments/assets/81d33f5e-71f1-4e01-850a-5a61a203af7c" />

**Ejecución del código en Python**

- **Creación de los dataset:**

```python

import pandas as pd
from sentence_transformers import SentenceTransformer, util

# ---------------------------- Carga de datos ---------------------------- #

# Asignaturas de la UTPL - Administración de Empresas
utpl_data = [
    {"asignatura": "Administración"},
    {"asignatura": "Fundamentos de Contabilidad"},
    {"asignatura": "Habilidades Gerenciales"},
    {"asignatura": "Humanismo, universidad y cultura"},
    {"asignatura": "Fundamentos Matemáticos"},
    {"asignatura": "Administración del Talento Humano"},
    {"asignatura": "Introducción a la Economía"},
    {"asignatura": "Estadística Básica"},
    {"asignatura": "Sistema de Costos"},
    {"asignatura": "Álgebra Lineal"},
    {"asignatura": "Legislación Empresarial"},
    {"asignatura": "Teoría Microeconómica"},
    {"asignatura": "Técnicas de Inferencia Estadística"},
    {"asignatura": "Comportamiento Organizacional"},
    {"asignatura": "Antropología Básica"},
    {"asignatura": "Derecho Tributario"},
    {"asignatura": "Matemática Financiera"},
    {"asignatura": "Teoría Macroeconómica"},
    {"asignatura": "Practicum 1"},
    {"asignatura": "Marketing"},
    {"asignatura": "Investigación de Mercados"},
    {"asignatura": "Ética y Moral"},
    {"asignatura": "Finanzas Operativas"},
    {"asignatura": "Administración de Operaciones y Procesos"},
    {"asignatura": "Gestión del Conocimiento"},
    {"asignatura": "Sostenibilidad Empresarial"},
    {"asignatura": "Emprendimiento"},
    {"asignatura": "Practicum 2"},
    {"asignatura": "Finanzas Estructurales"},
    {"asignatura": "Administración de Cadenas de Suministro y Logística Empresarial"},
    {"asignatura": "Gestión de la Calidad"},
    {"asignatura": "Propuesta de Investigación"},
    {"asignatura": "Practicum 3"},
    {"asignatura": "Comercio Exterior"},
    {"asignatura": "Desarrollo Empresarial de Nuevos Negocios"},
    {"asignatura": "Administración de Tecnologías y Sistemas de Información"},
    {"asignatura": "Proyectos"},
    {"asignatura": "Administración Estratégica"},
    {"asignatura": "Prácticum 4.1: Trabajo de Integración Curricular/Examen Complexivo"},
    {"asignatura": "Prácticum 4.2: Trabajo de Integración Curricular/Examen Complexivo"},
    {"asignatura": "Prospectiva Empresarial y Analítica de Negocios"},
    {"asignatura": "Métodos de Valoración de Empresas"},
    {"asignatura": "Investigación Operativa para la Toma de Decisiones"}
]

# Asignaturas de la UC - Administración de Empresas
uc_data = [
    {"asignatura": "Matemática Empresarial"},
    {"asignatura": "Teorías y Fundamentos de Administración"},
    {"asignatura": "Pensamiento Creativo"},
    {"asignatura": "Metodología de Investigación Científica"},
    {"asignatura": "Contabilidad General"},
    {"asignatura": "TIC Aplicada en la Empresa"},
    {"asignatura": "Contabilidad de Costos para la Gestión"},
    {"asignatura": "Economía Popular y Solidaria"},
    {"asignatura": "Derecho Empresarial"},
    {"asignatura": "Estadística Descriptiva"},
    {"asignatura": "Matemáticas Financieras"},
    {"asignatura": "Estadística Inferencial"},
    {"asignatura": "Microeconomía"},
    {"asignatura": "Transformación Digital en los Negocios"},
    {"asignatura": "Administración Tributaria"},
    {"asignatura": "Análisis Multivariante"},
    {"asignatura": "Diseño y Comportamiento Organizacional"},
    {"asignatura": "Marketing e Investigación de Mercados"},
    {"asignatura": "Macroeconomía"},
    {"asignatura": "Gestión de Talento Humano"},
    {"asignatura": "Planificación Estratégica"},
    {"asignatura": "Presupuestos"},
    {"asignatura": "Administración y Planificación de Talento Humano"},
    {"asignatura": "Ecosistemas de Emprendimiento e Innovación"},
    {"asignatura": "Inteligencias de Negocios (BI) y Sistemas Gerenciales"},
    {"asignatura": "Finanzas"},
    {"asignatura": "Formulación y Evaluación de Proyectos"},
    {"asignatura": "Auditoría para Administradores"},
    {"asignatura": "Administración Estratégica"},
    {"asignatura": "Comercio Exterior y Negocios Internacionales"},
    {"asignatura": "Administración de la Producción y Operaciones"},
    {"asignatura": "Analítica de Datos y Simulación de Negocios"},
    {"asignatura": "Redacción Académica"},
    {"asignatura": "Negociación y Dirección de Ventas"},
    {"asignatura": "IA para la Toma de Decisiones Gerenciales"},
    {"asignatura": "Gestión de Riesgos Empresariales"},
    {"asignatura": "E-Commerce y Marketing Digital"},
    {"asignatura": "Administración Pública"},
    {"asignatura": "Sistemas de Control de la Calidad"},
    {"asignatura": "Responsabilidad Social Corporativa y Ética"}
]

# Crear DataFrames
df_utpl = pd.DataFrame(utpl_data)
df_uc = pd.DataFrame(uc_data)

# Mostrar estructura básica
print("UTPL:")
print(df_utpl.head())
print("\nUC:")
print(df_uc.head())

# ---------------------------- Embeddings + Similitud ---------------------------- #

model = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')

utpl_embeddings = model.encode(df_utpl['asignatura'].tolist(), convert_to_tensor=True)
uc_embeddings = model.encode(df_uc['asignatura'].tolist(), convert_to_tensor=True)

cosine_scores = util.cos_sim(uc_embeddings, utpl_embeddings)

top_matches = []
for idx_uc, uc_row in df_uc.iterrows():
    similitudes = cosine_scores[idx_uc]
    top_indices = similitudes.argsort(descending=True)[:3]
    
    matches = []
    for i in top_indices:
        matches.append({
            "asignatura_utpl": df_utpl.iloc[i.item()]['asignatura'],
            "similitud": float(similitudes[i])
        })
    
    top_matches.append({
        "asignatura_uc": uc_row['asignatura'],
        "coincidencias_utpl": matches
    })

for item in top_matches:
    print(f"\nAsignatura UC: {item['asignatura_uc']}")
    for match in item['coincidencias_utpl']:
        print(f"  ↪ {match['asignatura_utpl']} (similitud: {match['similitud']:.4f})")

# ---------------------------- Exportar a CSV ---------------------------- #

export_rows = []

for item in top_matches:
    uc_name = item['asignatura_uc']
    for match in item['coincidencias_utpl']:
        export_rows.append({
            "Asignatura UC": uc_name,
            "Asignatura UTPL": match['asignatura_utpl'],
            "Score de Similitud": round(match['similitud'], 4)
        })

df_resultado = pd.DataFrame(export_rows)
df_resultado.to_csv("comparacion_administracion_uc_utpl.csv", index=False, encoding='utf-8-sig')

print("✅ Archivo 'comparacion_administracion_uc_utpl.csv' exportado correctamente.")

```

- **Datasets creados:**

<img width="341" height="332" alt="image" src="https://github.com/user-attachments/assets/6492b3ca-29db-444b-9bd2-9f128d89b62a" />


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
