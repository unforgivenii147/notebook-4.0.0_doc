# Module `notebook.services.kernels.handlers`

## Module Doc

Tornado handlers for kernels.

Preliminary documentation at https://github.com/ipython/ipython/wiki/IPEP-16%3A-Notebook-multi-directory-dashboard-and-URL-mapping#kernels-api

## Functions

### `request_kernel_info()`

send a request for kernel_info

### `_handle_kernel_info_reply()`

process the kernel_info_reply

enabling msg spec adaptation, if necessary

### `_finish_kernel_info()`

Finish handling kernel_info reply

Set up protocol adaptation, if needed,
and signal that connection can continue.

### `give_up()`

Don't wait forever for the kernel to reply
