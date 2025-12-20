# Detección de Objetos con YOLO – Preparación y Entrenamiento

Este repositorio presenta el flujo completo para la preparación de un dataset de
imágenes aéreas y el entrenamiento de un modelo de detección de objetos utilizando
YOLO y la librería Ultralytics.

El proyecto cubre desde el análisis del formato de anotaciones hasta el entrenamiento,
evaluación y visualización de resultados de detección.

---

## 📂 Dataset

**Aerial Cars Dataset**  
Repositorio original: https://github.com/jekhor/aerial-cars-dataset

El dataset contiene imágenes aéreas con vehículos anotados mediante archivos `.txt`
en formato YOLO. Cada anotación describe una caja delimitadora que encierra un objeto
detectado dentro de la imagen.

---

## 🧩 Preparación del Dataset

### Notebook
- **`YOLO_Detection_Dataset_Preparation.ipynb`**

### Actividades realizadas
- Análisis del formato de anotaciones YOLO
- Explicación de coordenadas normalizadas (x, y, ancho y alto)
- Implementación de un algoritmo en Python para leer archivos de etiquetas
- Análisis estadístico del dataset:
  - Cantidad de objetos por imagen
  - Distribución de clases
- Visualización de cajas delimitadoras sobre las imágenes
- División del dataset en conjuntos de entrenamiento y prueba
- Generación de archivos:
  - `train.txt`
  - `test.txt`

Esta etapa garantiza que el dataset esté correctamente estructurado y listo para su
uso en modelos de detección de objetos.

---

## 🤖 Detección de Objetos con YOLO

### Notebook
- **`Lab6_YOLO_Object_Detection_Ultralytics.ipynb`**

### Herramientas utilizadas
- **YOLO (Ultralytics)**
- **Google Colab con GPU**

### Actividades realizadas
- Preparación de la estructura del dataset compatible con Ultralytics
- Creación del archivo de configuración `data.yaml`
- Verificación visual de anotaciones mediante bounding boxes
- Entrenamiento de un modelo YOLO utilizando pesos preentrenados
- Evaluación del modelo mediante métricas como mAP
- Detección de objetos en imágenes de prueba
- Visualización de resultados de detección
- Exportación del modelo entrenado para despliegue

---

## 📁 Estructura del Repositorio


> Las imágenes del dataset no se incluyen en el repositorio para mantenerlo ligero.
> El dataset puede descargarse directamente desde el enlace original.

---

## 📊 Resultados

- Dataset preparado y verificado correctamente
- Anotaciones alineadas con las imágenes originales
- Modelo YOLO entrenado para la detección de vehículos en imágenes aéreas
- Resultados visuales que demuestran detecciones precisas
- Modelo exportado para uso en otros entornos

---

## 🧠 Conclusión

Este proyecto demuestra un flujo completo de detección de objetos, integrando la
preparación del dataset, el análisis de anotaciones y el entrenamiento de un modelo
YOLO. El uso de herramientas modernas permite obtener resultados eficientes y
visualizables, facilitando el desarrollo de soluciones basadas en visión por
computadora.

---
