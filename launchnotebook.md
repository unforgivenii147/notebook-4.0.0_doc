# Module `notebook.tests.launchnotebook`

## Module Doc

Base class for notebook tests.

## Functions

### `wait_until_alive()`

Wait for the server to be alive

### `wait_until_dead()`

Wait for the server process to terminate after shutdown

## Classes

### `NotebookTestBase`

A base class for tests that need a running notebook.

This create some empty config and runtime directories
and then starts the notebook server with them.
