# Unstable Callback Plugins

Unstable Callback plugins are plugins which respond to the host by receiving envelopes by calling a callback; therefore the plugins cannot have any backpressure, especially since the plugin host is a fire-and-forget style for now.

## Manifest

The manifest structure of the plugin is as follows:

| Key          | Type            | Default      | Required? | Description                                                                                                                      |
| ------------ | --------------- | ------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------- |
| name         | String          | None         | Yes       | The canonical name used internally by devs etc. This must not overlap.                                                           |
| is_c         | boolean         | true         | Yes       | Lets Rust decide if it should use C-compatible structs and calling conventions or use unstable but probably faster rust structs. |
| rust_ver     | String(x.x.x)   | None         | No        | If it uses rust structs, it must have the same rust compiler version to ensure ABI interoperability.                             |
| display_name | String          | same as name | No        | The name displayed in the editor. Usually a user-friendly name.                                                                  |
| src          | Path            | None         | Yes       | The relative path from the manifest parent directory. Parser will not account for any expansions at this point.                  |
| requirements | List of Strings | None         | No        | Dependencies that must be installed to run. Use canonical names here.                                                            |
| prepare      | List of Strings | None         | No        | Dependencies that require other plugins to be initialized before it can operate.                                                 |
| features     | List of Strings | None         | No        | Features that the plugin will use. The plugin may be killed if it does not declare its capabilities properly.                    |
