# ♻️ Gestión de Residuos en Ecuador con Machine Learning

> ¿Cómo gestionan sus residuos los municipios del Ecuador? Dos miradas sobre los mismos datos: primero descubrimos perfiles y después ponemos a prueba una predicción.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Datos](https://img.shields.io/badge/Datos-INEC%202024-2E7D32)

## 🗺️ El recorrido

```mermaid
flowchart LR
    A[📊 INEC 2024<br>221 municipios] --> B[👣 Huellas municipales<br>Clustering]
    A --> C[🔎 Pistas de separación<br>Clasificación]
    B -. aporta contexto .-> C
```

## 👣 01 · Huellas municipales

**Pregunta:** ¿qué perfiles de gestión aparecen en los registros municipales?

Comparamos K-Means y agrupamiento jerárquico (Ward) con 217 municipios y cuatro indicadores: cobertura de barrido, recuperación de inorgánicos, recolección diferenciada y tamaño de la operación.

**Resultado:** elegimos K-Means con 6 grupos.

| Perfil | Municipios |
|---|---:|
| Gran volumen, poca diferenciación | 56 |
| Barrido y diferenciación altos | 38 |
| Diferenciación alta, barrido limitado | 24 |
| Barrido y diferenciación bajos | 27 |
| Barrido alto, operación pequeña | 69 |
| Alta recuperación de inorgánicos | 3 |

La silueta es 0,384. Con 3 grupos era algo mayor (0,405), pero preferimos un mayor detalle. La solución es sensible a la inicialización.

📓 [Limpieza](01-huellas-municipales/01_limpieza.ipynb) · [Clustering](01-huellas-municipales/02_perfiles_clustering.ipynb) · 📄 [Informe](01-huellas-municipales/informe_huellas_municipales.pdf)

## 🔎 02 · Pistas de separación

**Pregunta:** ¿se puede predecir si un municipio reporta separación en la fuente, sin usar datos que revelen la respuesta?

Comparamos varios modelos con validación cruzada anidada y elegimos un SVM con kernel RBF y umbral de 0,375.

| En prueba (45 municipios) | SVM | Clase mayoritaria |
|---|---:|---:|
| Accuracy | 0,711 | **0,733** |
| Recall | **0,583** | 0,000 |
| F1 | **0,519** | 0,000 |
| ROC-AUC | **0,697** | 0,500 |

**Lectura:** el modelo identifica 7 de los 12 municipios que sí separan, aunque no supera en accuracy a la referencia. La prueba es pequeña y había sido consultada en versiones anteriores, así que el resultado es exploratorio.

📓 [Notebook](02-pistas-de-separacion/prediccion_separacion.ipynb) · 📄 [Informe](02-pistas-de-separacion/informe_pistas_de_separacion.pdf)

## 📁 Estructura

```
├── data/                      Base original, base limpia y diccionario
├── 01-huellas-municipales/    Limpieza, clustering e informe
└── 02-pistas-de-separacion/   Modelos supervisados e informe
```

## 🚀 Cómo reproducirlo

Descarga un notebook, ábrelo en [Google Colab](https://colab.research.google.com/) y ejecuta las celdas en orden.

## ⚠️ Alcance

Trabajo académico sobre datos reportados por los municipios. No es un ranking ni una evaluación oficial, y no sirve para asignar recursos.

## 📚 Fuente

INEC, *Estadística de Información Ambiental Económica en GAD Municipales: Gestión de Residuos Sólidos 2024*. [Portal oficial](https://www.ecuadorencifras.gob.ec/gad-municipales/)

## 👥 Equipo

Sebastián Arellano · Emilio Escobar · Karen Valverde

Aprendizaje Automático, Ciencia de Datos, PUCE · Docente: Andrés Merino
