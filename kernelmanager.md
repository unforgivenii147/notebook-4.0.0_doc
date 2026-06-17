# Module `notebook.services.kernels.kernelmanager`

## Module Doc

A MultiKernelManager for use in the notebook webserver

- raises HTTPErrors
- creates REST API models

## Functions

### `_root_dir_changed()`

Do a bit of validation of the root dir.

### `_handle_kernel_died()`

notice that a kernel died

### `cwd_for_path()`

Turn API path into absolute OS path.

### `start_kernel()`

Start a kernel for a session and return its kernel_id.

Parameters
----------
kernel_id : uuid
    The uuid to associate the new kernel with. If this
    is not None, this kernel will be persistent whenever it is
    requested.
path : API path
    The API path (unicode, '/' delimited) for the cwd.
    Will be transformed to an OS path relative to root_dir.
kernel_name : str
    The name identifying which kernel spec to launch. This is ignored if
    an existing kernel is returned, but it may be checked in the future.

### `shutdown_kernel()`

Shutdown a kernel by kernel_id

### `kernel_model()`

Return a dictionary of kernel information described in the
JSON standard model.

### `list_kernels()`

Returns a list of kernel_id's of kernels running.

### `_check_kernel_id()`

Check a that a kernel_id exists and raise 404 if not.

## Classes

### `MappingKernelManager`

A KernelManager that handles notebook mapping and HTTP error handling
