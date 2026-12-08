# Installation

## Requirements

- Android 8.0 or newer.
- To sync projects: a Nextcloud server with the **Cospend** app, or an **IHateMoney** server. Local projects need no server.

## F-Droid

ErdibanApp has been submitted to [F-Droid](https://f-droid.org). Once it is published, search for "ErdibanApp" in the F-Droid app. Updates are installed from F-Droid like any other app.

## Build it yourself

See [[Building from source]].

## Coming from MoneyBuster

ErdibanApp is a separate app (different application ID), so it can be installed next to MoneyBuster. Your MoneyBuster data is not copied automatically:

- **Synced projects** (Cospend / IHateMoney): add them again in ErdibanApp; all the data comes from the server.
- **Local projects**: export them from MoneyBuster (*Export project*, CSV) and import the file in ErdibanApp (*Add project → Import from CSV file*), or recreate them.

## Switching between builds

Builds signed with different keys (F-Droid vs. self-built) cannot be installed over each other. Uninstalling removes the local data, so make sure your projects are synced or exported first.
