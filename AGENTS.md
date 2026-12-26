# AGENTS.md (zmk-config)

## What this repo is
- ZMK user-config repo for firmware builds (not an app with in-repo build/test scripts).
- Current target (see `build.yaml`): split Corne on `nice_nano_v2` with `nice_view_adapter nice_view` (`corne_left` / `corne_right`).

## Key files
- `build.yaml`: GitHub Actions build matrix consumed by ZMK's reusable workflow. Each `include` entry sets `board` and `shield` (shield list is space-separated, e.g. `corne_left nice_view_adapter nice_view`).
- `config/west.yml`: West manifest; pins ZMK to `zmkfirmware/zmk` revision `v0.3` and sets `self.path: config`.
- `config/corne.keymap`: keymap (devicetree). Layers/bindings live here; `display-name` is set per layer.
- `config/corne.conf`: Kconfig options (e.g. `CONFIG_ZMK_DISPLAY=y`).
- `zephyr/module.yml`: Zephyr module metadata (`board_root: .`) for adding custom boards/shields under this repo if needed.
- `boards/`: placeholder for custom shields/boards (currently empty except `.gitkeep`).

## Build / validation
- No local build, lint, or test commands are defined in this repo.
- CI builds firmware on `push`, `pull_request`, and `workflow_dispatch` via `.github/workflows/build.yml`, which delegates to `zmkfirmware/zmk/.github/workflows/build-user-config.yml@v0.3`.
- To validate changes, push a branch / open PR or run the GitHub Actions workflow manually; firmware artifacts are produced by that workflow.

## Repo-specific conventions / gotchas
- Keep ZMK version refs aligned when upgrading: `config/west.yml` (`revision:`/defaults) and the reusable workflow ref in `.github/workflows/build.yml` (both currently `v0.3`).
- Keymap/conf filenames should match the shield/base name expected by the build (`corne.keymap` / `corne.conf` for the Corne halves).
- When editing `*.keymap`, preserve valid ZMK devicetree syntax and the existing layer/behavior structure; prefer minimal diffs.
- `.zmk/` may exist locally (gitignored) as a ZMK checkout/cache; do not edit or commit it.
