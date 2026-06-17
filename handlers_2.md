# Module `notebook.base.handlers`

## Module Doc

Base Tornado handlers for the notebook server.

## Functions

### `json_errors()`

Decorate methods with this to return GitHub style JSON errors.

This should be used on any JSON API on any handler method that can raise HTTPErrors.

This will grab the latest HTTPError exception using sys.exc_info
and then:

1. Set the HTTP status code based on the HTTPError
2. Create and return a JSON body with a message field describing
   the error in a human readable form.

### `content_security_policy()`

The default Content-Security-Policy header

Can be overridden by defining Content-Security-Policy in settings['headers']

### `logged_in()`

Is a user currently logged in?

### `login_handler()`

Return the login handler for this application, if any.

### `login_available()`

May a user proceed to log in?

This returns True if login capability is available, irrespective of
whether the user is already logged in or not.

### `log()`

use the IPython log by default, falling back on tornado's logger

### `jinja_template_vars()`

User-supplied values to supply to jinja templates.

### `version_hash()`

The version hash to use for cache hints for static files

### `allow_origin()`

Normal Access-Control-Allow-Origin

### `allow_origin_pat()`

Regular expression version of allow_origin

### `allow_credentials()`

Whether to set Access-Control-Allow-Credentials

### `set_default_headers()`

Add CORS headers, if defined

### `get_template()`

Return the jinja template object for a given name

### `get_json_body()`

Return the body of the request as JSON data.

### `write_error()`

render custom error pages

### `check_origin()`

Check Origin for cross-site API requests.

Copied from WebSocket with changes:

- allow unspecified host/origin (e.g. scripts)

### `validate_absolute_path()`

Validate and return the absolute path.

Requires tornado 3.1

Adding to tornado's own handling, forbids the serving of hidden files.

### `get_absolute_path()`

locate a file to serve on our static file search path

### `validate_absolute_path()`

check if the file should be served (raises 404, 403, etc.)

### `redirect_to_files()`

make redirect logic a reusable static method

so it can be called from other handlers.

## Classes

### `AuthenticatedHandler`

A RequestHandler with an authenticated user.

### `IPythonHandler`

IPython-specific extensions to authenticated handling

Mostly property shortcuts to IPython-specific settings.

### `APIHandler`

Base class for API handlers

### `Template404`

Render our 404 template

### `AuthenticatedFileHandler`

static files should only be accessible when logged in

### `FileFindHandler`

subclass of StaticFileHandler for serving files from a search path

### `TrailingSlashHandler`

Simple redirect handler that strips trailing slashes

This should be the first, highest priority handler.

### `FilesRedirectHandler`

Handler for redirecting relative URLs to the /files/ handler
