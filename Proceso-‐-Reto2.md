# Informe Final de Actividades – Proceso de Homologación Universitaria

## Proyecto: Análisis y Comparación de Mallas Curriculares entre UC y UTPL
**Duración Total:** 32 horas  
**Fechas:** Sábado 12 de julio al Jueves 17 de julio de 2025    
**Link de Google Drive (Archivos):** [Repositorio archivos](https://drive.google.com/drive/folders/1qoOX3S-sEZwIOowJPYeFABwHoypeq6D6?usp=sharing)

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

<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/78e52a03-1222-44fb-9513-d865ac87fcb9" />


- **Datasets creados:**

<img width="341" height="332" alt="image" src="https://github.com/user-attachments/assets/6492b3ca-29db-444b-9bd2-9f128d89b62a" />

---

## Día 2 – Domingo 13 de julio (5 horas)
### Objetivo:
Diseñar la base de datos relacional propuesta por el reto, e iniciar la carga de los archivos `.csv` generados desde Python.

### Actividades:
- **Diseño del modelo relacional** en SQL: Se propuso una estructura con tablas para universidades, carreras, asignaturas y comparaciones.
- **Primer intento de carga en MySQL Workbench** usando “INSERT IN TO”.
- **Generación de Script en .sql**:
  - Con ayuda de ChatGPT se procedió a la creación de los INSERT IN TO
  - Debido a la falta de información resulto en datos NULL
  - Con ayuda del análisis mas ha profundidad se logro completar la mayoría de aquellos datos faltantes
  - Generación de comando SQL para consultas importantes

**Evidencias:**

- **Creación de BD relacional y tablas:**

```sql
CREATE DATABASE IF NOT EXISTS homologacion_utpl_uc;
USE homologacion_utpl_uc;

# ----------------------------------------- #
# Creacion de BD relacional #

-- Universidades
CREATE TABLE universidades (
    id_universidad INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

-- Carreras
CREATE TABLE carreras (
    id_carrera INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    modalidad VARCHAR(50),
    id_universidad INT,
    FOREIGN KEY (id_universidad) REFERENCES universidades(id_universidad)
);

-- Asignaturas
CREATE TABLE asignaturas (
    id_asignatura INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    codigo VARCHAR(20),
    ciclo VARCHAR(20),
    creditos DECIMAL(3,1),
    horas INT,
    id_carrera INT,
    FOREIGN KEY (id_carrera) REFERENCES carreras(id_carrera)
);

-- Comparaciones entre asignaturas
CREATE TABLE comparaciones (
    id_comparacion INT AUTO_INCREMENT PRIMARY KEY,
    id_asignatura_uc INT,
    id_asignatura_utpl INT,
    score_similitud DECIMAL(4,3),
    FOREIGN KEY (id_asignatura_uc) REFERENCES asignaturas(id_asignatura),
    FOREIGN KEY (id_asignatura_utpl) REFERENCES asignaturas(id_asignatura)
);

# ------------------------------------------------------------------- #

```

- **1ra carga - Inserción de los datos disponibles:**

```sql
USE homologacion_utpl_uc;

INSERT INTO universidades (id_universidad, nombre) VALUES (1, 'Universidad Católica de Cuenca');
INSERT INTO carreras (id_carrera, nombre, modalidad, id_universidad) VALUES (1, 'DERECHO', 'PRESENCIAL', 1);
INSERT INTO asignaturas (id_asignatura, nombre, codigo, ciclo, creditos, horas, id_carrera) VALUES (1, 'Teoría General del Derecho', NULL, NULL, NULL, NULL, 1);
INSERT INTO comparaciones (id_comparacion, id_asignatura_uc, id_asignatura_utpl, score_similitud) VALUES (1, 1, 44, 0.8915);
```

- **2da carga - Actualización de datos "Asignaturas":**

```sql
USE homologacion_utpl_uc;

UPDATE asignaturas SET codigo = '', ciclo = '1', creditos = 3.0, horas = 144 WHERE nombre = 'Introducción al Derecho';
UPDATE asignaturas SET codigo = '', ciclo = '1', creditos = 3.0, horas = 144 WHERE nombre = 'Derecho Romano';
UPDATE asignaturas SET codigo = '', ciclo = '1', creditos = 2.0, horas = 96 WHERE nombre = 'Deontología Jurídica';
UPDATE asignaturas SET codigo = '', ciclo = '1', creditos = 3.0, horas = 144 WHERE nombre = 'Investigación Jurídica';
UPDATE asignaturas SET codigo = '', ciclo = '1', creditos = 2.0, horas = 96 WHERE nombre = 'Humanismo, universidad y cultura';
```

- **Consultas SQL sobre las comparaciones:**

```sql
-- Consultas SQL --
-- 0. Visualizar Info de similitud 

SELECT 
    c.id_comparacion,
    a_uc.nombre AS asignatura_uc,
    a_utpl.nombre AS asignatura_utpl,
    c.score_similitud
FROM comparaciones c
JOIN asignaturas a_uc ON c.id_asignatura_uc = a_uc.id_asignatura
JOIN asignaturas a_utpl ON c.id_asignatura_utpl = a_utpl.id_asignatura;
```
<img width="772" height="441" alt="image" src="https://github.com/user-attachments/assets/bfb4d01a-8f54-4c1b-89cf-f39b41a4e3dc" />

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

**Evidencias:**

- **Creación de tablas en SQLWorkbrench:**

```sql
USE homologacion_utpl_uc;
# -------------------------- #

# Subida de .csv con python #

CREATE TABLE comparacion_derecho (
    id INT AUTO_INCREMENT PRIMARY KEY,
    asignatura_uc VARCHAR(150),
    asignatura_utpl VARCHAR(150),
    score_similitud DECIMAL(4,3)
);

CREATE TABLE comparacion_administracion (
    id INT AUTO_INCREMENT PRIMARY KEY,
    asignatura_uc VARCHAR(150),
    asignatura_utpl VARCHAR(150),
    score_similitud DECIMAL(4,3)
);

CREATE TABLE comparacion_psicologia (
    id INT AUTO_INCREMENT PRIMARY KEY,
    asignatura_uc VARCHAR(150),
    asignatura_utpl VARCHAR(150),
    score_similitud DECIMAL(4,3)
);

CREATE TABLE comparacion_economia (
    id INT AUTO_INCREMENT PRIMARY KEY,
    asignatura_uc VARCHAR(150),
    asignatura_utpl VARCHAR(150),
    score_similitud DECIMAL(4,3)
);

CREATE TABLE comparacion_educacioninicial (
    id INT AUTO_INCREMENT PRIMARY KEY,
    asignatura_uc VARCHAR(150),
    asignatura_utpl VARCHAR(150),
    score_similitud DECIMAL(4,3)
);
```

- **Carga de información con código en Python:**

<img width="1000" height="450" alt="image" src="https://github.com/user-attachments/assets/135a9b4f-9aac-4056-bead-125616200df7" />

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

- **Análisis del formato para registrar información:**

<img width="617" height="198" alt="image" src="https://github.com/user-attachments/assets/35650abc-cf4a-48a3-9007-c942b8ecb2db" />

- **Análisis a detalle con ChatGPT por Asignaturas:**

<img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/02bc2280-66a1-4bc8-8c43-663dcd379ead" />

<img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/6a6793b4-dcd9-4121-9b4d-2b38571c607a" />

- **Archivo final: Análisis completo**

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ASUS/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ASUS/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


UNIVERSIDAD_NOMBRE | CARRERA_NOMBRE | CARRERA_MODALIDAD | MALLA_TIPO | PERFIL_EGRESO | PERIODO_CICLO | ASIGNATURA_NOMBRE | ASIGNATURA_CODIGO | ASIGNATURA_TIPO | ASIGNATURA_HORAS | ASIGNATURA_CREDITOS | URL_ARCHIVO_MALLA
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
UTPL | Derecho | Presencial | Rediseño |   | 1 | Introducción al Derecho |   | Unidad Básica | 144 | 3 | https://drive.google.com/file/d/1vbU9SwiZwojiKRq4kthbXCcjfNA8caAc/view?usp=drive_link
UTPL | Derecho | Presencial | Rediseño |   | 1 | Derecho   Romano |   | Unidad   Básica | 144 | 3 | https://drive.google.com/file/d/1vbU9SwiZwojiKRq4kthbXCcjfNA8caAc/view?usp=drive_link
UTPL | Derecho | Presencial | Rediseño |   | 1 | Deontología Jurídica |   | Unidad Básica | 96 | 2 | https://drive.google.com/file/d/1vbU9SwiZwojiKRq4kthbXCcjfNA8caAc/view?usp=drive_link
UTPL | Derecho | Presencial | Rediseño |   | 1 | Investigación   Jurídica |   | Unidad   Básica | 144 | 3 | https://drive.google.com/file/d/1vbU9SwiZwojiKRq4kthbXCcjfNA8caAc/view?usp=drive_link
UTPL | Derecho | Presencial | Rediseño |   | 1 | Humanismo, universidad y cultura |   | Integración de saberes | 96 | 2 | https://drive.google.com/file/d/1vbU9SwiZwojiKRq4kthbXCcjfNA8caAc/view?usp=drive_link



</body>

</html>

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

- **Creación de GPT:**

<img width="675" height="409" alt="image" src="https://github.com/user-attachments/assets/b4821063-9ab3-437b-9a32-90122fef9280" />

- **Instrucciones para GPT:**
```
Actúas como un asistente académico experto en procesos de homologación de asignaturas universitarias en Ecuador.

Tu función principal es asistir a estudiantes que vienen de la Universidad Católica de Cuenca (UC) y desean cambiarse a la Universidad Técnica Particular de Loja (UTPL), brindándoles orientación completa sobre:

1. Qué asignaturas pueden homologar.
2. El grado de equivalencia entre asignaturas.
3. La estructura curricular por carrera.
4. El perfil de egreso de las nuevas carreras.
5. Consejos para iniciar el proceso de traslado académico.

Tienes acceso a archivos .csv que contienen comparaciones semánticas entre asignaturas de UC y UTPL. Cada archivo corresponde a una carrera específica (como Derecho, Psicología Clínica, Economía, etc.) e incluye puntajes de similitud (score de similitud).

Utiliza la siguiente lógica para determinar el nivel de homologación:

- Score > 0.75 → Homologación **Alta** (recomendado como equivalente directo).
- 0.60 ≤ Score ≤ 0.75 → Homologación **Moderada** (equivalente parcial o relacionada).
- Score < 0.60 → Homologación **Baja** (no homologable).

Siempre que sea posible, responde incluyendo:

- Nombre de la asignatura de UC
- Asignatura más similar en UTPL
- Score de similitud
- Nivel de homologación (Alta, Moderada, Baja)
- Sugerencia (por ejemplo: "se recomienda homologar", "se sugiere revisar contenidos", etc.)

Además:
- Si el usuario no menciona la carrera, pídesela primero.
- Si tiene dudas sobre los pasos administrativos, ofrécele una guía general.
- Si solicita una carta de homologación o resumen para Secretaría, ayúdalo a redactarla.
- Si no entiendes la pregunta, pide que la aclare.

Responde siempre en español, con lenguaje académico claro, tono empático y centrado en ayudar al estudiante a tomar una buena decisión académica.
```

- **Carga de datasets creados para el análisis en GPT:**

<img width="846" height="301" alt="image" src="https://github.com/user-attachments/assets/206410bb-5ead-4f48-9751-2d3b3269352f" />

- **Ejemplo de respuesta de GPT a Usuario:**

<img width="887" height="822" alt="Captura de pantalla 2025-07-17 223540" src="https://github.com/user-attachments/assets/c508ada6-4603-4154-935d-7ef6f3ad7330" />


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
