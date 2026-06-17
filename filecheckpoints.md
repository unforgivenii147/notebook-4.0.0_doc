# Module `notebook.services.contents.filecheckpoints`

## Module Doc

File-based Checkpoints implementations.

## Functions

### `create_checkpoint()`

Create a checkpoint.

### `restore_checkpoint()`

Restore a checkpoint.

### `rename_checkpoint()`

Rename a checkpoint from old_path to new_path.

### `delete_checkpoint()`

delete a file's checkpoint

### `list_checkpoints()`

list the checkpoints for a given file

This contents manager currently only supports one checkpoint per file.

### `checkpoint_path()`

find the path to a checkpoint

### `checkpoint_model()`

construct the info dict for a given checkpoint

### `create_file_checkpoint()`

Create a checkpoint from the current content of a file.

### `create_notebook_checkpoint()`

Create a checkpoint from the current content of a notebook.

### `get_notebook_checkpoint()`

Get a checkpoint for a notebook.

### `get_file_checkpoint()`

Get a checkpoint for a file.

## Classes

### `FileCheckpoints`

A Checkpoints that caches checkpoints for files in adjacent
directories.

Only works with FileContentsManager.  Use GenericFileCheckpoints if
you want file-based checkpoints with another ContentsManager.

### `GenericFileCheckpoints`

Local filesystem Checkpoints that works with any conforming
ContentsManager.
