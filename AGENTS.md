# codex-sdk

MoonBit SDK (`totto2727/codex-sdk/cli`) wrapping the Codex CLI with typed threads, turns, events, items, and options.

## Scope and rules

- Delegates process lifecycle and JSONL transport to `totto2727/agent-core-sdk/cli` (`specs/cli-session-lifecycle.fsl`); Codex thread turn aggregation and temporary output-schema cleanup are specified in `specs/thread-turn-lifecycle.fsl`.
- Keep provider-specific protocol decoding, serialization, and temp-file helpers in `internal_*.mbt` files; suffix internal private symbols with `_` and do not add compatibility aliases.
- Prefer typed `Lens` constructors (including `custom` for `FromJson`/`ToJson`); document any raw `Lens[Json]` next to its declaration. Use `totto2727/x/json` for config flattening.
- Preferred target is `wasm`, secondary target is `native` (`+wasm+native`). Add test-only dependencies under `for "test"` or `for "wbtest"` in `moon.pkg`.
- Keep root `README.mbt.md` physical with `README.md -> README.mbt.md`, and `src/cli/README.mbt.md` as the physical package guide. Document public symbols with `///` comments.

## Commands

Run from the repository root inside `nix develop` (or `nix develop .#ci` for Codex CLI process tests):

- `moon fmt` — Format MoonBit source and literate documentation.
- `moon check --target wasm` / `moon check --target native` — Type-check both targets.
- `moon test --target wasm` / `moon test --target native` — Run test suites on both targets.
- `moon build --target wasm` / `moon build --target native` — Build both targets.
- `moon -C /tmp check "$PWD/README.mbt.md"` — Validate the standalone root README externally.
- `moon package --list` — Confirm published package files.
