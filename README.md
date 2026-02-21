# POWER-BI-Primer-Curso
El presente trabajo se presentara un resumen de analisis de datos...
# 🎰 Análisis de Datos: Gasto en Casinos y su Impacto en la Economía Mexicana

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los usuarios que gastan su dinero en casinos y evaluar el impacto económico que esta actividad genera en México.

Se estudian variables como:
- Nivel de gasto promedio por usuario
- Frecuencia de visitas
- Perfil demográfico
- Ingresos generados por la industria del juego
- Impacto en empleo, recaudación fiscal y consumo local

El análisis permite comprender si el gasto en casinos representa un motor económico relevante o si genera efectos adversos en la economía mexicana.

---

## 🎯 Objetivos

- Analizar patrones de consumo en casinos.
- Identificar el perfil socioeconómico de los usuarios.
- Evaluar la contribución del sector de casinos al PIB.
- Medir el impacto en generación de empleo.
- Analizar posibles efectos económicos secundarios.

---

## 📊 Metodología

El proyecto se desarrolló bajo las siguientes etapas:

1. Recolección de datos (bases públicas y simuladas).
2. Limpieza y transformación de datos.
3. Análisis exploratorio (EDA).
4. Visualización de datos.
5. Interpretación económica de resultados.

---

## 🛠️ Herramientas Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📈 Variables Analizadas

| Variable | Descripción |
|----------|------------|
| Gasto mensual | Cantidad promedio gastada por usuario |
| Edad | Edad del usuario |
| Ingreso mensual | Ingreso declarado |
| Frecuencia de visita | Número de visitas por mes |
| Ubicación | Estado o región de México |
| Contribución fiscal | Impuestos generados por el sector |

---

## 🧮 Ejemplo de Código

```python
import pandas as pd
import matplotlib.pyplot as plt

# Cargar datos
df = pd.read_csv("casino_data.csv")

# Promedio de gasto mensual
gasto_promedio = df["gasto_mensual"].mean()

print("Gasto promedio mensual:", gasto_promedio)

# Visualización
plt.hist(df["gasto_mensual"], bins=20)
plt.title("Distribución del Gasto Mensual en Casinos")
plt.xlabel("Gasto Mensual")
plt.ylabel("Frecuencia")
plt.show()
