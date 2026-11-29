# Tarea 3 de Inteligencia Artificial

En [Tarea3.ipynb](Tarea3.ipynb) se entrenaron y compararon dos redes neuronales convolucionales (CNN) para clasificar imágenes submarinas de peces del conjunto Fish4Knowledge. [Fuente del dataset](https://groups.inf.ed.ac.uk/vision/DATASETS/FISH4KNOWLEDGE/WEBSITE/GROUNDTRUTH/RECOG/)

## Qué se hizo en el notebook

1. **Exploración y preparación de los datos.** Se revisaron 27.370 imágenes de 23 clases. Se dividieron en entrenamiento, validación y prueba con proporciones aproximadas de 70 %, 15 % y 15 %. Las imágenes de una misma trayectoria y las copias idénticas quedaron juntas para evitar cruces entre conjuntos. Las entradas se ajustaron a 64 × 64 píxeles conservando la relación de aspecto mediante relleno.
2. **Entrenamiento de la CNN base.** Se evaluaron cuatro configuraciones que variaron la profundidad, la tasa de aprendizaje o el tamaño del lote. Por pérdida de validación se eligió la red de tres bloques convolucionales con 32, 64 y 128 filtros.
3. **Entrenamiento con dropout.** Sobre la CNN seleccionada se probaron tasas de 0,25 y 0,50 después del último *pooling* o después de la capa densa. La menor pérdida de validación se obtuvo con una tasa de 0,25 después del último *pooling*. Cada una de las ocho configuraciones se entrenó durante 30 épocas y se conservó su mejor época según validación.
4. **Evaluación y conclusiones.** Se evaluaron ambos modelos en el mismo conjunto de prueba. El notebook incluye las curvas de pérdida y *accuracy*, las matrices de confusión y una discusión del sobreajuste observado en ambas CNN.

## Resultados en prueba

| Modelo | Accuracy | F1 macro |
|---|---:|---:|
| CNN base | 94,74 % | 61,65 % |
| CNN con dropout | 94,71 % | 63,05 % |

La variante con dropout mantuvo un *accuracy* similar y obtuvo un F1 macro 1,40 puntos porcentuales mayor en esta partición.

## Abrir el notebook

En la raíz del repositorio, crea un entorno con Python 3.12 en macOS o Linux.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Extrae el dataset del curso y coloca `fish_image/` junto al notebook, con una carpeta por clase. Si el dataset ya está un nivel por encima del repositorio, puedes enlazarlo con `ln -s ../fish_image fish_image`.

Inicia Jupyter desde esa misma carpeta.

```sh
jupyter notebook Tarea3.ipynb
```

El notebook guarda los índices de las particiones en `checkpoints/particiones.csv` y las métricas por época en `checkpoints/historial.csv`. El entrenamiento usa CUDA o Metal cuando están disponibles y puede tardar considerablemente en CPU.

## Verificar la ejecución

Para verificar desde la terminal que todas las celdas se ejecutan en un kernel nuevo, usa el entorno activado.

```sh
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 --stdout Tarea3.ipynb > /dev/null
```
