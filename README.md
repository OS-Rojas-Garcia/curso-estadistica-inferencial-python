# Análisis Estadístico Inferencial con Python

Notebooks de ejercicios y código de práctica para el curso de 20 horas
*Análisis Estadístico Inferencial con Python* (5 sesiones de 4 horas).

Este repositorio contiene **únicamente el código de práctica** extraído de
las diapositivas Beamer de cada sesión. Para la teoría completa (definiciones,
fórmulas, marcos conceptuales), consulta los archivos `.tex` / `.pdf` de cada
sesión que se entregan por separado.

## Estructura

```
notebooks/
├── sesion1_ejercicios.ipynb   # Ecosistema Python, NumPy, pandas, dataset Titanic
├── sesion2_ejercicios.ipynb   # scipy.stats, distribuciones, simulación del CLT
├── sesion3_ejercicios.ipynb   # IC para medias/proporciones, Levene, bootstrap
├── sesion4_ejercicios.ipynb   # t-tests, Chi-cuadrada, tamaño del efecto, FDR/Bonferroni
└── sesion5_ejercicios.ipynb   # Correlación, regresión OLS, ANOVA, Tukey HSD
```

Cada notebook usa celdas Markdown como separadores que indican **a qué punto
del temario** corresponde la celda de código siguiente — para que sea fácil
ubicar cada ejercicio dentro de la estructura del curso mientras se repasa.

## Cómo trabajar con estos notebooks

### Opción A — Google Colab (recomendado para clase, cero instalación)
1. Sube el archivo `.ipynb` de la sesión a [Google Colab](https://colab.research.google.com)
   (`Archivo → Subir notebook`), o ábrelo directamente desde GitHub una vez
   que el repo esté en línea.
2. Todas las librerías usadas (`numpy`, `pandas`, `scipy`, `statsmodels`,
   `seaborn`, `scikit-learn`) ya vienen preinstaladas en Colab — no se
   necesita ningún `pip install` adicional salvo `pingouin` si se usa.

### Opción B — Jupyter local (Anaconda)
```bash
conda create -n stats_curso python=3.11
conda activate stats_curso
pip install -r requirements.txt
jupyter lab
```
Luego abre cualquier notebook desde la carpeta `notebooks/`.

## Datasets utilizados

Todos los datasets se cargan en línea — no requieren descarga manual:

| Sesión | Dataset | Fuente |
|---|---|---|
| 1 | `titanic` | `seaborn.load_dataset('titanic')` |
| 1, 5 | `tips` | `seaborn.load_dataset('tips')` |
| 5 | `california_housing` | `sklearn.datasets.fetch_california_housing()` |

> **Nota:** la Sesión 5 requiere conexión a internet la primera vez que se
> ejecuta, ya que `fetch_california_housing()` descarga el dataset.

## Notas de uso

- Las semillas aleatorias (`np.random.seed(42)`) están fijadas en los
  ejercicios de simulación (CLT, bootstrap) para que los resultados sean
  reproducibles entre ejecuciones.
- El código fue verificado ejecutándolo de extremo a extremo antes de subirlo
  a este repositorio.
