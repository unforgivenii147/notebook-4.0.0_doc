# Module `notebook.services.contents.checkpoints`

## Module Doc

Classes for managing Checkpoints.

## Functions

### `create_checkpoint()`

Create a checkpoint.

### `restore_checkpoint()`

Restore a checkpoint

### `rename_checkpoint()`

Rename a single checkpoint from old_path to new_path.

### `delete_checkpoint()`

delete a checkpoint for a file

### `list_checkpoints()`

Return a list of checkpoints for a given file

### `rename_all_checkpoints()`

Rename all checkpoints for old_path to new_path.

### `delete_all_checkpoints()`

Delete all checkpoints for the given path.

### `restore_checkpoint()`

Restore a checkpoint.

### `create_file_checkpoint()`

Create a checkpoint of the current state of a file

Returns a checkpoint model for the new checkpoint.

### `create_notebook_checkpoint()`

Create a checkpoint of the current state of a file

Returns a checkpoint model for the new checkpoint.

### `get_file_checkpoint()`

Get the content of a checkpoint for a non-notebook file.

Returns a dict of the form:
{
    'type': 'file',
    'content': <str>,
    'format': {'text','base64'},
}

### `get_notebook_checkpoint()`

Get the content of a checkpoint for a notebook.

Returns a dict of the form:
{
    'type': 'notebook',
    'content': <output of nbformat.read>,
}

## Classes

### `Checkpoints`

Base class for managing checkpoints for a ContentsManager.

Subclasses are required to implement:

create_checkpoint(self, contents_mgr, path)
restore_checkpoint(self, contents_mgr, checkpoint_id, path)
rename_checkpoint(self, checkpoint_id, old_path, new_path)
delete_checkpoint(self, checkpoint_id, path)
list_checkpoints(self, path)

### `GenericCheckpointsMixin`

Helper for creating Checkpoints subclasses that can be used with any
ContentsManager.

Provides a ContentsManager-agnostic implementation of `create_checkpoint`
and `restore_checkpoint` in terms of the following operations:

- create_file_checkpoint(self, content, format, path)
- create_notebook_checkpoint(self, nb, path)
- get_file_checkpoint(self, checkpoint_id, path)
- get_notebook_checkpoint(self, checkpoint_id, path)

To create a generic CheckpointManager, add this mixin to a class that
implement the above four methods plus the remaining Checkpoints API
methods:

- delete_checkpoint(self, checkpoint_id, path)
- list_checkpoints(self, path)
- rename_checkpoint(self, checkpoint_id, old_path, new_path)
