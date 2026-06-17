# Module `setupbase`

## Module Doc

This module defines the things that are used in setup.py for building the notebook

This includes:

    * Functions for finding things like packages, package data, etc.
    * A function for checking dependencies.

## Functions

### `find_packages()`

Find all of the packages.

### `find_package_data()`

Find package_data.

### `check_package_data()`

verify that package_data globs make sense

### `check_package_data_first()`

decorator for checking package_data before running a given command

Probably only needs to wrap build_py

### `update_package_data()`

update package_data to catch changes during setup

### `mtime()`

shorthand for mtime

### `run()`

Echo a command before running it

### `css_js_prerelease()`

decorator for building minified js/css prior to another command

### `sources()`

Generator yielding .js sources that an application depends on

### `build_main()`

Build main.min.js

### `which()`

Given a command, mode, and a PATH string, return the path which
conforms to the given mode on the PATH, or None if there is no such
file.

`mode` defaults to os.F_OK | os.X_OK. `path` defaults to the result
of os.environ.get("PATH"), or can be overridden with a custom search
path.

## Classes

### `CompileCSS`

Recompile Notebook CSS

Regenerate the compiled CSS from LESS sources.

Requires various dev dependencies, such as require and lessc.

### `CompileJS`

Rebuild Notebook Javascript main.min.js files

Calls require via build-main.js

### `JavascriptVersion`

write the javascript version to notebook javascript
