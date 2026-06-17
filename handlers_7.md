# Module `notebook.services.contents.handlers`

## Module Doc

Tornado handlers for the contents web service.

Preliminary documentation at https://github.com/ipython/ipython/wiki/IPEP-27%3A-Contents-Service

## Functions

### `sort_key()`

key function for case-insensitive sort by name and type

### `validate_model()`

Validate a model returned by a ContentsManager method.

If expect_content is True, then we expect non-null entries for 'content'
and 'format'.

### `location_url()`

Return the full URL location of a file.

Parameters
----------
path : unicode
    The API path of the file, such as "foo/bar.txt".

### `_finish_model()`

Finish a JSON request with a model, setting relevant headers, etc.

### `get()`

Return a model for a file or directory.

A directory model contains a list of models (without content)
of the files and directories it contains.

### `patch()`

PATCH renames a file or directory without re-uploading content.

### `_copy()`

Copy a file, optionally specifying a target directory.

### `_upload()`

Handle upload of a new file to path

### `_new_untitled()`

Create a new, empty untitled entity

### `_save()`

Save an existing file.

### `post()`

Create a new file in the specified path.

POST creates new files. The server always decides on the name.

POST /api/contents/path
  New untitled, empty file or directory.
POST /api/contents/path
  with body {"copy_from" : "/path/to/OtherNotebook.ipynb"}
  New copy of OtherNotebook in path

### `put()`

Saves the file in the location specified by name and path.

PUT is very similar to POST, but the requester specifies the name,
whereas with POST, the server picks the name.

PUT /api/contents/path/Name.ipynb
  Save notebook at ``path/Name.ipynb``. Notebook structure is specified
  in `content` key of JSON request body. If content is not specified,
  create a new empty notebook.

### `delete()`

delete a file in the given path

### `get()`

get lists checkpoints for a file

### `post()`

post creates a new checkpoint

### `post()`

post restores a file from a checkpoint

### `delete()`

delete clears a checkpoint for a given file

## Classes

### `NotebooksRedirectHandler`

Redirect /api/notebooks to /api/contents
