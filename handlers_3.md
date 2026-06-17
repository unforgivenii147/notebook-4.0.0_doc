# Module `notebook.nbconvert.handlers`

## Module Doc

Tornado handlers for nbconvert.

## Functions

### `respond_zip()`

Zip up the output and resource files and respond with the zip file.

Returns True if it has served a zip file, False if there are no resource
files, in which case we serve the plain output file.

### `get_exporter()`

get an exporter, raising appropriate errors
