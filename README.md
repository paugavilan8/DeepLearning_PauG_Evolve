# Caso Práctico Deep Learning — Análisis de reseñas de Travelodge (Trustpilot)

Análisis de NLP sobre las reseñas de **Travelodge** (`www.travelodge.co.uk`) en Trustpilot,
comparándola con sus competidores del sector *Travel & Vacation*. Trabajo para la asignatura
de Deep Learning (Evolve).

**Autor:** Pau Gavilán

## Objetivos
1. ¿Las reseñas son mayoritariamente positivas o negativas? ¿Y la competencia?
2. ¿Qué temas (topics) tratan las reseñas? ¿Y la competencia?
3. Para cada topic, ¿el sentimiento es positivo o negativo? ¿En qué somos mejores/peores?
4. Identificar áreas de mejora.

## Metodología
- **Limpieza** de texto (minúsculas, URLs, caracteres no alfabéticos).
- **Sentimiento** con un modelo transformer de Deep Learning
  (`cardiffnlp/twitter-roberta-base-sentiment-latest`) — **no** se usan las estrellas, porque
  el dataset está balanceado a propósito (20 reseñas de cada valor 1★–5★ por empresa → media 3.0
  idéntica en las 558 empresas).
- **Topics** con TF-IDF + NMF (scikit-learn).
- **Sentimiento por topic** y comparación con la competencia del mismo sector.

## Contenido del repositorio
| Archivo | Descripción |
|---|---|
| `analisis_travelodge.ipynb` | Notebook con todo el análisis |
| `Presentacion_Travelodge.pptx` | Presentación de resultados |
| `Guion_Presentacion_Travelodge.docx` | Guion para el vídeo de presentación |
| `requirements.txt` | Dependencias de Python |

## Datos
El dataset `trustpilot-reviews-123k.csv` (123.181 reseñas, ~124 MB) **no se incluye** en el
repositorio por superar el límite de tamaño de GitHub. Colócalo en la misma carpeta que el
notebook antes de ejecutarlo.

## Cómo ejecutar
```bash
python -m venv venv
# Windows:
venv\Scripts\Activate.ps1
# Mac/Linux:
source venv/bin/activate

python -m pip install -r requirements.txt
jupyter notebook   # abre analisis_travelodge.ipynb y Run All
```
La primera ejecución descarga el modelo de sentimiento de HuggingFace (~500 MB, requiere internet).
En CPU el análisis tarda unos minutos.
