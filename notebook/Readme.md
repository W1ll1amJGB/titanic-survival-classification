# 🚢 Predicción de Supervivencia del Titanic con Redes Neuronales

Este proyecto es un ejercicio clásico de ciencia de datos. El objetivo es predecir si un pasajero del Titanic sobrevivió al trágico hundimiento utilizando un modelo de **Red Neuronal** construido con TensorFlow/Keras.

El enfoque aquí fue mantener el código **limpio, sencillo y humano**, evitando over-engineering y priorizando un flujo de trabajo lógico: desde el análisis exploratorio hasta la evaluación final.

---

## 📊 Dataset

Se utilizó el dataset clásico de Titanic disponible en Kaggle. 
Contiene información demográfica y del billete de los pasajeros, como:

- `Pclass`: Clase del billete (1, 2, 3).
- `Sex`: Sexo del pasajero.
- `Age`: Edad.
- `SibSp` / `Parch`: Número de familiares a bordo.
- `Fare`: Tarifa pagada.
- `Embarked`: Puerto de embarque.
- `Cabin`: Número de cabina (con muchos valores faltantes).

---

## 🔍 Enfoque del Proyecto

1. **Análisis Exploratorio (EDA)**: 
   - Se confirmaron patrones históricos: las mujeres, los niños y los pasajeros de primera clase tuvieron una tasa de supervivencia mucho mayor.
   - Se detectaron valores nulos en `Age`, `Cabin` y `Embarked`.

2. **Limpieza e Ingeniería de Características**:
   - **Imputación de Edad**: Rellenamos los valores faltantes usando la mediana de edad según la clase del pasajero (`Pclass`).
   - **Extracción de Títulos**: Sacamos el título del nombre (`Mr`, `Mrs`, `Miss`, `Master`, etc.) y agrupamos los títulos raros en una sola categoría.
   - **Tamaño de Familia**: Creamos una nueva variable sumando hermanos, cónyuges, padres e hijos (`FamilySize`), y un flag `IsAlone` para saber si viajaba solo.
   - **Cubierta**: Extrajimos la primera letra de la cabina para identificar la cubierta (`Deck`) y creamos un flag `HasCabin`.

3. **Modelado**:
   - Se construyó una **Red Neuronal Secuencial** con capas densas, Dropout para evitar sobreajuste y Early Stopping para detener el entrenamiento en el punto justo.
   - **Escalado**: Todas las variables numéricas se escalaron usando `StandardScaler` (fundamental para que la red neuronal converja bien).

4. **Evaluación**:
   - El dataset se dividió en **60% entrenamiento, 20% validación y 20% prueba** para asegurar una evaluación justa y sin fugas de datos.

---

## 🚀 Resultados Obtenidos



| Conjunto | Precisión (Accuracy) |
| :--- | :--- |
| **Validación** | ~0.8315 (83%) |
| **Prueba (Test)** | ~0.8101 (81%) |



---



