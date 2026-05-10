# Crime Data from 2020 to 2024 Analysis

## 📌 Descripción

Este proyecto corresponde al desarrollo de un análisis exploratorio de datos (EDA) realizado en R Markdown utilizando datos públicos de criminalidad de la ciudad de Los Ángeles.

## 🎯 Objetivo

El objetivo principal consiste en aplicar técnicas de:

- limpieza de datos
- transformación de variables
- exploración estadística
- visualización de información

Utilizando herramientas avanzadas del ecosistema de R, especialmente:

- `data.table`
- `tidytable`
- `ggplot2`

## 🧠 Contexto del análisis

El dataset contiene información sobre incidentes criminales reportados por el **Los Angeles Police Department (LAPD)** desde el año 2020 hasta 2024.

El análisis se centra en:

- evolución temporal de los delitos
- delitos más frecuentes
- distribución geográfica de incidentes
- características demográficas de las víctimas
- uso de armas en los incidentes

## 🛠️ Tecnologías utilizadas

- **R**
- **R Markdown**
- **data.table**
- **tidytable**
- **ggplot2**
- **GitHub**

## 📊 Dataset

Dataset oficial:

**Crime Data from 2020 to Present**  
Fuente: Los Angeles Open Data / LAPD

🔗 https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8

El conjunto de datos incluye información relacionada con:

- fechas y horas de incidentes
- tipos de delitos
- áreas policiales
- ubicación geográfica
- edad y sexo de las víctimas
- armas utilizadas
- estado de los casos


## ⚙️ Desarrollo

1. Exploración inicial de datos
   Se realizó:

   - Revisión de estructura del dataset
   - Identificación de tipos de variables
   - Análisis de valores faltantes
   - Resumen estadístico de variables numéricas
   - Detección de inconsistencias

2. Limpieza y transformación de datos
   Se aplicaron procesos de:

   - Eliminación de registros inválidos
   - Tratamiento de coordenadas incorrectas
   - Validación de edades
   - Transformación de variables temporales
   - Estandarización de categorías

3. Análisis exploratorio de datos (EDA)
   Se analizaron:

   - Evolución de crímenes por año
   - Delitos más frecuentes
   - Distribución por sexo y edad de víctimas
   - Áreas con mayor concentración de incidentes
   - Uso de armas en los incidentes

## 📈 Resultados clave

- El robo de vehículos representa uno de los delitos más frecuentes.
- Las áreas centrales de Los Ángeles concentran la mayor cantidad de incidentes reportados.
- Gran parte de los incidentes violentos involucran fuerza física directa (`STRONG-ARM`) más que armas de fuego.
- Se identificaron inconsistencias y valores faltantes que requirieron procesos previos de limpieza.

## 💡 Conclusiones

El análisis permitió identificar patrones temporales, geográficos y demográficos relevantes dentro de los incidentes criminales reportados en Los Ángeles.

Asimismo, se evidenció la importancia de realizar procesos adecuados de limpieza y validación de datos antes de desarrollar análisis estadísticos y visualizaciones.

## 🚀 Posibles mejoras

- Incorporar análisis predictivos
- Realizar análisis espaciales con mapas interactivos
- Analizar delitos por franjas horarias
- Incorporar clustering o segmentación geográfica
- Construir dashboards interactivos

## 📷 Visualizaciones del análisis

A continuación, se muestran algunas de las visualizaciones desarrolladas durante el análisis exploratorio:

### Evolución de crímenes por año

![Crímenes por año](IMAGES/crimes_year.png)

### Delitos más frecuentes

![Top delitos](IMAGES/top_crimes.png)
