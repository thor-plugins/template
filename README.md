# THOR Plugin Template

## Description

This repository contains a template for creating THOR plugins.

The template includes a basic structure for a plugin, as well as GitHub actions for validation.

For more information about THOR plugins and how to write and use them, see [the plugin documentation](https://github.com/NextronSystems/thor-plugin/).

## Usage

To create a new plugin based on this template, first select `thor-plugins/template` as the template repository when creating a new repository on GitHub.

Then, make sure to adjust the following files:

- `go.mod`: Update the module name to match your plugin's name.
- `README.md`: Update the description and usage instructions for your plugin.
- `metadata.yml`: Update the metadata for your plugin, including the name, version, and description.
  Keep the `-0` in `requires_thor: v11.0.0-0`: without it, THOR pre-release builds such as `11.0.0-rc.3` refuse to load the plugin.
- `plugin.go`: Update the plugin code to implement the desired functionality.

## Local development

You can test your plugin without building a ZIP file. Copy it as an unpacked folder into the `plugins/` directory of your THOR 11 installation:

```bash
go vet .
mkdir -p /path/to/thor/plugins/my-plugin
cp *.go metadata.yml /path/to/thor/plugins/my-plugin/
```

If your plugin uses third-party modules, run `go mod vendor` and copy the `vendor` folder as well,
without `vendor/github.com/NextronSystems/thor-plugin` and `vendor/github.com/NextronSystems/jsonlog`, which THOR provides itself.

Then scan a small test folder instead of the whole system.
THOR only loads unpacked plugins if you set the `--plugin-development-mode` flag:

```bash
mkdir -p /tmp/plugintest && echo test > /tmp/plugintest/test.txt
cd /path/to/thor
./thor-linux-64 --module Filescan --path /tmp/plugintest --plugin-development-mode
```

Use the THOR binary for your system, e.g. `thor64.exe` on Windows or `thor-macosx` on macOS.

If the plugin works, the output contains a line like this:

```
Info Loaded plugin PATH: /path/to/thor/plugins/my-plugin NAME: Plugin Name VERSION: v1.0.0 AUTHOR: Plugin Author DESCRIPTION: This is a description of the plugin.
```

If the line is missing, look for an error that mentions your plugin.
THOR interprets the Go source at startup, so a plugin that passes `go vet` can still fail to load.

## Publishing

To create a new release of your plugin, create a new tag in the format `vX.Y.Z` where `X.Y.Z` is the version number.

This will trigger the GitHub actions to create a new release.
The release will contain a `plugin.zip` file that can be placed in the `plugins/` directory of your THOR installation.
