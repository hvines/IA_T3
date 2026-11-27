# Tarea 3 de Inteligencia Artificial

`Tarea3.ipynb` reúne la preparación del dataset, el entrenamiento de ambas CNN y su comparación. El equipo completa la autoría, las justificaciones del diseño y el análisis en celdas Markdown.

## Abrir el notebook

En la raíz del repositorio, crea un entorno con Python 3.12 en macOS o Linux.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Coloca `fish_image/` junto al notebook, con una carpeta por clase. En la carpeta local de la tarea, la copia original está un nivel por encima del repositorio. Puedes enlazarla con `ln -s ../fish_image fish_image` si la ruta `fish_image` todavía no existe. En un clon nuevo, extrae el ZIP provisto por el curso para obtener esa misma estructura. Git excluye tanto el dataset como el ZIP. [Fuente del dataset](https://groups.inf.ed.ac.uk/vision/DATASETS/FISH4KNOWLEDGE/WEBSITE/GROUNDTRUTH/RECOG/)

Inicia Jupyter desde esa misma carpeta.

```sh
jupyter notebook Tarea3.ipynb
```

`requirements.txt` fija las versiones de Jupyter y de las bibliotecas del experimento. El notebook guarda los índices en `checkpoints/particiones.csv` y las métricas por época en `checkpoints/historial.csv`. Usa CUDA o Metal cuando están disponibles. La ejecución de las ocho configuraciones puede demorar considerablemente en CPU.

## Verificar y entregar

Completa tu nombre, las celdas de trabajo y el análisis en Markdown. Actualiza la declaración de IA según el uso efectivo. Reinicia el kernel, ejecuta todas las celdas y guarda el notebook con sus salidas. También puedes verificar la ejecución completa desde el entorno activado.

```sh
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 --stdout Tarea3.ipynb > /dev/null
```

El plan se organizó para trabajo individual. Los PDF adjuntos indican grupos de dos o tres y el ejemplo de nombre de la rúbrica termina en `_Tarea1.ipynb`. Verifica en Canvas la modalidad y el nombre de archivo vigentes antes de entregar. Si Canvas confirma la modalidad individual y omite el formato, usa `Nombre_Apellido_Tarea1.ipynb`.

El plazo indicado en el enunciado es el domingo **29 de noviembre de 2026 a las 23:59**, hora de Santiago. Sube a Canvas el notebook y un video de **hasta 15 minutos** que muestre el desarrollo, los resultados y el análisis. Comprueba que se registre la entrega.
