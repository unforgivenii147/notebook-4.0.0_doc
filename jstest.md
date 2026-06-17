# Module `notebook.jstest`

## Module Doc

Notebook Javascript Test Controller

This module runs one or more subprocesses which will actually run the Javascript
test suite.

## Functions

### `prepare_controllers()`

Returns two lists of TestController instances, those to run, and those
not to run.

### `do_run()`

Setup and run a test controller.

If buffer_output is True, no output is displayed, to avoid it appearing
interleaved. In this case, the caller is responsible for displaying test
output on failure.

Returns
-------
controller : TestController
  The same controller as passed in, as a convenience for using map() type
  APIs.
exitcode : int
  The exit code of the test subprocess. Non-zero indicates failure.

### `report()`

Return a string with a summary report of test-related variables.

### `run_jstestall()`

Run the entire Javascript test suite.

This function constructs TestControllers and runs them in subprocesses.

Parameters
----------

All parameters are passed as attributes of the options object.

testgroups : list of str
  Run only these sections of the test suite. If empty, run all the available
  sections.

fast : int or None
  Run the test suite in parallel, using n simultaneous processes. If None
  is passed, one process is used per CPU core. Default 1 (i.e. sequential)

inc_slow : bool
  Include slow tests. By default, these tests aren't run.

slimerjs : bool
  Use slimerjs if it's installed instead of phantomjs for casperjs tests.

url : unicode
  Address:port to use when running the JS tests.

xunit : bool
  Produce Xunit XML output. This is written to multiple foo.xunit.xml files.

extra_args : list
  Extra arguments to pass to the test subprocesses, e.g. '-v'

### `default_options()`

Get an argparse Namespace object with the default arguments, to pass to
:func:`run_iptestall`.

### `halt()`

Safely stop the thread.

### `setup()`

Create temporary directories etc.

This is only called when we know the test group will be run. Things
created here may be cleaned up by self.cleanup().

### `print_extra_info()`

Print extra information about this test run.

If we're running in parallel and showing the concise view, this is only
called if the test group fails. Otherwise, it's called before the test
group is started.

The base implementation does nothing, but it can be overridden by
subclasses.

### `cleanup_process()`

Cleanup on exit by killing any leftover processes.

### `cleanup()`

Kill process if it's still alive, and clean up temporary directories

### `__init__()`

Create new test runner.

### `wait()`

Wait for the JSController to finish

### `_init_server()`

Start the notebook server in a separate process

### `_wait_for_server()`

Wait 30 seconds for the notebook server to start

### `_failed_to_start()`

Notebook server exited prematurely

### `_load_server_info()`

Notebook server started, load connection info from JSON

### `popen_wait()`

backport of Popen.wait from Python 3

## Classes

### `TestController`

Run tests in a subprocess

### `JSController`

Run CasperJS tests
