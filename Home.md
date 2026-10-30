
<img width="1024" height="1024" alt="MAK-logo" src="https://github.com/user-attachments/assets/0a17af9a-61a2-4b09-9e30-10b9b1342c57" />



# Why It Exists

The main purpose of `MAK` is to act as a thin operational wrapper around:

- `mongosh`
- `mongodump`
- `mongoimport`
- `mongorestore`

This allows users to interact with MongoDB or Amazon DocumentDB without manually typing the full command lines every time.


## What The Tool Does

`MAK` provides a text-based interface for the following workflows:

- select a connection profile
- start or reuse an SSH tunnel when required
- select the active database
- browse collections and documents
- export a database to an `archive.gz` dump
- restore a single collection from a JSON file
- restore a full archive dump
- open an interactive `mongosh` session on the active connection and database
- execute a JS script through `mongosh`
- switch between local Mongo tools and Docker-based execution
- configure language, guided setup, automatic tool installation, and Docker image prefetch from the UI

## Implemented Features

- F1 Connection selection: choose the active connection profile and start the required SSH tunnel.
- F2 Database export: create an `archive.gz` dump of the selected database.
- F3 Database selection: switch the active database used by browsing and shell actions.
- F4 Browse data: inspect collections and documents directly from the terminal UI.
- F5 Single collection restore: import a JSON file into one collection.
- F6 Full archive restore: restore a full backup archive, including DocumentDB-compatible handling.
- F7 Mongo shell: open an interactive `mongosh` session on the selected connection.
- F8 JS script execution: run a `.js` file through `mongosh`, with optional placeholder expansion using `<input:nome_var>`.
- Execution backend switching: choose between local Mongo tools and Docker.
- Configuration helpers: language selection, guided setup, automatic install, and Docker image prefetch.


[TUI Screenshots](https://github.com/christianpadovano/Mongo-Army-Knife-/wiki/screenshots)

