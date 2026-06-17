# Module `notebook.services.contents.manager`

## Module Doc

A base class for contents managers.

## Functions

### `run_pre_save_hook()`

Run the pre-save hook if defined, and log errors

### `dir_exists()`

Does a directory exist at the given path?

Like os.path.isdir

Override this method in subclasses.

Parameters
----------
path : string
    The path to check

Returns
-------
exists : bool
    Whether the path does indeed exist.

### `is_hidden()`

Is path a hidden directory or file?

Parameters
----------
path : string
    The path to check. This is an API path (`/` separated,
    relative to root dir).

Returns
-------
hidden : bool
    Whether the path is hidden.

### `file_exists()`

Does a file exist at the given path?

Like os.path.isfile

Override this method in subclasses.

Parameters
----------
path : string
    The API path of a file to check for.

Returns
-------
exists : bool
    Whether the file exists.

### `exists()`

Does a file or directory exist at the given path?

Like os.path.exists

Parameters
----------
path : string
    The API path of a file or directory to check for.

Returns
-------
exists : bool
    Whether the target exists.

### `get()`

Get a file or directory model.

### `save()`

Save a file or directory model to path.

Should return the saved model with no content.  Save implementations
should call self.run_pre_save_hook(model=model, path=path) prior to
writing any data.

### `delete_file()`

Delete the file or directory at path.

### `rename_file()`

Rename a file or directory.

### `delete()`

Delete a file/directory and any associated checkpoints.

### `rename()`

Rename a file and any checkpoints associated with that file.

### `update()`

Update the file's path

For use in PATCH requests, to enable renaming a file without
re-uploading its contents. Only used for renaming at the moment.

### `get_kernel_path()`

Return the API path for the kernel

KernelManagers can turn this value into a filesystem path,
or ignore it altogether.

The default value here will start kernels in the directory of the
notebook server. FileContentsManager overrides this to use the
directory containing the notebook.

### `increment_filename()`

Increment a filename until it is unique.

Parameters
----------
filename : unicode
    The name of a file, including extension
path : unicode
    The API path of the target's directory

Returns
-------
name : unicode
    A filename that is unique, based on the input filename.

### `validate_notebook_model()`

Add failed-validation message to model

### `new_untitled()`

Create a new untitled file or directory in path

path must be a directory

File extension can be specified.

Use `new` to create files with a fully specified path (including filename).

### `new()`

Create a new file or directory and return its model with no content.

To create a new untitled entity in a directory, use `new_untitled`.

### `copy()`

Copy an existing file and return its new model.

If to_path not specified, it will be the parent directory of from_path.
If to_path is a directory, filename will increment `from_path-Copy#.ext`.

from_path must be a full path to a file.

### `trust_notebook()`

Explicitly trust a notebook

Parameters
----------
path : string
    The path of a notebook

### `check_and_sign()`

Check for trusted cells, and sign the notebook.

Called as a part of saving notebooks.

Parameters
----------
nb : dict
    The notebook dict
path : string
    The notebook's path (for logging)

### `mark_trusted_cells()`

Mark cells as trusted if the notebook signature matches.

Called as a part of loading notebooks.

Parameters
----------
nb : dict
    The notebook object (in current nbformat)
path : string
    The notebook's path (for logging)

### `should_list()`

Should this file/directory name be displayed in a listing?

### `create_checkpoint()`

Create a checkpoint.

### `restore_checkpoint()`

Restore a checkpoint.

## Classes

### `ContentsManager`

Base class for serving files and directories.

This serves any text or binary file,
as well as directories,
with special handling for JSON notebook documents.

Most APIs take a path argument,
which is always an API-style unicode path,
and always refers to a directory.

- unicode, not url-escaped
- '/'-separated
- leading and trailing '/' will be stripped
- if unspecified, path defaults to '',
  indicating the root path.
