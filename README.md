# 🧪 Proyecto: Dr. Semmelweis y la importancia del lavado de manos

## 📌 Descripción

Este proyecto analiza datos históricos del Dr. Ignaz Semmelweis, quien descubrió que el lavado de manos reduce significativamente las muertes por fiebre puerperal en hospitales.

Se trabaja con datos de nacimientos y muertes en dos clínicas del Hospital General de Viena entre 1841 y 1847.

---

## 📂 Dataset

Se utilizan dos archivos:

### 1. `yearly_deaths_by_clinic.csv`
Contiene datos anuales por clínica.

| Columna | Descripción |
|--------|------------|
| year | Año (1841 - 1846) |
| births | Número de nacimientos |
| deaths | Número de muertes |
| clinic | Clínica (Clinic 1 o Clinic 2) |

---

### 2. `monthly_deaths.csv`
Contiene datos mensuales de la Clínica 1.

| Columna | Descripción |
|--------|------------|
| date | Fecha (YYYY-MM-DD) |
| births | Número de nacimientos |
| deaths | Número de muertes |

---

## ⚙️ Proceso de Análisis

### 1. Carga de datos

```python
import pandas as pd
import math
import matplotlib.pyplot as plt

monthly_deaths = pd.read_csv('data/monthly_deaths.csv')
yearly_deaths_by_clinic = pd.read_csv('data/yearly_deaths_by_clinic.csv')
```

---

### 2. Cálculo de proporción de muertes

Se calcula la tasa de mortalidad:

```python
yearly_deaths_by_clinic['proportion'] = yearly_deaths_by_clinic['deaths'] / yearly_deaths_by_clinic['births']
monthly_deaths['proportion'] = monthly_deaths['deaths'] / monthly_deaths['births']
```

---

### 3. Año con mayor mortalidad

```python
index_year = yearly_deaths_by_clinic.groupby('clinic')['proportion'].idxmax()
highest_year = int(yearly_deaths_by_clinic.iloc[index_year].year.iloc[0])
```

Resultado: **1842**

---

### 4. Identificación del inicio del lavado de manos

```python
monthly_deaths['handwashing_started'] = monthly_deaths['date'] >= '1847-06-01'
```

---

### 5. Comparación antes y después

```python
monthly_deaths_mean = monthly_deaths.groupby('handwashing_started')['proportion'].mean().reset_index()
```

Resultados:

- Antes: **0.105**
- Después: **0.021**

---

## 📊 Estadística

### Diferencia de medias

```python
mean_diff = monthly_deaths_true.mean() - monthly_deaths_false.mean()
```

Resultado:

```
-0.0839
```

Indica una reducción significativa en la mortalidad.

---

### Error estándar (SE)

```python
SE = math.sqrt(
    (std_false**2 / n_false) + 
    (std_true**2 / n_true)
)
```

Resultado:

```
0.00873
```

---

### Intervalo de confianza (95%)

```python
upper = mean_diff + 1.96 * SE
lower = mean_diff - 1.96 * SE
```

Resultado:

```
[-0.1010 , -0.0668]
```

---

## 📈 Interpretación

- La diferencia es **negativa**, lo que indica reducción de muertes.
- El intervalo **no incluye 0**, por lo tanto:
  
👉 El efecto es estadísticamente significativo.

---

## 🧠 Conclusión

El lavado de manos redujo drásticamente la tasa de mortalidad en el hospital.

Este análisis confirma cuantitativamente el descubrimiento de Semmelweis y demuestra el impacto de medidas higiénicas en la medicina.

---

## 🛠️ Tecnologías usadas

- Python
- Pandas
- Math
- Matplotlib

---

## 📌 Notas

- Se utilizó un intervalo de confianza del 95% (Z = 1.96)
- El análisis se basa en comparación de medias entre dos grupos independientes

---
