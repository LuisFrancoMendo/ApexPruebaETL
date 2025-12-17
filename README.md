# Ejecución
## En Google Colab
1. Subir el notebook prueba_tecnica_apex.ipynb a Colab
2. Cargar el archivo dataset .CSV en el entorno
3. Opcional subir archivo de config.yaml o descomentar la 4ta celda del notebook
4. Ejecutar todas las celdas secuencialmente

## Transformación principales
1. Filtrado de Fecha de proceso .yaml
2. Filtrado de Pais desde .yaml
3. Se agrega columna fecha, tipo dato date (para aprovechar ventajas de tipo de dato date)
4. Se filtran tipo de entrega con codigo: ZPRE, ZVE1, Z04, Z05
5. Se crea una columna agrupando dos tipos de entrega, entrega de rutina en base a los codigos: ZPRE, ZVE1 y entrega con bonificaciones en base a los codigos: Z04, Z05
6. Se crean columnas flag en base al tipo de entrega
7. Estandarizar todas las unidades a ST
8. Limpieza de precios ceros y reemplazo de valores nulos.
9. Seleccion de columnas finales

## Carga de Datos

Escritura en formato Parquet particionado por fecha


