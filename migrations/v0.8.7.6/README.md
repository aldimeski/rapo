# Rapo v0.8.7.6 Migration Instructions

Upgrades Rapo from v0.8.7.5 to v0.8.7.6. Commands run in the application folder.
What the release contains is in the [change log](CHANGELOG.md).

The release has no schema change, no new option of `rapo.ini` and no new requirement: the new code and a restart are
all it takes. API clients get one new route, `rename-transfer`, with the area *Datasources: Edit*.
From a version before v0.8.7.5, first follow the [instructions of v0.8.7.5](../v0.8.7.5/README.md).

1. Wait until your Rapo controls, jobs and workflows are completed or cancel them. Stop the web server, on every host
   that has one.
    ```bash
    .venv/bin/rapo-server stop
    ```
1. Update the source in the application folder and reinstall it.
    ```bash
    git fetch --tags --force
    git checkout v0.8.7.6
    ./install.sh
    ```
1. Start the web server, on every host that has one.
    ```bash
    .venv/bin/rapo-server start
    ```
   Reload open browser tabs, so they load the new UI.

## Going back to v0.8.7.5

Check out `v0.8.7.5`, run `./install.sh` and restart the server; nothing in the database changes.
