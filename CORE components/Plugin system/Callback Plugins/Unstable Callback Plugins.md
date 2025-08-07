# Unstable Callback Plugins

Unstable Callback plugins are plugins which respond to the host by receiving envelopes by calling a callback; therefore the plugins cannot have any backpressure, especially since the plugin host is a fire-and-forget style for now.

## Manifest

The manifest structure of the plugin is as follows:

| Key          | Type            | Default      | Required? | Description                                                                                                     |
| ------------ | --------------- | ------------ | --------- | --------------------------------------------------------------------------------------------------------------- |
| name         | String          | None         | Yes       | The canonical name used internally by devs etc. This must not overlap.                                          |
| display_name | String          | same as name | No        | The name displayed in the editor. Usually a user-friendly name.                                                 |
| src          | Path            | None         | Yes       | The relative path from the manifest parent directory. Parser will not account for any expansions at this point. |
| requirements | List of Strings | None         | No        | Dependencies that must be installed to run. Use canonical names here.                                           |
| prepare      | List of Strings | None         | No        | Dependencies that require other plugins to be initialized before it can operate.                                |
| features     |                 |              |           |                                                                                                                 |
