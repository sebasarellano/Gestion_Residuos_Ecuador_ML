# Gestión de residuos en Ecuador con Machine Learning

Dos análisis de los registros municipales del INEC de 2024. El primero descubre perfiles de gestión y el segundo evalúa si se puede predecir el reporte de separación en la fuente.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Recorrido

```mermaid
flowchart LR
    A[INEC 2024 · 221 municipios] --> B[Perfiles municipales · clustering]
    A --> C[Separación reportada · clasificación]
    B -. contexto .-> C
```

## 01 · Huellas municipales

**Pregunta.** ¿Qué perfiles aparecen al comparar cobertura de barrido, recuperación de inorgánicos, recolección diferenciada y tamaño de operación?

Comparamos K-Means y agrupamiento jerárquico con Ward sobre 217 municipios. Elegimos seis grupos para describir diferencias entre indicadores. La silueta fue 0,384, frente a 0,405 con tres grupos. Algunos grupos son pequeños y sensibles a la inicialización.

![Proyección PCA de los seis perfiles municipales](assets/perfiles_pca.png)

Los dos componentes de la proyección explican el 58,93 % de la variabilidad. Las métricas de agrupamiento se calcularon sobre los cuatro indicadores estandarizados.

| Perfil | Municipios |
|---|---:|
| Gran volumen, poca diferenciación | 56 |
| Barrido y diferenciación altos | 38 |
| Diferenciación alta, barrido limitado | 24 |
| Barrido y diferenciación bajos | 27 |
| Barrido alto, operación pequeña | 69 |
| Alta recuperación de inorgánicos | 3 |

[Preparación](01-huellas-municipales/01_limpieza.ipynb) · [Clustering](01-huellas-municipales/02_perfiles_clustering.ipynb) · [Informe](01-huellas-municipales/informe_huellas_municipales.pdf)

## 02 · Pistas de separación

**Pregunta.** ¿Podemos estimar si un municipio reporta separación en la fuente usando características del servicio que no revelan directamente esa respuesta?

Comparamos clasificadores mediante validación cruzada anidada. El SVM obtuvo ROC-AUC medio de 0,737 en validación y 0,697 en la prueba de 45 municipios.

![Curva ROC y precisión-recall del SVM en prueba](assets/curva_roc.png)

| Métrica en prueba | SVM | Clase mayoritaria |
|---|---:|---:|
| Exactitud | 0,711 | 0,733 |
| Recall | 0,583 | 0,000 |
| F1 | 0,519 | 0,000 |
| ROC-AUC | 0,697 | 0,500 |

El modelo identificó 7 de los 12 municipios que reportan separación. La prueba es pequeña y ya había sido consultada en versiones anteriores del trabajo, por lo que los resultados son exploratorios.

[Clasificación](02-pistas-de-separacion/prediccion_separacion.ipynb) · [Informe](02-pistas-de-separacion/informe_pistas_de_separacion.pdf)

## Cómo ejecutarlo

Se recomienda Python 3.11. Descarga o clona el repositorio completo y abre una terminal en su raíz. Instala las dependencias y abre JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Ejecuta los cuadernos de arriba abajo en este orden.

1. `01-huellas-municipales/01_limpieza.ipynb` regenera el CSV limpio en `Data/`.
2. `01-huellas-municipales/02_perfiles_clustering.ipynb` lee el CSV limpio.
3. `02-pistas-de-separacion/prediccion_separacion.ipynb` lee el CSV original y ejecuta la comparación de modelos.

Los cuadernos buscan `Data/` desde la raíz o sus subcarpetas. Los resultados exportados se guardan en `resultados/reto1/` y `resultados/reto2/`. La búsqueda de hiperparámetros del segundo reto puede tardar varios minutos.

Para usar Colab, descarga el repositorio completo, descomprime su contenido en el entorno de Colab y establece como directorio de trabajo la raíz que contiene `Data/`. Abre después los cuadernos desde esa copia.

## Estructura

```text
Data/                         CSV original, CSV limpio y diccionario
01-huellas-municipales/        Preparación, clustering e informe
02-pistas-de-separacion/       Clasificación e informe
assets/                       Gráficos del README
requirements.txt              Dependencias de Python
```

## Fuente y alcance

Fuente de los datos [INEC, GAD Municipales](https://www.ecuadorencifras.gob.ec/gad-municipales/), edición 2024. Consulta [la documentación de los archivos](Data/README.md).

Los registros reflejan información reportada por los municipios. Los perfiles y las predicciones tienen fines académicos y requieren verificación adicional antes de cualquier uso práctico.

## Equipo

Sebastián Arellano · Emilio Escobar · Karen Valverde

Aprendizaje Automático, Ciencia de Datos, PUCE · Docente Andrés Merino
