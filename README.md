# cod-qol-linux

Quality-of-life tweaks for Call of Duty on Linux: FOV, FPS cap, visual overrides, and console unlocking via [pika](https://github.com/delfianto/pika).

## Requirements

- A supported game running under Wine or Proton
- [pika](https://github.com/delfianto/pika) (or [this fork](https://github.com/reqlay/pika) for Black Ops III without T7 Patch) on `PATH`
- `bash`, `jq`, and `flock`
- GNU binutils and `gawk` (for Black Ops III FOV scaling)

## Supported games

| Game | Executables | Status |
|---|---|---|
| Call of Duty 4 | `iw3sp.exe`, `iw3mp.exe` | Experimental |
| World at War | `CoDWaW.exe`, `CoDWaWmp.exe` | Verified |
| Modern Warfare 2 (2009) | `iw4sp.exe`, `iw4mp.exe` | Verified |
| Black Ops | `BlackOps.exe`, `BlackOpsMP.exe` | Verified |
| Modern Warfare 3 (2011) | `iw5sp.exe`, `iw5mp.exe` | Verified |
| Black Ops II | `t6sp.exe`, `t6mp.exe`, `t6zm.exe` | Experimental |
| Ghosts | `iw6sp64_ship.exe`, `iw6mp64_ship.exe` | Verified |
| Advanced Warfare | `s1_sp64_ship.exe`, `s1_mp64_ship.exe` | Verified (Campaign, MP) |
| Black Ops III | `BlackOps3.exe` | Verified (Zombies) |

## Usage

Keep `debug.sh` (used by `--debug`) and `bo3-fov.s` (used for Black Ops III FOV scaling) next to `cod-qol.sh`.

### Steam launch options (wrapper mode)

```sh
/path/to/cod-qol.sh --fov 80 --fov-auto 120 --fps 250 -- %command%
```

### Standalone (attach to a running game)

```sh
/path/to/cod-qol.sh --fov 90 --fov-scale 1.2 --fps 125
```

### Flags

| Flag | Values | Controls |
|---|---|---|
| `--fov` | `1`–`180` | Base `cg_fov` (hip-fire FOV) |
| `--fov-auto` | `60`–`120` | Target horizontal FOV at 16:9 (adjusts `cg_fovScale`) |
| `--fov-scale` | `0.2`–`2` | `cg_fovScale` (takes precedence over `--fov-auto`) |
| `--fps` | `0`–`1000` | `com_maxfps` |
| `--lodbias` | `-1000`–`0` | `r_lodBiasRigid` and `r_lodBiasSkinned` |
| `--lodbias-model` | `0`–`10` | `r_modelLodBias` (Black Ops III only) |
| `--dof` | `0` or `1` | `r_dof_enable` |
| `--fog` | `0` or `1` | `r_fog` |
| `--console` | — | Unlock the stock console (see Console) |
| `--trust-addresses` | — | Use cached addresses without re-verifying |
| `--address-file` | path | Address cache path (default: `~/.cache/cod-qol/addresses.conf`) |
| `--debug` | — | Write verbose log to `$XDG_RUNTIME_DIR` (opens a terminal in wrapper mode) |

`--fov-auto` approximates the Affected ADS behavior of newer titles by scaling `cg_fovScale` to hit a target horizontal FOV at 16:9, following in-game `cg_fov` changes unless `--fov` locks the base value.

### Settings file

Per-game defaults can be stored in `~/.config/cod-qol/settings.conf` under a section named after the game executable. Keys match flag names without `--`, and command-line flags override the file:

```ini
[BlackOps3.exe]
fov-auto = 105
console = 1

[iw5mp.exe]
fov = 100
fps = 300
```

`--trust-addresses`, `--address-file`, and `--debug` are CLI-only.

## Console

Console patches modify fixed executable addresses and abort without writing if the expected bytes don't match (for example after a game update).

- **Unlocked with `--console`:** Black Ops (Campaign, Zombies), Black Ops III
- **Patched automatically (no `--console` needed):** World at War (Multiplayer), Black Ops (Multiplayer), Modern Warfare 3 (Multiplayer) — enables typing commands without a leading `/` (plus the console toggle on Black Ops MP and MW3 MP)
- **Not patched:** Call of Duty 4, World at War (Campaign), Modern Warfare 2, Modern Warfare 3 (Campaign), Black Ops II, Ghosts, Advanced Warfare

## Black Ops III

Supported Steam build: [24784313](https://steamdb.info/patchnotes/24784313/).

- `--fov` takes `60`–`120` and writes the in-game slider directly.
- `--lodbias` applies to `r_lodBiasRigid` only; `--lodbias-model` is specific to Black Ops III.
- `--fps` and `--trust-addresses` are ignored.

Because the console, ADS depth of field, and FOV scaling patch game code, the script disables Arxan's integrity checks first unless [T7 Patch](https://github.com/Scroptss/T7Patch) is loaded. Running without T7 Patch requires a pika build with `patch-batch`, `restore-batch`, and `--suspend`, which [this fork](https://github.com/reqlay/pika) provides; everything else works with upstream pika.

## License

MIT. See [LICENSE](LICENSE).
