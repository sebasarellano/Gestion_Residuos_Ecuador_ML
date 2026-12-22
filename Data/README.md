# Datos del proyecto

## Procedencia

La base `BDD_GIRS_2024_VF.csv` contiene los registros de Gestión de Residuos Sólidos de los GAD municipales del INEC, edición 2024. Consulta el [portal del INEC](https://www.ecuadorencifras.gob.ec/gad-municipales/) y el [catálogo de metadatos](https://anda.inec.gob.ec/anda5/index.php/catalog/1294).

El CSV incluido usa punto y coma como separador y codificación Windows-1252 (`cp1252`). Los cuadernos interpretan las comas decimales según la variable.

## Archivos

- `BDD_GIRS_2024_VF.csv` contiene 221 registros municipales y 213 columnas.
- `BDD_GIRS_2024_LIMPIO.csv` se genera con el cuaderno de limpieza del primer reto. Conserva 217 municipios y añade el índice original y los indicadores calculados.
- `Diccionario de variables_GRS_2024.xlsx` sirve de referencia para interpretar las variables.

Antes de reutilizar o redistribuir los archivos, consulta las condiciones aplicables en el portal del INEC.
