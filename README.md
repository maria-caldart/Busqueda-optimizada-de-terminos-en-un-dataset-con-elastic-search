# Lab 6 · Introducción a ElasticSearch

Notebook: `06elastic_intro.ipynb`

## Objetivo
Aprender los fundamentos de **ElasticSearch** (indexar documentos y hacer consultas desde Python) y comparar su búsqueda con el modelo booleano del Lab 2 usando Cranfield.

## Contenido
1. **Conceptos**: equivalencia con una base relacional (índice ≈ base de datos, documento ≈ fila, campo ≈ columna).
2. **Puesta en marcha**: ElasticSearch 8.2.2 como servicio local (`http://localhost:9200`), con `xpack.security.enabled: false` y rutas de datos/logs en `/tmp`.
3. **Primeros pasos con texto de prueba (`lorem`)**: crear índice, indexar, `match_all`, búsqueda por una o varias palabras (`or` / `and`) y borrado del índice.
4. **Carga masiva** con `helpers.bulk` y uso de `explain=True` para ver el cálculo del score **BM25**.
5. **Experimento con Cranfield**:
   - Índice con analizador `english` (minúsculas + stopwords + stemming).
   - Evaluación con recall, precision y F-measure frente a los qrels.
   - Comparación con el modelo booleano (OR y AND) del Lab 2, inspección del ranking de la consulta 1 y desglose BM25 de los 3 primeros resultados.

## Resultados (medias, 225 consultas)
| Modelo | Recall | Precisión | F-measure |
|---|---|---|---|
| Booleano OR | 0.946 | 0.0088 | 0.0174 |
| Booleano AND | 0.015 | 0.0383 | 0.0186 |
| ElasticSearch (todos los resultados) | 0.962 | 0.0077 | 0.0152 |

**Conclusión:** con estas métricas ElasticSearch se parece al booleano con OR, porque devuelve todo documento con algún término de la consulta. Su ventaja está en el **ranking BM25** (por ejemplo, en la consulta 1, 4 de los 10 primeros son relevantes), que estas métricas no miden; harían falta Precision@k, MAP o nDCG.

## Requisitos
- ElasticSearch ejecutándose en la máquina local (no sirve Google Colab).
```bash
pip install ir_datasets pandas nltk elasticsearch elasticsearch-dsl lorem numpy
```
