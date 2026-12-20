# Custom weapon tools

Research and diagnostic tools for the OpenRAC custom weapon framework
([glawks/openrac-custom-weapons-prototype](https://github.com/glawks/openrac-custom-weapons-prototype)),
moved out of that repository so it builds the framework mod only.

| Path | What it is |
|---|---|
| `probes/id-probe/` | The borrowed-id probe (stage 1): a read-only OpenRAC mod for Ratchet & Clank: Going Commando (NTSC-U v1.01, PAL, NTSC-U v2.00). It logs what the candidate spare item ids hold on each level and anything in play that touches them. It changes nothing in the game. Results: the framework's docs/04-probe-results.md. |
| `tools/id-scan/` | The source scans behind Phase 1 (run against an rac2-decomp checkout). Method and results: the framework's docs/01-borrowed-id-safety.md. |
| `src/backend/rac2/discs.hpp` | A copy of the framework's per-disc address table, which the probe reads. |

## Building the probe

Needs Python 3, CMake 3.20+ and a C++17 compiler (Visual Studio 2019+ on Windows).

    ./build.sh        (Linux, macOS)
    build.cmd         (Windows)

Both fetch the OpenRAC mod SDK that `sdk.lock` pins into `.sdk/` and write
`dist/openrac-weapons-id-probe-<version>-<platform>.zip`. In the OpenRAC launcher: Mods, Add a mod.

## Licence

This repository is GPL-3.0 (LICENSE). The probe and the scans were first published under MIT in
the framework repository, and the probe's manifest still says MIT; that grant still covers them.
