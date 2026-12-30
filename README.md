# id_vdocs

`vdocs` answers Rust API questions from the docs of exactly the crate versions
in a project's `Cargo.lock`, offline. It reads each locked crate's source from
`$CARGO_HOME/registry/src` (what `cargo fetch` or any build leaves there),
extracts the public items with their doc comments and signatures, and keeps
them per `crate@version` in `$XDG_CACHE_HOME/vdocs`, shared by every project
that locks the same version. Nothing goes over the network, at indexing or at
query time. It is the agent toolbelt's replacement for context7 on Rust
crates (Industrial/nixos-dotfiles#1066).

## Use

```sh
vdocs search tokio process Command kill_on_drop     # ranked items, under crate and version
vdocs search Schedule exponential --crate id_effect --limit 3
vdocs item Command::kill_on_drop                    # one item whole: signature, docs, examples, file:line
vdocs index                                         # index every locked crate now, and say what it took
vdocs mcp                                           # MCP server on stdio: tools search, item, index
```

`--lock PATH` points at another project's `Cargo.lock` (or its directory);
without it the nearest `Cargo.lock` at or above the working directory is used.

```
$ vdocs search tokio process Command kill_on_drop --limit 2
2 of 35 matches
tokio 1.54.1
  fn tokio::process::Command::kill_on_drop(&mut self, kill_on_drop: bool) -> &mut Command — Controls whether a `kill` operation should be invoked on a spawned child
  fn tokio::process::Command::get_kill_on_drop(&self) -> bool — Returns the boolean value that was previously set by [`Command::kill_on_drop`].
```

Paths are the ones users write: re-exports (`pub use`, globs included) and
`pub mod` chains are followed to the shortest public path
(`id_effect::Schedule`, not `id_effect::scheduling::schedule::Schedule`).
Item macros whose body is items (tokio's `cfg_rt! { … }`) are read through.

Crates with more than 6 MB of source (generated bindings such as `windows`,
`windows-sys`, `linux-raw-sys`) are left out unless a question names them with
`--crate` (MCP: `crate`); they are then indexed into a file of their own.

### MCP

```json
{"mcpServers": {"vdocs": {"command": "vdocs", "args": ["mcp"]}}}
```

| Tool | Arguments | Answer |
|------|-----------|--------|
| `search` | `query`, `crate?`, `limit?` (8), `lock?` | Hits grouped by `crate version`: full path + signature, first doc line |
| `item` | `path` (or its tail), `crate?`, `lock?` | `crate version · kind path · file:line`, signature, full docs, member names |
| `index` | `lock?` | Crates indexed / cached / without source / bulk, items, size, time |

The docs are loaded on the first call and kept for the session.

### Environment

| Variable | Default | What |
|----------|---------|------|
| `CARGO_HOME` | `~/.cargo` | where `registry/src` holds crate sources |
| `VDOCS_CACHE` | `$XDG_CACHE_HOME/vdocs`, else `~/.cache/vdocs` | the per-crate@version store |

With Nix: `nix run github:Industrial/id_vdocs`. With cargo: `cargo install id_vdocs`.

## Development

```sh
devenv shell -- check       # fmt, clippy -D warnings, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov check against coverage.toml
devenv test                 # check and check-nix: the CI gate
```

| Path | What |
|------|------|
| `src/lock.vlt` | Pure: Cargo.lock to the registry packages |
| `src/extract.vlt` | Pure: one source file to public items, docs, signatures, re-exports (syn, prettyplease) |
| `src/public.vlt` | Pure: each item's shortest public path |
| `src/store.vlt` | Pure: the per crate@version store file |
| `src/rank.vlt` | Pure: ranking and rendering `search` and `item` |
| `src/answer.vlt` | Pure: the answers over one lock's docs |
| `src/mcp.vlt` | Pure: the MCP wire |
| `src/cli.vlt` | Pure: the command line |
| `src/ports.vlt` | The capabilities: stdout, stderr, exit, files, stdin, clock |
| `src/app.vlt` | The program over the capabilities, tested on in-memory ones |
| `src/live.vlt` | The real capabilities and the entry point |

## License

MIT
