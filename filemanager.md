# Module `notebook.services.contents.filemanager`

## Module Doc

A contents manager that uses the local file system for storage.

## Functions

### `_post_save_script()`

convert notebooks to Python script after save with nbconvert

replaces `ipython notebook --script`

### `run_post_save_hook()`

Run the post-save hook if defined, and log errors

### `_root_dir_changed()`

Do a bit of validation of the root_dir.

### `is_hidden()`

Does the API style path correspond to a hidden directory or file?

Parameters
----------
path : string
    The path to check. This is an API path (`/` separated,
    relative to root_dir).

Returns
-------
hidden : bool
    Whether the path exists and is hidden.

### `file_exists()`

Returns True if the file exists, else returns False.

API-style wrapper for os.path.isfile

Parameters
----------
path : string
    The relative path to the file (with '/' as separator)

Returns
-------
exists : bool
    Whether the file exists.

### `dir_exists()`

Does the API-style path refer to an extant directory?

API-style wrapper for os.path.isdir

Parameters
----------
path : string
    The path to check. This is an API path (`/` separated,
    relative to root_dir).

Returns
-------
exists : bool
    Whether the path is indeed a directory.

### `exists()`

Returns True if the path exists, else returns False.

API-style wrapper for os.path.exists

Parameters
----------
path : string
    The API path to the file (with '/' as separator)

Returns
-------
exists : bool
    Whether the target exists.

### `_base_model()`

Build the common base of a contents model

### `_dir_model()`

Build a model for a directory

if content is requested, will include a listing of the directory

### `_file_model()`

Build a model for a file

if content is requested, include the file contents.

format:
  If 'text', the contents will be decoded as UTF-8.
  If 'base64', the raw bytes contents will be encoded as base64.
  If not specified, try to decode as UTF-8, and fall back to base64

### `_notebook_model()`

Build a notebook model

if content is requested, the notebook content will be populated
as a JSON structure (not double-serialized)

### `get()`

Takes a path for an entity and returns its model

Parameters
----------
path : str
    the API path that describes the relative path for the target
content : bool
    Whether to include the contents in the reply
type : str, optional
    The requested type - 'file', 'notebook', or 'directory'.
    Will raise HTTPError 400 if the content doesn't match.
format : str, optional
    The requested format for file contents. 'text' or 'base64'.
    Ignored if this returns a notebook or directory model.

Returns
-------
model : dict
    the contents model. If content=True, returns the contents
    of the file or directory as well.

### `_save_directory()`

create a directory

### `save()`

Save the file model and return the model with no content.

### `delete_file()`

Delete file at path.

### `rename_file()`

Rename a file.

### `get_kernel_path()`

Return the initial API path of  a kernel associated with a given notebook
