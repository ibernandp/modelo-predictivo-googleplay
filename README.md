# Predicción del Éxito de Aplicaciones en Google Play

Este proyecto predice si una aplicación publicada en la tienda **Google Play** tendrá **éxito (1)** o **no éxito (0)** según sus características, como:

- Categoría  
- Tamaño  
- Número de descargas  
- Calificación promedio  
- Reseñas  
- Precio  

El desarrollo se realizó en **Google Colab**, utilizando técnicas de *Machine Learning*.

---

## 🧠 Modelo utilizado

Se probó un modelo **Stacking Classifier** con balanceo de clases y búsqueda de hiperparámetros en **Random Forest** mediante `GridSearchCV`.

**Mejores parámetros encontrados para Random Forest:**
max_depth=None
min_samples_leaf=2
min_samples_split=5
n_estimators=100

---

## 📊 Rendimiento del modelo (datos de prueba)

| Métrica | Valor |
|----------|--------|
| Accuracy | 0.721 |
| Recall (éxito=1) | 0.752 |
| F1-Score (éxito=1) | 0.268 |
| AUC | 0.807 |

El modelo distingue bien entre apps exitosas y no exitosas (AUC > 0.8).  
Se priorizó el **recall** para detectar la mayoría de las apps exitosas.

---

## 📈 Interpretación

- El modelo identifica qué características están más asociadas al éxito de una app.  
- El desbalance entre clases hace que existan falsos positivos, algo esperado.  
- **Random Forest** fue elegido por su estabilidad y capacidad de manejar datos mixtos sin requerir mucha preparación.  
- **Stacking** combina varios algoritmos, aprovechando sus fortalezas.

---

## ▶️ Cómo ejecutar el proyecto

1️⃣ Clona o descarga el repositorio:  
```bash
git clone https://github.com/TU_USUARIO/modelo-predictivo-googleplay.git
