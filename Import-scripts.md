Custom Django commands were created to initially populate the database with the content of the Google Sheet document managed by the Biomar team. 

# How to use

1) Export content from Google sheets: taxonomy (_ScientificNames_ sheet) and specimens (_Specimens_ sheet) in CSV.
2) Load taxonomy: `$ python manage.py import_taxonomy taxonomy.csv`
3) Load specimens and reconcile them with the taxonomy: `$ python manage.py import_specimens specimens.py`
4) You also need to interpret dates/date ranges= `python manage.py interpret_capture_dates`

## General remarks about CSV exports

- Separator: comma
- Column names are important, not column order
- The two `import_XXX` commands take a `--truncate` argument which may come handy for repeated imports (during development/debugging for example)

## Specific remarks about taxonomy export

## Specific remarks about specimens export

- Lat/lon use comma as a separator
- Lat/Lon use the basic EPSG:4326


