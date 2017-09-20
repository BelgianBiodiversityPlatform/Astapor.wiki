Custom Django commands were created to initially populate the database with the content of the Google Sheet document managed by the Biom@r team. 

# How to use

1) Export content from Google sheets: taxonomy (_ScientificNames_ sheet) and specimens (_Specimens_ sheet) in CSV.
2) $ python manage.py full_import specimens.csv taxonomy.csv

(Alternatively, you can manually call the different scripts: `import_specimens`, `import_taxonomy`, `reconcile_taxonomy`, ... that are called in `full_import.py`)

## General remarks about CSV exports

- Separator: comma
- Column names are important, not column order
- The two `import_XXX` commands take a `--truncate` argument which may come handy for repeated imports (during development/debugging for example)

## Specific remarks about taxonomy export

## Specific remarks about specimens export

- Lat/lon use comma as a separator
- Lat/Lon use the basic EPSG:4326


