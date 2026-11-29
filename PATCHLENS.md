# PatchLens fork of Ghidriff

This repository is a fork of [clearbluejar/ghidriff](https://github.com/clearbluejar/ghidriff)
maintained for [PatchLens](https://github.com/Jorgesu040/PatchLens). Ghidriff is
Copyright (C) clearbluejar and its contributors and is distributed under the
GNU General Public License v3.0 (see `LICENSE`). This fork keeps that license;
all modifications are also GPL-3.0.

Base: upstream commit `4f5d895fcbb1eacd65efd81145922c15bb7e741d` (version 1.0.0).
Branch `patchlens-fixes`, tag `v1.0.0-patchlens`, version `1.0.0+patchlens`.

## Modifications

| Date | Files | Change |
|---|---|---|
| 2026-10-25 | `simple_diff.py`, `structural_graph_diff.py` | Export match types as lists so the common engine does not count characters as matching methods. |
| 2026-10-25 | `ghidra_diff_engine.py` | Refresh the symbol cache when pseudocode is requested after metadata was cached; keep the union of options and lock concurrent lookups of the same symbol. |
| 2026-10-25 | `structural_graph_diff.py` | Remove the second candidate fill that duplicated added/deleted functions. |
| 2026-11-17 | `simple_diff.py`, `structural_graph_diff.py` | Keep (old, new) order in the reverse pass. |

Each change is a separate commit on `patchlens-fixes`. They were prepared and
checked against PatchLens regression tests and real outputs; they are not an
official upstream release.

Install: `pip install "ghidriff @ git+https://github.com/Jorgesu040/ghidriff@v1.0.0-patchlens"`
