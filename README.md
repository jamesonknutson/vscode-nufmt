# vscode-nufmt

> [!warning]
>
> This extension was developed mainly with AI assistance, including its code and documentation. Review the source before depending on it.

> [!caution]
> Force push expected.

Formats Nushell documents with your local [`nufmt`](https://github.com/nushell/nufmt). Requires the `nushell` language from [vscode-nushell-lang](https://marketplace.visualstudio.com/items?itemName=TheNuProjectContributors.vscode-nushell-lang).

This is a stopgap for [the missing formatter in vscode-nushell-lang](https://github.com/nushell/vscode-nushell-lang/issues/131), meant to be retired once upstream provides one.

## Configuration

- `nufmt.path` (default `nufmt`): `nufmt` executable, an absolute path or a bare name resolved through `PATH`.
- `nufmt.configPath` (default empty): optional path to an `nufmt.nuon` configuration file, passed to `nufmt` with `--config`. Use an absolute path, or a path relative to the directory where `nufmt` runs. This lets files outside the workspace use a configuration, and it overrides the default lookup. When empty, `nufmt` looks for `nufmt.nuon` in the project root.
- `nufmt` runs at the project root; without `nufmt.configPath`, a `nufmt.nuon` there applies, and subdirectory configurations are ignored.

## Limitations

Whole-document formatting only; `.nuon` files are not handled.
