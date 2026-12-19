# michaelcgood/homebrew-tap

Homebrew formulae for [Raivana](https://github.com/michaelcgood/raivana), which finds and blocks lethal-trifecta tool calls in AI agents and MCP servers.

## Install

```bash
brew trust --formula michaelcgood/tap/raivana
brew install michaelcgood/tap/raivana
```

Homebrew 7 loads formulae from a third-party tap only after you trust them; the first line does that for this one formula.

Tested on Apple Silicon macOS and Linux. Homebrew no longer builds bottles for Intel macOS, so there `pydantic` and its Rust toolchain build from source, which takes a long time. On an Intel Mac, `uv tool install raivana` or `pipx install raivana` is faster.

Then:

```bash
raivana scan
```

## Formulae

| Formula | Description |
| --- | --- |
| `raivana` | CLI: `raivana scan`, `raivana hook export`, `raivana hook sync`, `raivana serve-authzen` and the rest. Uses Homebrew's `pydantic` and `python@3.14`. |

The formula is bumped automatically when a new version is on PyPI: see `.github/workflows/bump.yml`.
