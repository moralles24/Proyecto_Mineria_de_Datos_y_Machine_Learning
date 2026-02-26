# Proyecto de Minería de Datos con Machine Learning

Este repositorio contiene el proyecto **"Minería de Datos con Machine Learning: optimización de inventario y segmentación estratégica"**, desarrollado por **Daniel Morales López - Data Engineer (2026)**.  

El objetivo principal es aplicar técnicas de **clasificación supervisada** y **clustering no supervisado** sobre un conjunto de datos de productos, con el fin de optimizar la gestión de inventario y apoyar decisiones estratégicas de negocio.

---

## 📌 Objetivos del Proyecto
- Clasificar automáticamente productos en sus categorías (CPUs, televisores, cámaras, relojes, etc.).
- Descubrir patrones ocultos mediante clustering para segmentar productos según precio y cantidad.
- Generar visualizaciones que faciliten la interpretación de resultados.
- Proponer recomendaciones prácticas para la gestión de inventario, marketing y estrategias de precios.

---

## 📊 Flujo de Trabajo
1. **Exploratory Data Analysis (EDA)**  
   - Limpieza y revisión de datos (sin nulos ni duplicados).  
   - Histogramas y gráficos de distribución por categoría y precio.  

2. **Clasificación (Supervisada)**  
   - Modelo: `RandomForestClassifier`.  
   - Variables predictoras: `Precio` y `Cantidad`.  
   - Resultado: precisión y recall cercanos al 100% en todas las categorías.  

3. **Clustering (No Supervisado)**  
   - Técnica: `KMeans`.  
   - Método del codo → selección de 4 clústeres.  
   - Segmentación en grupos: productos económicos, premium, abundantes y escasos.  

4. **Visualización de Clústeres**  
   - Gráficos comparativos de cantidad y precios por clúster.  
   - Identificación de segmentos estratégicos para inventario y marketing.  

5. **Recomendaciones de Negocio**  
   - Los relojes (hombre y mujer) son las categorías con mayor volumen → foco en inventario y campañas.  
   - Las baterías de autos y barcos son el segmento más caro → productos estratégicos para ingresos.  

---
## 📁 Dataset
En la carpeta **`/Data`** se incluye el archivo **`skroutz_aggregate.csv`**, descargado de **Kaggle** y añadido para facilitar la reproducibilidad del proyecto.  

---

## 🚀 Tecnologías Utilizadas
- **Python** (pandas, scikit-learn, seaborn, matplotlib)
- **Machine Learning** (Random Forest, KMeans)
- **EDA & Visualización** (Seaborn, Matplotlib)

---

## 📈 Resultados Clave
- **Clasificación:** precisión del 100% en la asignación de categorías.  
- **Clustering:** 4 segmentos estratégicos identificados.  
- **Negocio:** foco en relojes por volumen y baterías por valor económico.  

---

## 🧠 Reflexión Metacognitiva
Este proyecto no solo demuestra la aplicación técnica de machine learning, sino también la importancia de **explicar hallazgos a audiencias no técnicas**, justificar decisiones con evidencia y conectar el análisis con la estrategia empresarial.

---

## 📌 Conclusión
La combinación de **clasificación supervisada** y **clustering no supervisado** ofrece una visión integral del inventario, permitiendo tanto organizar categorías conocidas como descubrir patrones estratégicos para la toma de decisiones.

---
