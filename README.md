# id_vdocs


## Use

```sh
vdocs            # hello, world
vdocs ada        # hello, ada
vdocs --version
```

With Nix: `nix run github:Industrial/id_vdocs`. With cargo: `cargo install id_vdocs`.

## Development

```sh
devenv shell -- check       # fmt, clippy -D warnings, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov check against coverage.toml
devenv test                 # check and check-nix: the CI gate
```

## License

MIT
