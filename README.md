# noise-rust

A small Rust workspace for noise generation and related experiments.

This repository was formed by merging the former `void-n-cluster` and
`simplex-noise-rust` projects. The `simplex-isosurface-test` crate now lives as
its own workspace package.

## Packages

| Package | Path | Description |
| --- | --- | --- |
| `void-n-cluster` | `packages/void-n-cluster` | Blue-noise generation using the void-and-cluster algorithm. Includes a `blue-noise-cli` example. |
| `simplex_noise` | `packages/simplex-noise-rust` | Simplex noise implementation with a noise-image example. |
| `simplex-isosurface-test` | `packages/simplex-isosurface-test` | Marching-cubes/isosurface extraction test driven by simplex noise. |

The individual package READMEs are preserved alongside their crates.

## Workspace

The repository is a Cargo workspace:

```text
Cargo.toml
packages/
├── simplex-isosurface-test/
├── simplex-noise-rust/
└── void-n-cluster/
```

Common commands:

```sh
cargo build --workspace
cargo test --workspace
cargo run -p simplex-isosurface-test
```

The `blue-noise-cli` example has its own manifest inside
`packages/void-n-cluster/examples/blue-noise-cli/`.

## History

- Formerly `void-n-cluster`
- `simplex-noise-rust` history was merged into this repository
- `simplex-isosurface-test` was split out into its own package
- The repository/project name is now `noise-rust`
