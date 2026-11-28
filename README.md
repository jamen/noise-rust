# noise-rust

A small Rust workspace for noise generation and related experiments.

This repository was formed by merging the former `void-n-cluster` and
`simplex-noise-rust` projects. The former `simplex-isosurface-test` now lives as
the `simplex-isosurface` package.

## Packages

| Package | Path | Description |
| --- | --- | --- |
| `void-n-cluster` | `packages/void-n-cluster` | Blue-noise generation using the void-and-cluster algorithm. Includes a `blue-noise-cli` example. |
| `simplex_noise` | `packages/simplex-noise` | Simplex noise implementation with a noise-image example. |
| `simplex-isosurface` | `packages/simplex-isosurface` | Marching-cubes/isosurface extraction test driven by simplex noise. |

The existing package READMEs are preserved alongside their crates.

## Workspace

The repository is a Cargo workspace:

```text
Cargo.toml
packages/
├── simplex-isosurface/
├── simplex-noise/
└── void-n-cluster/
```

Common commands:

```sh
cargo build --workspace
cargo test --workspace
cargo run -p simplex-isosurface
```

The `blue-noise-cli` example has its own manifest inside
`packages/void-n-cluster/examples/blue-noise-cli/`.

## History

- Formerly `void-n-cluster`
- `simplex-noise-rust` history was merged into this repository
- `simplex-isosurface-test` was split out and renamed `simplex-isosurface`
- The repository/project name is now `noise-rust`
