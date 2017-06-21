Custom Django commands were created to initially populate the database with the content of the Google Sheet document managed by the Biomar team. 

# How to use

1) Export content from Google sheets: taxonomy (_ScientificNames_ sheet) and specimens (_Specimens_ sheet) in CSV.
2) Load taxonomy: `$ python manage.py import_taxonomy taxonomy.csv`
3) Load specimens and reconcile them with the taxonomy: `$ python manage.py import_specimens specimens.py`

## General remarks about CSV exports

- Separator: comma
- Column names are important, not column order

## Specific remarks about taxonomy export

## Specific remarks about specimens export

- Lat/lon use comma as a separator
- Lat/Lon use the basic EPSG:4326


