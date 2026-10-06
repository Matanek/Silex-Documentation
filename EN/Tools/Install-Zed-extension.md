# Install the Silex extension for Zed

The Silex extension for Zed provides syntax highlighting, diagnostics,
completion, and navigation through the server launched by `silex lsp`.

Install the published version from the Zed gallery. Manual installation from
the repository remains available to use or modify a development version.

## Prepare Silex

[Install Silex](Installation.md), then verify that its command is available:

```sh
silex --version
```

The language server is provided by Silex, separately from the extension. Its
command must be available in the user's `PATH`. Rust and Git are not required
for installation from the gallery.

If Silex was added to `PATH` while Zed was open, restart Zed so the extension
can find the command.

## Install from the Zed gallery

In Zed:

1. open the **Extensions** view with `Cmd + Shift + X` on macOS or
   `Ctrl + Shift + X` on Linux and Windows;
2. search for **Silex**, then click **Install**;
3. open an `.sx` file.

Zed selects the Silex language and automatically starts `silex lsp`.

## Manually install the development version

Install Git and [Rust with rustup](https://rust-lang.org/tools/install/), then
prepare the target used by Zed extensions:

```sh
rustup target add wasm32-wasip2
```

Clone the extension into a folder you will keep:

```sh
git clone https://github.com/Matanek/Silex-Extension-Zed.git
```

In Zed:

1. open the command palette;
2. run `zed: install dev extension`;
3. select the `Silex-Extension-Zed` folder containing `extension.toml`.

Then open an `.sx` file. Zed should select the Silex language and automatically
start `silex lsp`.

The development extension overrides the gallery version. To return to the
published version, uninstall the development extension from the **Extensions**
view, then install the gallery version.

## Complete inherited members

Inside a class method, type `self.` to find its members and accessible members
of its parents, including those from another module. Protected members remain
available from a derived class.

Inside a derived class body, start typing `over` to complete `override`. After
`override ` or `override func `, choose an inherited method: completion inserts
its signature and a body to fill in. Private methods, static methods, extension
methods, and methods already overridden are excluded.

## Update the extension

For the gallery version, use Zed's **Extensions** view.

For a manual installation, fetch the new repository version:

```sh
git -C Silex-Extension-Zed pull --ff-only
```

In Zed's command palette, then run `zed: rebuild dev extension`.

With either installation method, if only the `silex` command was updated,
`editor: restart language server` is enough.

If the server or extension compilation fails, open the log with
`zed: open log` and check `silex --version` again in a terminal.

See the [extension repository](https://github.com/Matanek/Silex-Extension-Zed)
and the official Zed instructions for
[installing a gallery extension](https://zed.dev/docs/extensions/installing-extensions)
and [installing a development extension](https://zed.dev/docs/extensions/developing-extensions#developing-an-extension-locally).

[Back to the tools](README.md) · [Install the extension for VS Code](Install-VSCode-extension.md)
