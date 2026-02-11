# Análisis Exploratorio y Limpieza de Datos  
## Precipitación Enero 2026 - Medellín (Aeropuerto Enrique Olaya Herrera)

### 📌 Descripción del proyecto

Este proyecto realiza un análisis exploratorio de datos (EDA) y limpieza de un conjunto de datos de precipitación correspondiente al mes de enero de 2026 en la ciudad de Medellín.

El objetivo es:

- Identificar la temporada seca más larga.
- Determinar el evento de lluvia más prolongado.
- Calcular la hora con mayor precipitación acumulada.
- Calcular el día con mayor precipitación acumulada.
- Generar visualizaciones de los resultados.

---

### 📊 Dataset

Archivo utilizado: precipitacion_2026enero__Medellin_AeropuertoEnriqueOlayaHerrera.csv

Columnas principales:

- `FechaObservacion`
- `ValorObservado` (mm de precipitación)

Cada registro corresponde a una medición cada 2 minutos.

---

### 🧹 Proceso de limpieza

Se realizaron las siguientes tareas:

- Eliminación de fechas inválidas.
- Conversión de columna de fecha a formato datetime.
- Eliminación de duplicados exactos.
- Eliminación de duplicados temporales.
- Conversión de valores numéricos.
- Eliminación de valores inconsistentes.

---

### 📈 Resultados principales

- Máxima temporada seca: 6300 minutos.
- Evento de lluvia más largo: 210 minutos.
- Hora con mayor precipitación: 2026-01-27 03:00:00.
- Día con mayor precipitación: 2026-01-27.

---

### 📊 Visualizaciones

Se generaron histogramas independientes para:

1. Distribución de valores observados.
2. Duración de eventos de lluvia.

---

### 🛠 Tecnologías utilizadas

- Python 3
- Pandas
- Matplotlib
- Jupyter Notebook

---

### 👤 Autor

Juan Garcia  
Curso: Inteligencia Artificial  
Fecha: 2026


