# noctalia-dux-icons

A native Luau plugin for [Noctalia](https://noctalia.dev) to configure, preview, and regenerate [Dux Icons](https://github.com/duxlabs-dev/dux-icons) with automatic Material palette synchronization.

The plugin lives in [`dux-icons/`](dux-icons/) using the exact layout required by [`noctalia-dev/community-plugins`](https://github.com/noctalia-dev/community-plugins) so it can be installed directly as a Noctalia plugin source or submitted upstream via Pull Request.

## Install from this repository

Add this repository as a Noctalia plugin source and enable the plugin:

```sh
noctalia msg plugins source add dux-icons git https://github.com/binido/noctalia-dux-icons
noctalia msg plugins enable binido/dux-icons
```

For local development:

```sh
noctalia msg plugins source add dux-icons-dev path ~/Projects/noctalia-dux-icons
noctalia msg plugins enable binido/dux-icons
```

## Documentation

See [`dux-icons/README.md`](dux-icons/README.md) for requirements, usage, settings, IPC events, and full filesystem/process transparency notes.

## Validation

Run Noctalia's built-in plugin linter from the repository root:

```sh
noctalia plugins lint .
```
