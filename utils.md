# Module `notebook.utils`

## Module Doc

Notebook related utilities

## Functions

### `url_path_join()`

Join components of url into a relative url

Use to prevent double slash when joining subpath. This will leave the
initial and final / in place

### `path2url()`

Convert a local file path to a URL

### `url2path()`

Convert a URL to a local file path

### `url_escape()`

Escape special characters in a URL path

Turns '/foo bar/' into '/foo%20bar/'

### `url_unescape()`

Unescape special characters in a URL path

Turns '/foo%20bar/' into '/foo bar/'

### `is_hidden()`

Is a file hidden or contained in a hidden directory?

This will start with the rightmost path element and work backwards to the
given root to see if a path is hidden or in a hidden directory. Hidden is
determined by either name starting with '.' or the UF_HIDDEN flag as 
reported by stat.

Parameters
----------
abs_path : unicode
    The absolute path to check for hidden directories.
abs_root : unicode
    The absolute path of the root directory in which hidden directories
    should be checked for.

### `to_os_path()`

Convert an API path to a filesystem path

If given, root will be prepended to the path.
root must be a filesystem path already.

### `to_api_path()`

Convert a filesystem path to an API path

If given, root will be removed from the path.
root must be a filesystem path already.

### `check_version()`

check version string v >= check

If dev/prerelease tags result in TypeError for string-number comparison,
it is assumed that the dependency is satisfied.
Users on dev branches are responsible for keeping their own packages up to date.

### `_check_pid_posix()`

Copy of IPython.utils.process.check_pid
