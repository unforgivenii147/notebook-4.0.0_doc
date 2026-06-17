# Module `notebook.notebookapp`

## Module Doc

A tornado based IPython notebook server.

## Functions

### `random_ports()`

Generate a list of n random ports near the given port.

The first 5 ports will be sequential, and the remaining n-5 will be
randomly selected in the range [port-2*n, port+2*n].

### `load_handlers()`

Load the (URL pattern, handler) tuples for each component.

### `list_running_servers()`

Iterate over the server info files of running notebook servers.

Given a profile name, find nbserver-* files in the security directory of
that profile, and yield dicts of their information, each one pertaining to
a currently running notebook server instance.

### `init_handlers()`

Load the (URL pattern, handler) tuples for each component.

### `_log_datefmt_default()`

Exclude date from default date format

### `_log_format_default()`

override default log format to include time

### `_ip_default()`

Return localhost if available, 127.0.0.1 otherwise.

On some (horribly broken) systems, localhost cannot be bound.

### `_write_cookie_secret_file()`

write my secret to my secret_file

### `_enable_mathjax_changed()`

set mathjax url to empty if mathjax is disabled

### `static_file_path()`

return extra paths + the default location

### `template_file_path()`

return extra paths + the default locations

### `nbextensions_path()`

The path to look for Javascript notebook extensions

### `_pylab_changed()`

when --pylab is specified, display a warning and exit

### `_notebook_dir_changed()`

Do a bit of validation of the notebook dir.

### `init_webapp()`

initialize tornado webapp and httpserver

### `_handle_sigint()`

SIGINT handler spawns confirmation dialog

### `_restore_sigint_handler()`

callback for restoring original SIGINT handler

### `_confirm_exit()`

confirm shutdown on ^C

A second ^C, or answering 'y' within 5s will cause shutdown,
otherwise original SIGINT handler will be restored.

This doesn't work on Windows.

### `init_components()`

Check the components submodule, and warn if it's unclean

### `init_server_extensions()`

Load any extensions specified by config.

Import the module, then call the load_jupyter_server_extension function,
if one exists.

The extension API is experimental, and may change in future releases.

### `cleanup_kernels()`

Shutdown all kernels.

The kernels will shutdown themselves when this process no longer exists,
but explicit shutdown allows the KernelManagers to cleanup the connection files.

### `notebook_info()`

Return the current working directory and the server url information

### `server_info()`

Return a JSONable dict of information about this server.

### `write_server_info_file()`

Write the result of server_info() to the JSON file info_file.

### `remove_server_info_file()`

Remove the nbserver-<pid>.json file created for this server.

Ignores the error raised when the file has already been removed.

### `start()`

Start the IPython Notebook server app, after initialization

This method takes no arguments so all configuration and initialization
must be done prior to calling this method.
