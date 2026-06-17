# Module `notebook.services.contents.fileio`

## Module Doc

Utilities for file-based Contents/Checkpoints managers.

## Functions

### `_copy_metadata()`

Copy the set of metadata we want for atomic_writing.

Permission bits and flags. We'd like to copy file ownership as well, but we
can't do that.

### `atomic_writing()`

Context manager to write to a file only if the entire write is successful.

This works by copying the previous file contents to a temporary file in the
same directory, and renaming that file back to the target if the context
exits with an error. If the context is successful, the new data is synced to
disk and the temporary file is removed.

Parameters
----------
path : str
  The target file to write to.

text : bool, optional
  Whether to open the file in text mode (i.e. to write unicode). Default is
  True.

encoding : str, optional
  The encoding to use for files opened in text mode. Default is UTF-8.

**kwargs
  Passed to :func:`io.open`.

### `open()`

wrapper around io.open that turns permission errors into 403

### `atomic_writing()`

wrapper around atomic_writing that turns permission errors to 403

### `perm_to_403()`

context manager for turning permission errors into 403.

### `_copy()`

copy src to dest

like shutil.copy2, but log errors in copystat

### `_get_os_path()`

Given an API path, return its file system path.

Parameters
----------
path : string
    The relative API path to the named file.

Returns
-------
path : string
    Native, absolute OS path to for a file.

Raises
------
404: if path is outside root

### `_read_notebook()`

Read a notebook from an os path.

### `_save_notebook()`

Save a notebook to an os_path.

### `_read_file()`

Read a non-notebook file.

os_path: The path to be read.
format:
  If 'text', the contents will be decoded as UTF-8.
  If 'base64', the raw bytes contents will be encoded as base64.
  If not specified, try to decode as UTF-8, and fall back to base64

### `_save_file()`

Save content of a generic file.

## Classes

### `FileManagerMixin`

Mixin for ContentsAPI classes that interact with the filesystem.

Provides facilities for reading, writing, and copying both notebooks and
generic files.

Shared by FileContentsManager and FileCheckpoints.

Note
----
Classes using this mixin must provide the following attributes:

root_dir : unicode
    A directory against against which API-style paths are to be resolved.

log : logging.Logger
