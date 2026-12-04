# Taller: Trabajo con textos en R

Material del taller dictado para el Grupo de [R de Rosario](https://renrosario.rbind.io/) (marzo 2024).

Introducción práctica al análisis de textos en R: desde importar PDFs hasta visualizar frecuencias y n-gramas.

## Contenido

- Importación de archivos PDF a R.
- Preprocesamiento: limpieza, tokenización, stemming, lematización y palabras vacías.
- Cálculo de estadísticas: Frecuencia de términos y TF-IDF.
- Visualización de datos textuales.
- N-gramas y diagramas de red.
- Matrices documento-término (DTM)

## Archivos del repositorio

| Archivo | Descripción |
|---|---|
| `Trabajo con textos en R - Codigo.qmd` | Código fuente (Quarto) del taller |
| `Trabajo con textos en R.html` | Versión renderizada |
| `Introduccion.pptx` | Presentación introductoria |
| `2001_una_odisea_espacial.pdf` | PDF de ejemplo |
| `lemmatization-es.txt` | Diccionario de lemas en español ([Měchura](https://github.com/michmech/lemmatization-lists)) |
| `Mis PDF/` | Carpeta con los PDF usados en los ejemplos |

## Paquetes utilizados

```r
install.packages(c(
  "pdftools", "tidytext", "corpus", "stopwords", "quanteda",
  "ggwordcloud", "igraph", "ggraph", "tidyverse"
))
```

## Fuentes

- Silge & Robinson (2017). [*Text mining with R*](https://www.tidytextmining.com/)
- Hvitfeldt & Silge (2022). [*Supervised Machine Learning for Text Analysis in R*](https://smltar.com/)
- Porras (2020). [*Curso de Procesamiento del Lenguaje Natural*](https://rpubs.com/hugoporras/)
- Clark (2018). [*An Introduction to Text Processing and Analysis with R*](https://m-clark.github.io/text-analysis-with-R/)
