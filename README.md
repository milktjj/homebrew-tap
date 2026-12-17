# homebrew-tap

Homebrew tap for [wtui](https://github.com/milktjj/windterm-tui) — a WindTerm-like TUI SSH client.

## Install

```bash
brew tap milktjj/tap
brew install wtui
```

## Formula

- `Formula/wtui.rb` — source build using Homebrew's Rust toolchain (crate `windterm-tui`, binary `wtui`), from the `v0.1.0` release source tarball.

To update for a new release, replace `url` and `sha256` in `Formula/wtui.rb` (or run `packaging/update-formula.sh <version>` in the main repo).
