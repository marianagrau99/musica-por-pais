# Hábitos de escucha en Last.fm (2005–2014)

¿Cómo cambia el perfil musical de un país a otro? ¿Qué artistas se mantienen entre los más escuchados y cuáles llegan a más oyentes según la edad? Este proyecto de Visualización de Datos explora esas preguntas a partir de las escuchas registradas en Last.fm entre 2005 y 2014.

## Qué se puede explorar

| Pregunta | Cómo leer la visualización |
|---|---|
| ¿Cómo varía el perfil sonoro por país? | En el mapa se puede elegir entre nueve características, como energía o bailabilidad. El color representa el promedio de cada país. Al pasar el cursor se ve el valor exacto y cuántos usuarios lo componen. |
| ¿Qué países escuchan a los mismos artistas? | El mapa de calor compara los diez países con más usuarios. Cada celda muestra la similitud del coseno entre los perfiles de dos países, calculados a partir de la proporción de oyentes de cada artista. La tabla incluye los cinco pares más similares de toda la muestra. |
| ¿Cómo cambió el ranking anual? | El gráfico de líneas permite seguir a un artista que haya entrado al top 10 y ver su posición hasta el puesto 15. Las barras muestran cuántos años pasó cada artista en el top 10. El ranking se ordena por oyentes distintos. |
| ¿Qué artistas tienen mayor alcance en cada franja de edad? | El selector muestra los diez primeros artistas de cada grupo. Una barra del 40 % indica que cuatro de cada diez usuarios de esa franja escucharon al artista al menos una vez. |

## Algunos resultados

- **Por país.** Entre los 56 países del mapa, Finlandia tiene el mayor promedio de energía (0,741) e Irán el menor (0,578). Al comparar la distribución de oyentes por artista, el par más parecido es Rusia y Ucrania (0,982).
- **A lo largo del tiempo.** Radiohead encabezó el ranking durante seis años seguidos, de 2007 a 2012. Daft Punk pasó al primer puesto en 2013 y lo mantuvo durante los meses registrados de 2014.
- **Por edad.** Arctic Monkeys lidera entre los usuarios de 10 a 19 años (36,3 %). Daft Punk ocupa el primer lugar en las franjas de 20 a 24 y de 25 a 29 años. A partir de los 30 años, Radiohead tiene el mayor alcance (39,3 %).

## Cómo reproducir el análisis

Se necesita Python con Jupyter, NumPy, pandas, DuckDB, Plotly, pycountry, scikit-learn y Altair 5 o posterior. Las notebooks usan `config.py` para ubicar los datos y consultar los archivos con DuckDB.

1. Colocar los archivos Parquet de entrada en `data/parquet/`. Si se parte de los TSV originales, convertirlos con `00_convertir_a_parquet.py`.
2. Ejecutar `01_exploracion.ipynb` para revisar la cobertura, los faltantes y la actividad por usuario. Luego ejecutar `02_limpieza.ipynb` para preparar las escuchas y los datos de los usuarios.
3. Ejecutar `03_tablas.ipynb` para generar las tablas agregadas en `data/tablas/`.
4. Abrir `04_visualizaciones.ipynb` y ejecutar las celdas en orden. Si las tablas ya están generadas, se puede empezar en este paso.
5. Para explorar la versión ampliada del mapa, generar sus datos con `05_datos_mapa_web.ipynb`. La página del mapa está en `mapa_web/mapa_paises.html`.

## Alcance de los datos

Los resultados describen a los usuarios de Last.fm incluidos en la muestra. Para comparar países y franjas de edad se consideran usuarios con al menos 100 escuchas. En el mapa sonoro se incluyen países con al menos 50 usuarios y canciones con características de audio disponibles. Primero se calcula el promedio de cada persona y después el de su país, para que quienes registraron más escuchas tengan el mismo peso que los demás.

El ranking anual se calcula directamente sobre las escuchas limpias. En la comparación por edad se usan las edades declaradas entre 10 y 90 años. Una persona sin edad válida todavía puede aportar al análisis por país.

## Fuentes

- [Culture-Aware Music Recommendation Dataset](https://zenodo.org/records/3477842)
- [Catálogo de artistas de LFM-1b](https://zenodo.org/records/3964506)
