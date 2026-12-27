# nexus-vt

Headless terminal emulator for Nexus clients, wrapping `libghostty-vt` `vt-1.0.2`.
It feeds VT bytes into Ghostty's terminal core and extracts snapshots, selection,
search and input encoding. It has no transport, PTY ownership, Rune, or OpenCode
dependencies.

`build.rs` resolves the static library from `GHOSTTY_VT_LIB`, the machine cache,
or a pinned download. macOS and iOS download the official XCFramework; Linux and
wasm download a Nexus prebuilt, with a pinned Zig 0.17 build as the fallback. Android
(`aarch64-linux-android`) is built with Zig and needs `ANDROID_NDK_HOME`.
See the [Nexus development docs](https://github.com/nottherealsanta/nexus/blob/main/docs/development.md#libghostty-vt-nexus-vt)
for the full lookup order and cache locations.

```sh
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

`GHOSTTY_VT_LIB=/path/to/libghostty-vt.a` makes a build fully offline.

Ported from opencode-rune `crates/terminal` (MIT) and Ghostty's `libghostty-vt`
(MIT). See [NOTICE](NOTICE) for both licences.

## Part of Nexus

This crate is a component composed by
[Nexus Prime](https://github.com/nottherealsanta/nexus), which includes it as a
submodule and wires it into the TUI, Rune and NSH clients. It builds and tests
standalone with the commands above.
