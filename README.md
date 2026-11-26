# VICTORY-9070XT

An experimental AMD RDNA 3 / RDNA 4 performance and compatibility cross-fork of [VIctory](https://github.com/Marvisak/VIctory), running Xbox Series titles natively on Windows from user-supplied files.

**This repository contains no game files, code, or assets.** You need your own dump of the title. It is not affiliated with or endorsed by the game's developer or publisher.

## Provenance (where each piece came from)

This repository (`main` / `perf/amd-crossfork`) starts from **`DoubleGhosty/cool_fox`** (`f4b48ad`) and integrates fixes across several community forks and PRs:

- **Upstream foundation — [Marvisak/VIctory](https://github.com/Marvisak/VIctory) & [fxceless/victory-fork](https://github.com/fxceless/victory-fork)**
  - Title PE loader, Xbox system HLE modules, Direct3D 12 host back end, shader translator, and offline tooling (`shaders`, `translate`, `replay`).
- **Base cross-fork — [avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX) & `DoubleGhosty/cool_fox` (`e05d463`..`f4b48ad`)**
  - Thin command lists (`VICTORY_THIN`), async submission & multi-threaded prep (`VICTORY_ASYNC_SUBMIT`, `VICTORY_JOIN_PARTS`), shader write-guard relay/landing (`VICTORY_RELAY`, `VICTORY_LAND`), GPU card-steps buffer fills (`VICTORY_CARD_STEPS`), copy-queue texture uploads (`VICTORY_UPLOAD_AHEAD`), two-plane compose & Series S `RetailPlane` 72-byte stride fix, 32 GB RAM residency guards, `WaitOnAddress` fence wakes, and `texback` ocean/UAV texture readback.
- **Ports from `avatarmanz/VIctory-7900XTX` (`5ea9d3f`..`fc75e97`)**
  - **PR #55** (`5ea9d3f`, *tightfall*): RDNA 4 buffer record-count publishing for dynamic descriptors and cached list views while preserving `cool_fox` descriptor-table bindings.
  - **PR #60** (`cfffad9`, *Amine El Mahouti*): Skip pipelines recorded in `warm-bad.txt` at runtime (`VICTORY_WARM_BAD=0` disables) so driver compiler crashes (e.g. `amdxc64.dll` on RX 9070 XT) drop only those draws instead of crashing the session.
  - **PR #206** (partial, `e8f1c20`, `ef9c09f`, *kripotker*): Hash-keyed placed view shape index and 5 s idle texture eviction under PC memory pressure (`residency::refresh`).
  - **PR #265** (`bb13734`) & **Frame meter** (`feefdee`, *Ammar Zubair*): Heap lifetime isolation in `descriptor/host.rs` and 5 s per-frame timing breakdown (median, p95, p99, longest, over 50/100 ms).
  - **Descriptor, shader, format & memory fixes**: `R9G9B9E5` alias cast & `VICTORY_PLACED_FORWARD`/`VICTORY_CARD_GATHER` (`1d84c8b`, `92dec43`, *Diogo Sousa*), write-watch coverage index for large submissions (`dd3b606`, *Lkxex*), DirectStorage `Size` & worker-count fix (`a68ab1e`, *Key*; `2c77589`), minimum LOD on unbacked mips (`0e9ca04`, *BradRoland*), `ForceEarlyDepthStencil` from `DB_SHADER_CONTROL` (`a270197`, *SpaghettiMaster545*), 1M remapped-range cap & `VICTORY_NAN_GUARD` (`30da278`, `baceef3`, *PastiiJay*), BC7 mode 4/5 channel rotation (`973e15c`, *RVZO6*), comparison sampler reduction fix (`36fe146`, *rayane-creato1r*), idle texture sweep wrap (`00e1056`, *feanorsun*), and slot-key verification on deferred texture flips (`74bf9ca`, `fc75e97`).
- **Experimental DXIL optimizer (`29452b3`, `2ffa6ac`, `74a9530`, `7e5aff8`, *Vladimir*)**
  - Bit-preserving `bitcode::opt` passes: extended algebraic/select folds and canonical `Cmp`/`FACTS`, pure LICM (pass bit `64`), pointer-root & non-aliasing local/LDS/resource forwarding/DSE (`LOADS`), and bounded read-after-read LDS / adjacent barrier elimination (`BARRIERS`).
- **DirectStorage page ownership (`3c8f5fc`, `4649148`, from `perf/amd-klbf-integrated`)**
  - Submit-time page ownership tracking in `dstorage.rs` / `xmem.rs` while keeping DirectStorage retries for destinations resolved at submit.
- **Optional RX 9070 XT & ambient switches from [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD) (`f97efba`)**
  - `VICTORY_AMD_TEXTURE_PRESSURE=1`: tighter VRAM eviction thresholds (78%/80% targets above 82%/90% budget) and gated `can_keep_shown()` descriptor reuse when texture room is low.
  - `VICTORY_AMBIENT_MAGENTA=1`: filters magenta memory garbage in `ambient.rs` sky-light estimation.
- **Other referenced forks & contributors**: [DexNom/VIctory](https://github.com/DexNom/VIctory), [FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY), [myokex/victory-amd](https://github.com/myokex/victory-amd), Geckomacabre, cxy0072019-sketch, and [XCL](https://github.com/ivall/xcl) (behavioural reference only; no XCL code is included).

## Building & configuring

Requirements: Windows 10/11 x64, AVX2 CPU, D3D12 GPU with Shader Model 6.6 and Mesh Shaders, pinned Rust toolchain (`rust-toolchain.toml`), and MSVC C++ build tools with Windows SDK.

```powershell
git clone https://github.com/juice808/VICTORY-9070XT
cd VICTORY-9070XT
copy victory.example.toml victory.toml   # set game_dir, cache_dir, data_dir OUTSIDE this folder
cargo build --locked --profile diag -p victory --features diagnostics
# or release build (used by Play-VIctory.cmd):
cargo build --locked --release -p victory
```

Keep `game_dir`, `cache_dir`, and `data_dir` outside the repository (`cargo xtask policy` enforces Rule #1 so no game data enters git).

## Pre-warming shaders & PSOs

Before the first run (or after driver / translator updates):

```powershell
# Translate all shaders into the shader cache:
.\target\diag\victory.exe shaders "D:\Path\To\Game\shaders.rpf"

# Pre-compile host pipelines from known/early pipeline books (records crashes into warm-bad.txt):
.\target\diag\victory.exe warm --used
```

To pre-warm using the release binary instead, substitute `.\target\release\victory.exe`.

## Running

### Series X (recommended launcher, `scripts\play.ps1`)

`scripts\play.ps1` uses `Series X` by default (from `victory.exe run`), preserves `VICTORY_CONFIG`, `VICTORY_GAME_DIR`, `VICTORY_CACHE_DIR`, and `VICTORY_DATA_DIR`, and applies the fork's tuned flags (`VICTORY_THIN=1`, `VICTORY_JOIN_PARTS=8`, `VICTORY_UPLOAD_AHEAD=1`, `VICTORY_AMBIENT=0.8`, `VICTORY_SKIP_PIPELINES=none`, `VICTORY_D3D12_DRED=light`):

```powershell
# If PowerShell script execution is disabled in your session:
Set-ExecutionPolicy -Scope Process Bypass

# Series X (standard ambient fallback):
.\scripts\play.ps1 -Exe "D:\Path\To\Game\game_scarlett_master.exe"

# Series X + Ray Tracing (sets VICTORY_BVH_BUILDER=1; disables ambient fallback when builder runs):
.\scripts\play.ps1 -Exe "D:\Path\To\Game\game_scarlett_master.exe" -RayTracing

# Optional RX 9070 XT switches or release binary:
.\scripts\play.ps1 -Exe "D:\Path\To\Game\game_scarlett_master.exe" -RayTracing -Build release -More @{
    VICTORY_AMD_TEXTURE_PRESSURE = '1'
    VICTORY_AMBIENT_MAGENTA = '1'
}
```

Pass `-Safe` to omit `VICTORY_THIN`, `VICTORY_JOIN_PARTS`, and `VICTORY_UPLOAD_AHEAD` when debugging. Run from a normal (non-administrator) PowerShell window so the GPU driver shares the user shader cache.

### Series S portable launcher (`Play-VIctory.cmd`)

`Play-VIctory.cmd` targets `--console series-s`, uses `target\release\victory.exe` (or `victory-3d-rtx-pareto-residency.exe` if present), defaults `VICTORY_CACHE_DIR` to `%LOCALAPPDATA%\VIctory\cache-pareto`, and enables `VICTORY_AMBIENT_AIR=1.5`:

```powershell
$env:VICTORY_GAME_DIR = 'D:\Path\To\Game'
.\Play-VIctory.cmd pareto-residency
```

## Documentation

- [docs/README-fxceless.md](docs/README-fxceless.md): upstream CLI commands and debugging flags.
- [docs/findings.md](docs/findings.md): measurements and architectural notes from the AMD fork.
- [docs/replay.md](docs/replay.md): frame capture and replay (`diagnostics` builds).
- [docs/fork-ray-tracing.md](docs/fork-ray-tracing.md): ray-tracing builder notes.

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE) and [docs/asset-policy.md](docs/asset-policy.md).
