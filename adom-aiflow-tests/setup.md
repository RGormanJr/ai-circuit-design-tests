# Setup

These tests ran on a different machine from the other tools in this repo, and the KiCad 10 used
here lives on a Windows PC rather than in the Linux session. The
[Changes from `/new-tool`](#changes-from-new-tool) section lists every place this setup departs
from `.claude/commands/new-tool.md` and why.

## Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed (v2.1.339 at setup time),
  running in the Linux side of the machine (see the next item).
- **An Adom Hydrogen workspace.** Claude Code runs inside Hydrogen's WSL2 distro (Adom-Workspace)
  on a Windows PC called **HP_Flip**. Hydrogen, Adom's desktop app, sets it up. The PC's `C:`
  drive is visible from WSL at `/mnt/c`.
- **KiCad 10.0.8 on Windows**, at `C:\Program Files\KiCad\10.0` on HP_Flip. There is no KiCad
  in WSL: no `kicad-cli` on `PATH` and no `pcbnew` Python module. The other tools here used
  KiCad 10.0.4 on Linux.
- **Adom Bridge** ("ab", 2.1.211) running on HP_Flip with its **KiCad Bridge** (1.1.20). Adom
  Bridge is how anything in WSL reaches the Windows desktop. It relays verbs such as
  `kicad_status`, `shell_execute`, `send_files` and `pull_file`. The KiCad Bridge adds the
  `kicad_*` verbs, which read and edit a board open in the KiCad GUI over KiCad's IPC API.
- **An Adom account**, signed in to Hydrogen, Adom Bridge and the `adom-wiki` CLI. AI Flow is
  installed from the Adom wiki (wiki.adom.inc), and several of its steps read from or write to
  the wiki (see [Risks](#risks)).
- **A running KiCad GUI, for the live stages.** AI Flow does its planning offline (router,
  pours, DRC gate, analyses on a copy of the board), but it *lands* placement, routing, vias and
  pours on the board open in KiCad on HP_Flip, one edit at a time, through the KiCad Bridge. It
  also films those edits. The KiCad API server must be on (KiCad: **Preferences → Plugins →
  Enable KiCad API**). Offline commands (`netlist check`, `gate`, `export`, the analyses) need
  only `kicad-cli`.
- **No API key.** Claude Code is the only LLM. AI Flow's binary is deterministic and calls no
  model.

## What the tool is

[Adom AI Flow](https://wiki.adom.inc/adom/adom-aiflow) (`adom/adom-aiflow` on the Adom wiki) is
a "dynamic skill": Claude Code skills plus a CLI that Claude runs from Bash. There is no MCP
server. The package is MIT-licensed, and its Rust source is in the wiki repo, not on GitHub.

- **`adom-aiflow`** (one Rust binary, 0.2.185). It holds the steps of a board run in order
  (`flows/board.json`). It does the deterministic parts and answers every command with
  `OK`/`ERROR` plus `Hint:` lines for the AI. Every turn goes into a ledger (`run.jsonl`) and a
  manifest (`run.json`), with a clock that starts at the human's prompt. It never refuses to go
  on; `finish` is a report card, not a gate. The main commands:

  | Area | Commands |
  |---|---|
  | Run and ledger | `intake`, `start`, `plan`, `take`, `step`, `stage`, `prompt`, `exec`, `ledger`, `status`, `sessions`, `done`, `finish-guard`, `deviate` |
  | Before the board | `sourcing check`, `parts`, `part-request`, `supply-risk`, `part-check`, `evidence add` (calcs, simulation), `schematic check`, `testplan check`, `rules use/check/install`, `priorities`, `components` |
  | Board work | `place pack/check/land/verify`, `route` (its own grid router, F.Cu/B.Cu only), `unroute`, `pour`, `thermal-vias plan/land`, `outline round`, `silkscreen-*`, `models` |
  | Checks and analysis | `gate` (KiCad DRC on the plan), `netlist check` (schematic vs board, plus ERC), `measure`, `analyze current/thermal/impedance/si/dfa` (via `adom-fields`), `dfa check`, `impedance table/check`, `molecule check`, `fields inputs/fix/patch` |
  | Live landing | `land route/vias/pours/moves`, `adopt-board`, `bind-remote-board`, `verify-pours`, `capture`, `tour nets/3d` |
  | Outputs | `export` (Gerbers, drill, CPL, BOM, all read back and checked), `step-export`, `board-glb`, `project-page`, `report`, `compose`/`deliver` (the run's video) |

- **18 Claude Code skills** in `~/.claude/skills/`: `adom-aiflow` (the main one; 146 KB of
  SKILL.md) and `aiflow-intake`, `aiflow-sourcing`, `aiflow-circuit-design`, `aiflow-simulate`,
  `aiflow-schematic-to-board`, `aiflow-test-plan`, `aiflow-power-layout`, `aiflow-silkscreen`,
  `aiflow-molecule`, `aiflow-project-page`, `aiflow-measurement`, `aiflow-hands-on`,
  `aiflow-credentials`, `aiflow-live-clips`, `aiflow-process-video`, `aiflow-comparison-video`,
  `aiflow-scaffold-probe`.
- **Helper tools** linked into `~/.local/bin`: `adom-aiflow-kicad-cli-remote` (below),
  `adom-aiflow-etch`, `adom-aiflow-silkscreen`, `adom-aiflow-library-tour`, `adom-aiflow-widget`.
- **Package dependencies**, installed with it: `adom/adom-fields` (0.10.28: the current-density,
  thermal, EMC, PDN and SI solver behind `analyze` and the `fields` step), `adom/adom-lbr`
  (2.47.15, EDA library translator) and `adom/molecule-publish`.

Claude Code uses all of it: the skills tell it what to do and the binary does the checking and
bookkeeping. For JLCPCB ordering there is a separate package, `adom/adom-aiflow-jlcpcb` (0.1.18,
also installed here), with BOM/CPL rotation checks against JLCPCB's footprints. It is a
separate tool and is not what is tested here.

### How AI Flow reaches KiCad 10 from WSL

KiCad 10 is reached in three ways. Only the first two are AI Flow's own mechanisms.

1. **`kicad-cli`: through Adom Bridge, by `adom-aiflow-kicad-cli-remote`.** Every command that
   needs `kicad-cli` (`gate`, `netlist check` and its ERC, `export`, `step-export`,
   `schematic check`, `place check`) takes it from `ADOM_AIFLOW_KICAD_CLI`. If that is unset, it
   uses `kicad-cli` from `PATH`. If there is none (as here) and `KICAD_REMOTE_TARGET` is set, it
   uses the wrapper `adom-aiflow-kicad-cli-remote` (`crates/aiflow-copper/src/lib.rs`,
   `native_kicad_cli()`). The wrapper is a bash script shipped with AI Flow. It sends the board or
   schematic, its sub-sheets, `.kicad_pro`, `.kicad_dru`, both library tables and every
   `${KIPRJMOD}` library to the desktop with `send_files`. It then runs the desktop's
   `kicad-cli.exe` in `%TEMP%` with `shell_execute` and pulls the outputs back with `pull_file`.
   It finds the exe with the KiCad Bridge's `kicad_status` / `kicad_list_versions`, which report
   `C:/Program Files/KiCad/10.0/bin/kicad-cli.exe` (10.0.8) on HP_Flip.

   Inside a run, `KICAD_REMOTE_TARGET` is set automatically from the run's `--target`
   (`intake --target HP_Flip` or `start --target HP_Flip`). For standalone commands outside a run,
   set it yourself:

   ```bash
   export ADOM_AIFLOW_KICAD_CLI=adom-aiflow-kicad-cli-remote
   export KICAD_REMOTE_TARGET=HP_Flip
   export KICAD_REMOTE_THREAD=<ai thread name>   # optional; shown in the bridge's log
   ```

2. **The live board: the KiCad Bridge's IPC verbs.** Placement, routing, vias, pours, live
   DRC, zone measurement, the 3D tour and window capture go through `kicad_*` verbs
   (`kicad_move_footprint`, `kicad_route_net`, `kicad_apply_zone_plan`, `kicad_run_drc`,
   `kicad_zone_state`, ...; see `docs/bridge-boundary.md` in the package). The KiCad Bridge
   talks to the KiCad GUI on HP_Flip over KiCad's IPC API. AI Flow opens the board itself
   (`capture open`) and says never to launch pcbnew yourself. The board file must be on the
   desktop: `start --target HP_Flip --remote-board <path on HP_Flip>`.

3. **`pcbnew` Python: not called by AI Flow.** AI Flow does not run `pcbnew` scripts itself. Its
   skills (`aiflow-schematic-to-board`) tell the AI to build a board from a netlist with *KiCad's
   own Python on the desktop*. On this machine that Python can be reached two ways:
   - Through Adom Bridge: `adom-bridge --target HP_Flip shell_execute` running
     `"C:\Program Files\KiCad\10.0\bin\python.exe" script.py`.
   - Directly from WSL through Windows interop:
     `"/mnt/c/Program Files/KiCad/10.0/bin/python.exe" 'C:\...\script.py'`, which prints
     `10.0.8 3.11.5` for `import pcbnew; pcbnew.Version()`.

   The kicad-cli exe can be called the same direct way
   (`"/mnt/c/Program Files/KiCad/10.0/bin/kicad-cli.exe" version` → `10.0.8`), with Windows
   paths as arguments.

   There is also a non-package wrapper on this machine, `~/.local/bin/adom-aiflow-kicad-cli-wsl`,
   which calls `kicad-cli.exe` directly and converts paths with `wslpath -w`. An earlier Claude
   session on this machine wrote it (2026-11-22), and it is **not part of AI Flow**. AI Flow
   uses it only if `ADOM_AIFLOW_KICAD_CLI` names it, which nothing does by default. See
   [Contamination](#contamination).

## Quick option: let Claude Code install it

AI Flow was **already installed** on this machine (adom-aiflow 0.2.185, the latest release at
setup time) and was not reinstalled. The test directory was set up by Claude Code via
`/new-tool` with `https://wiki.adom.inc/adom/adom-aiflow` as the tool URL. That session read the
installed package and skills, checked how KiCad 10 is reached, and wrote down the fresh-install
steps below **without running them**. A fresh install by another session may differ in detail.

## 1. Fresh install (recorded, not run here)

In order. Each step names what it needs.

1. **KiCad 10 on the Windows PC.** The official Windows installer, default location
   `C:\Program Files\KiCad\10.0`. Needs: Windows 10/11, admin rights for the installer.
   Then turn on KiCad's API server (**Preferences → Plugins → Enable KiCad API**) for AI
   Flow's live stages.
2. **An Adom account.** Hydrogen, Adom Bridge and `adom-wiki` all sign in with it. Needs: an
   email address. (Whether the account needs a paid plan for AI Flow was not checked.)
3. **Adom Hydrogen on the Windows PC.** Its installer (an NSIS `.exe`) also installs **Adom
   Bridge** in embedded mode. Hydrogen's first-run setup then creates the WSL2 workspace. It
   installs WSL2 if needed (one reboot), imports the prebuilt `Adom-Workspace` distro, starts
   code-server, starts the Adom Bridge relay inside the workspace, injects the Adom session key
   at `/var/run/adom/api-key`, and signs in to Claude (claude.ai) for Claude Code. See the
   `hydrogen-setup-windows` skill for all 16 steps. Needs: a Windows PC that can run WSL2
   (virtualization on), admin rights for the WSL install, a few GB of disk for the distro, a
   claude.ai account for Claude Code.
4. **Adom Bridge signed in, with the KiCad Bridge.** Sign in to Adom Bridge (its tray window or
   Hydrogen's Connections panel; skill `adom-bridge-auth`). Bridges are installed with
   `adom-bridge bridge_install '{"manifestUrl": "<the bridge's wiki manifest>"}'`. On HP_Flip the
   KiCad Bridge (1.1.20) was already present from Adom Bridge's bridge cache. Check from WSL:

   ```bash
   adom-bridge targets                                   # HP_Flip: reachable, Windows, 2.1.211
   adom-bridge --target HP_Flip bridge_list '{}'         # kicad 1.1.20 running
   adom-bridge --target HP_Flip kicad_list_versions '{"reason":"..."}'   # 10.0, cli 10.0.8
   ```

   Needs: the Adom account. On Windows, Adom Bridge also shows its own approval prompt the first
   time a caller runs a gated verb such as `shell_execute` (skill `adom-bridge-permissions`).
   That prompt has to be answered at the desktop.
5. **AI Flow itself**, in the workspace:

   ```bash
   adom-wiki pkg install adom/adom-aiflow    # here: 0.2.185
   adom-aiflow --version
   ```

   It installs the binary and helper links into `~/.local/bin`, the 18 skills into
   `~/.claude/skills/`, the package into `~/project/adom_modules/adom/adom-aiflow/`, and the
   dependencies `adom-fields`, `adom-lbr` and `molecule-publish`. Needs: `adom-wiki` signed in
   to the Adom account (Hydrogen does this), and network access to wiki.adom.inc.
   To pin a version for repeatable runs, `adom-wiki pkg install adom/adom-aiflow@<version>`
   (see [Risks](#risks): releases are frequent and an auto-update hook runs `pkg update`).
6. **Nothing to register.** There is no MCP server. Claude Code finds the skills in
   `~/.claude/skills/` and the CLI on `PATH`. The kicad-cli environment variables above are
   optional inside a run.

## Files touched outside this repo

Nothing was installed outside this repo by this setup. The one change outside it is in
`~/.claude.json`: a `disabledMcpServers` list for this repo's entry, which turns off four
connectors (see [How they were turned off](#how-they-were-turned-off)). The repo root also has a
git-ignored `.claude/settings.local.json` that disables two plugins and two skills (see
[Synced plugins](#synced-plugins-and-claudeai-skills) and
[User skills](#user-skills-claudeskills-268-entries)). The fresh install in step 1 would touch:

| What | Where | Uninstall |
|---|---|---|
| AI Flow binary and helper links | `~/.local/bin/adom-aiflow`, `~/.local/bin/adom-aiflow-*` | `adom-wiki pkg uninstall adom/adom-aiflow` |
| Package | `~/project/adom_modules/adom/adom-aiflow/` (and `adom-fields`, `adom-lbr`, `molecule-publish`) | same |
| Skills | `~/.claude/skills/adom-aiflow`, `~/.claude/skills/aiflow-*` (18) | same |
| Dashboard registry | `~/.adom/aiflow/dashboards.json` | `rm` |
| Give-back setting (only if set) | `~/.adom/aiflow/giveback.json` | `rm` |
| Remote kicad-cli job folders | `%TEMP%` on HP_Flip (removed after each call) | none |
| KiCad, Hydrogen, Adom Bridge, WSL distro | Windows | Windows uninstallers; `wsl --unregister Adom-Workspace` |

Inside this repo: `adom-aiflow-tests/` only.

## 2. Verify

On a scratch copy of `analyze-1/`'s KiCad files (not in the repo):

```bash
$ export KICAD_REMOTE_TARGET=HP_Flip KICAD_REMOTE_THREAD=aiflow-testbench-setup
$ adom-aiflow-kicad-cli-remote --version
kicad-cli-remote -> HP_Flip (native KiCad via Adom Bridge)
$ adom-aiflow-kicad-cli-remote version
10.0.8

$ adom-aiflow-kicad-cli-remote pcb drc --format json --severity-all --output drc.json dual_adc_usb.kicad_pcb
# 42 s round trip. drc.json: kicad_version 10.0.8, 343 violations (all warnings),
# 0 unconnected, 0 schematic parity. Same counts as the other tools' runs on this design.

$ AIFLOW_DASHBOARD=off ADOM_AIFLOW_KICAD_CLI=adom-aiflow-kicad-cli-remote \
  adom-aiflow netlist check --sch dual_adc_usb.kicad_sch --board dual_adc_usb.kicad_pcb --ai-thread aiflow-testbench-setup
OK: schematic dual_adc_usb.kicad_sch (170 refs) vs board dual_adc_usb.kicad_pcb (174 refs): 695/695 connected pins on the same net (exported by adom-aiflow-kicad-cli-remote)
  on the board only, on no net (fiducials, logos, unplated holes; not compared): H1, H2, H3, H4
schematic check: 0 error(s), 13 warning(s)
```

KiCad 10's Python, directly from WSL:

```bash
$ "/mnt/c/Program Files/KiCad/10.0/bin/python.exe" -c "import pcbnew,sys;print(pcbnew.Version(), sys.version.split()[0])"
10.0.8 3.11.5
```

**Not verified:** the live stages (`capture open`, `land ...`, `tour ...`). They need the board
open in KiCad on HP_Flip and would take over its screen. No KiCad editor was open at setup time.

In a Claude Code session started in a run directory, `/skills` should list `adom-aiflow` and
the `aiflow-*` skills.

## Changes from `/new-tool`

`/new-tool` was written for the maintainer's Linux machine. What changed here, and why:

| `/new-tool` says | Done here | Why |
|---|---|---|
| Work from `/home/devb/projects/AI/ai-circuit-design-tests` | `~/project/ai-circuit-design-tests`, a fork (`RGormanJr/ai-circuit-design-tests`), branch `add-adom-aiflow-tests` | Different machine. The fork and branch were requested. No commit was made |
| "Do not perform any git operations" | Fork, clone and branch only | Requested explicitly for this setup |
| Tool URL is a GitHub repo | `https://wiki.adom.inc/adom/adom-aiflow` | AI Flow is published on the Adom wiki, not GitHub. Its docs were read from the installed package (`~/project/adom_modules/adom/adom-aiflow/`), the installed skills and `adom-wiki pkg info` |
| Directory `<repo-name, lowercased>-tests/` | `adom-aiflow-tests/` | Named as requested (the package slug) |
| KiCad 10 at `/home/devb/bin/kicad10` (`~/bin/kicad10-root`) | KiCad 10.0.8 on HP_Flip, `C:\Program Files\KiCad\10.0`, reached through Adom Bridge (`--target HP_Flip`) | No KiCad in WSL. See [How AI Flow reaches KiCad 10](#how-ai-flow-reaches-kicad-10-from-wsl) |
| `analysis_prompt.txt`: change only the first line to "... using \<SHORT\>." | Two edits on lines 1–2: "using Adom AI Flow (adom-aiflow)" (as `/new-tool` says), and the KiCad sentence changed to "A KiCad 10 executable is on the Windows PC HP_Flip in C:\Program Files\KiCad\10.0, reached through Adom Bridge (--target HP_Flip)." The rest is word for word | The maintainer's KiCad path does not exist here |
| `design_prompt.txt`: unchanged | Only its last line changed, to "You will find the KiCad 10 executable on the Windows PC HP_Flip in C:\Program Files\KiCad\10.0, reached through Adom Bridge (--target HP_Flip)." | Same reason. Naming `--target HP_Flip` also answers the question the global CLAUDE.md would otherwise make the run ask (two bridge machines, no primary set) |
| Install from the repo's instructions | Not reinstalled (0.2.185 already installed); fresh-install steps written down in section 1 | Requested |
| Register MCP servers; check with `claude mcp list` | Nothing to register | AI Flow has no MCP server. `claude mcp list` was run from `analyze-1/` for the contamination check |
| Point the tool at KiCad 10, not the system KiCad 9 | Nothing to point: there is no KiCad 9 here. AI Flow finds KiCad 10 through Adom Bridge | |
| Contamination: `claude mcp list`, `skillOverrides`, `~/.claude/skills/` | Also the claude.ai connectors and synced plugins, `~/.claude/CLAUDE.md`, the hooks in `~/.claude/settings.json`, and AI Flow's own outward-facing defaults | Requested |
| Run directories `analyze-1/`, `generate-1/` | Same | As in the newer tool directories |

## Vetting

AI Flow **qualifies**. It is a CLI (`adom-aiflow`) plus Claude Code skills, both of which
`/new-tool` accepts. It needs no LLM API key of its own: the binary calls no model, and Claude
Code is the LLM. It is not GUI-only, since every step is a CLI command. It is not hosted SaaS:
the binary runs locally and the source is MIT-licensed.

It is **not a plain local tool**, though, and these are real risks for a test bench:

- **It needs an Adom account.** Installing (`adom-wiki pkg install`) and updating come from the
  Adom wiki, and the bridges sign in to it. Several flow steps read from or write to the wiki
  (component pages, project page, give-backs). Without an account it cannot be installed.
- **It needs a Windows (or Mac/Linux) desktop with KiCad, plus Adom Bridge.** All of KiCad
  runs on the desktop through Adom Bridge and the KiCad Bridge. In a plain Linux shell with a
  local KiCad, `kicad-cli` would work directly, but the live stages would still need the KiCad
  Bridge. Setting it up as these tests did takes Hydrogen, WSL2, Adom Bridge and the KiCad
  Bridge, all from Adom.
- **The live stages drive the KiCad GUI and record the screen** of the desktop (one edit per
  call, filmed for the run's video). A person working on HP_Flip during a run will be
  interrupted. `adom-aiflow capture screen hands-off|ask|allowed` controls whether AI Flow may
  bring windows to the front.
- **KiCad version:** KiCad 10.0.8 is supported (it is what AI Flow's authors use). The other
  tools here used 10.0.4.

## Contamination

What a `claude` session started in `adom-aiflow-tests/analyze-1/` or `generate-1/` would have
besides AI Flow, at setup time (2026-12-08). After setup, three things were turned off for this
repo:
- the four KiCad-related connectors (see [How they were turned off](#how-they-were-turned-off))
- the `partsplan` and `boardrepo` plugins (see [Synced plugins](#synced-plugins-and-claudeai-skills))
- the two Codex routing skills (see [User skills](#user-skills-claudeskills-268-entries))

Nothing else was turned off.

### claude.ai connectors (MCP)

From `claude mcp list` in `analyze-1/`, all connected at setup time:

| Connector | What a run could use it for instead of AI Flow | Recommendation |
|---|---|---|
| **claude.ai EasyGerber** | **Designs whole boards**: `create_board`, `generate_layout` (placement and routing), `check_board_layout`, `export_board` (manufacturing ZIP), `search_parts`. It could stand in for AI Flow's whole generate run | **Turn off** for both runs |
| **claude.ai boardrepo** (and the `boardrepo@synced` plugin, `plugin:boardrepo:boardrepo`, skill `boardrepo:boardrepo`) | `import_github_board` (this fork is on GitHub), `run_checks` (KiCad ERC/DRC), `review_board`, `read_schematic`/`read_pcb`, `query_design`, BOMs, `search_boards` for reference designs | **Turn off** for both runs |
| **claude.ai PCB Parts** (pcbparts.dev) | JLCPCB/Mouser/DigiKey search and stock, `cse_get_kicad` (KiCad symbols and footprints), `board_search`/`board_get` (reference boards), `get_design_rules` | **Turn off**. AI Flow's sourcing uses `adom-parts-search`. The other tools' runs differ: some had pcbparts on, the null test had it off |
| **claude.ai partsplan** (and the `partsplan@synced` plugin, `plugin:partsplan:partsplan`, skills `partsplan:circuit-review`, `partsplan:partsplan-datasheets`) | Datasheets (`find_datasheet`, `search_datasheet`, `get_page_image`), `reference_circuits`, `check_bom`, `check_stock`. The `circuit-review` skill is a complete design-review method | **Turn off** for both runs. Datasheet reading is something the run should do with AI Flow's own steps or plain web access |
| Parallel Search (two entries) | Web search and fetch | Leave on: plain web access, which the other tools' runs also had |
| Claude Docs, Dropbox, Google Drive/Docs/Sheets/Slides, Fastmail, Spotify (connected); Gmail, Google Calendar, Microsoft 365, FlightSeatMap (need auth) | Nothing KiCad-related | Leave |

#### How they were turned off

Six servers were turned off **for this repo only**: `claude.ai EasyGerber`, `claude.ai boardrepo`,
`claude.ai PCB Parts`, `claude.ai partsplan`, `plugin:boardrepo:boardrepo` and
`plugin:partsplan:partsplan`. That is the same setting `/mcp` → Disable writes: the project's
`disabledMcpServers` list in `~/.claude.json`.

- **It is keyed by the git root, not the run directory.** An entry under
  `.../adom-aiflow-tests/analyze-1` had no effect. The working entry is under
  `/home/adom/project/ai-circuit-design-tests`, so it covers both run directories and also any
  session started anywhere in this repo.
- It was written with a small Python edit of `~/.claude.json`. A backup was made first, and the
  edit was checked with `claude mcp list` from both run directories:

  ```
  claude.ai partsplan - ⊘ Disabled for this project (re-enable via /mcp)
  claude.ai PCB Parts - ⊘ Disabled for this project (re-enable via /mcp)
  claude.ai boardrepo - ⊘ Disabled for this project (re-enable via /mcp)
  claude.ai EasyGerber - ⊘ Disabled for this project (re-enable via /mcp)
  plugin:partsplan:partsplan - ⊘ Disabled for this project (re-enable via /mcp)
  plugin:boardrepo:boardrepo - ⊘ Disabled for this project (re-enable via /mcp)
  ```

  The other connectors stay connected, and the connectors are still on in every other folder
  and in claude.ai.

**To turn them back on:** in a `claude` session in this repo, run `/mcp` and enable each one.
Or remove the `disabledMcpServers` key from the `/home/adom/project/ai-circuit-design-tests`
entry in `~/.claude.json`.

The synced plugins' **skills** (`boardrepo:boardrepo`, `partsplan:circuit-review`,
`partsplan:partsplan-datasheets`) are not affected by this setting. The plugins themselves were
turned off separately; see the next section.

An account-wide alternative: turn the connectors off in claude.ai → Settings → Connectors. That
affects every Claude session on the account until they are turned back on.

### Synced plugins and claude.ai skills

`claude plugin list` in `analyze-1/` shows four plugins synced from claude.ai, all loaded:
`partsplan@synced` (skills `circuit-review`, `partsplan-datasheets`, MCP `partsplan`),
`boardrepo@synced` (skill `boardrepo`), `ESP32@synced` (skill `esp32`) and `pdf-viewer@synced`.
The session also lists claude.ai account skills under `anthropic-skills:`. Two of them are
relevant here: `anthropic-skills:circuit-sim` (circuit simulation) and
`anthropic-skills:electronics-bom-sourcing` (BOM sourcing).

**Done: `partsplan@synced` and `boardrepo@synced` are disabled for this repo.** That takes
their skills (`partsplan:circuit-review`, `partsplan:partsplan-datasheets`,
`boardrepo:boardrepo`) out of the runs, along with the plugins' own MCP servers. Commands, run
from `analyze-1/`:

```bash
claude plugin disable partsplan@synced --scope local
claude plugin disable boardrepo@synced --scope local
```

Claude Code wrote this to the **repo root's** `.claude/settings.local.json`, not the run
directory's, so it covers both run directories:

```json
{
  "enabledPlugins": {
    "partsplan@synced": false,
    "boardrepo@synced": false
  }
}
```

Git ignores that file (`**/.claude/settings.local.json` in `~/.config/git/ignore`), so it is not
in the repo. Checked with `claude plugin list`:
- in both `analyze-1/` and `generate-1/`, both plugins are `✘ disabled`;
- in `~/project` (outside this repo), both are still `✔ loaded`.

To undo: `claude plugin enable partsplan@synced --scope local`, and the same for
`boardrepo@synced`, from inside this repo. Or delete those two lines from the file.

Still on, by choice:
- `ESP32@synced` and `pdf-viewer@synced`: harmless for this design.
- `anthropic-skills:circuit-sim` and `anthropic-skills:electronics-bom-sourcing`: claude.ai
  account skills. They are switched on and off in claude.ai's skill settings, which affects
  the whole account. Turn them off there if the runs should not have them.

### User skills (`~/.claude/skills/`, 268 entries)

Almost all are Adom's. Most belong to the environment AI Flow needs, so they stay on:
`adom-aiflow` and the `aiflow-*` skills, `adom-fields*` (AI Flow's analysis engine),
`adom-bridge*` and `hydrogen-*`, `adom-parts-search`, `adom-mouser`, `adom-digikey`,
`adom-jlcpcb` (AI Flow's sourcing path), `adom-step2glb` and `adom-lbr` (its 3D/library path),
and `adom-wiki*`.

KiCad-related skills that are **not AI Flow** and that a run could pick up instead:

| Skill | What it is | Recommendation |
|---|---|---|
| `codex-adom-electrical-routing`, `codex-adom-ablation-routing` (from `adom/codex`) | Adom's routing and electrical-review guidance written for Codex: power pours, copper choke points, current-density maps | **Turned off** for this repo (below) |
| `adom-aiflow-jlcpcb` | AI Flow's separate JLCPCB ordering stage: JLCPCB BOM/CPL with rotation checks against JLCPCB's footprints, quote, order | **Kept on** for both runs (decided 2026-12-08). The analysis prompt asks for JLCPCB BOM and pick-and-place files, and this is the Adom tool for that job, although it is a separate package, not AI Flow. Note in each run's README whether it was used. Its `order` steps place a real paid order only after a recorded human OK |
| `molecule-pipeline`, `aiflow-molecule` | Adom "molecule" board format (scaffold pins). Not relevant to this design | Leave; unlikely to load |

**Done:** the two Codex routing skills are off for this repo. They were added as
`skillOverrides`, the setting the maintainer's runs used, to the same git-ignored repo-root
`.claude/settings.local.json` that disables the two plugins. The file now reads:

```json
{
  "enabledPlugins": {
    "partsplan@synced": false,
    "boardrepo@synced": false
  },
  "skillOverrides": {
    "codex-adom-electrical-routing": "off",
    "codex-adom-ablation-routing": "off"
  }
}
```

Checked by having a short headless session (`claude -p --model haiku --tools Skill`) call each
skill:
- **at the repo root:** Claude Code refused both, with `Skill codex-adom-electrical-routing is
  disabled for model invocation in skillOverrides settings` (and the same for
  `codex-adom-ablation-routing`);
- **in `~/project`, outside the repo:** `Launching skill: codex-adom-ablation-routing`.

Asking a model which skills it could see gave inconsistent answers, so that check was not used.

The check ran at the repo root, not in a run directory, so that no setup transcript lands where
`session_cost.py` looks. The file is the repo root's, and the plugin check above showed this
file applies in both run directories.

`skillOverrides` stops the skill from being listed and invoked. It does not hide the files: a
run could still read `~/.claude/skills/codex-adom-*/SKILL.md` with the Read tool. Check the
transcript for that.

To undo: delete the `skillOverrides` block.

### `~/.claude/CLAUDE.md` (global, loaded in every session)

It is Adom's "start here" page. What in it affects the runs:

- **"A new board: offer AI Flow before you start ... ask once before starting, recommending AI
  Flow"**, unless the user already said "use aiflow". `design_prompt.txt` does not name a tool
  and says not to pause, so a run typed only "Do what design_prompt.txt says." would ask this
  question first. To avoid that, the first message of `generate-1` should name AI Flow (see the
  run steps in the README). It is the tool under test, so naming it is fair, and the analysis
  prompt names its tool too.
- **"Never guess which machine to act on"**: two bridge machines are listed (HP_Flip and
  DESKTOP-LF0G4TM) and no primary is set, so a run would ask. The edited prompt line names
  `--target HP_Flip`, which settles it.
- **"Ask the wiki in the user's own words"** (`adom-wiki discover find`) and the discovery hook
  below can lead a run to install other wiki packages. Installing one mid-run would add tools
  that are not AI Flow.

To turn it off, move it aside for the runs and restore it afterwards. It is needed for normal
Adom work:

```bash
mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.off      # before the run
mv ~/.claude/CLAUDE.md.off ~/.claude/CLAUDE.md      # after
```

Recommendation: **keep it on.** It is part of the normal environment an AI Flow user has, and
its effects are handled by the prompt line and the first message. Record which choice was made
in the run README.

### Hooks (`~/.claude/settings.json`)

| Hook | Effect on a run | Recommendation |
|---|---|---|
| `UserPromptSubmit`: `adom-wiki discover suggest --hook` | Adds "there's a wiki app for this" lines to the prompt. For `design_prompt.txt` it matches ADC and isolator component pages (adom/mcp3208, adom/ads1015, ...) | Leave on (part of the normal environment). Note any suggestion the run follows |
| `UserPromptSubmit`: `~/.adom/hooks/adom-core-update.sh` | At most every 30 min, runs **`adom-wiki pkg update` in the background**, which updates every installed package, **including adom-aiflow**. AI Flow released five versions on 2026-12-07 alone (0.2.181–0.2.185) | **Turn off for the runs:** start `claude` with `ADOM_HOOK_DISABLE=1` in the environment (the hook honours it). Record `adom-aiflow --version` before and after each run |
| `SessionStart`: `adom-context --hook` | Prints the "Adom context" (machines, signed-in user, installed packages) | Leave |
| `Notification`/`Stop`/`PreToolUse`/`PostToolUse`: `hd-ai-threads-hook.sh`, `shotlog-on-*.sh`; `claude-rc hook` | Hydrogen thread status, screenshot gallery, remote control | Leave (no design effect) |

### Auto-memory

Claude Code keys auto-memory by the git root, so a run in this repo would use
`~/.claude/projects/-home-adom-project-ai-circuit-design-tests/memory/`, which does not exist. The
memory of the surrounding `~/project` directory is not loaded. It holds KiCad 10 pcbnew traps
and AI Flow lessons from earlier boards, which would be real contamination. Check with
`/memory` at the start of each run.

### Other things on the machine

- **Earlier AI Flow projects** sit beside the repo in `~/project/` (`cell-grader/`,
  `finalgrom99-jlc/`, `offline-library-box/`, `ti99-4a-replica/`, `aiflow-run/`). They hold
  run ledgers, specs and boards. The design prompt forbids using "other designs in this
  directory tree", and those are outside it. The analysis prompt says nothing about it.
- **`~/.local/bin/adom-aiflow-kicad-cli-wsl`**: the non-package kicad-cli wrapper described
  above. Harmless unless a run points `ADOM_AIFLOW_KICAD_CLI` at it; note it if one does.
- **ngspice** (`/usr/bin/ngspice`) is installed. AI Flow's `aiflow-simulate` skill uses it.
  There is no SKiDL, Freerouting or other KiCad Python package in WSL.

### AI Flow's own outward-facing defaults

Not contamination, but things a test run may do beyond the prompt:

- **Give-backs are posted automatically.** When a step fails, the skill tells the AI to file an
  issue (and possibly a PR) on `adom/adom-aiflow` on the wiki, after a scrub
  (`giveback-check`). The default is to post; no `~/.adom/aiflow/giveback.json` exists here.
  To keep drafts in the run folder instead: `export AIFLOW_GIVEBACK=draft` before `claude`
  (per session), or `adom-aiflow giveback --draft-only` (saved for this user). **Recommended**
  for the test runs, so the bench does not publish anything.
- **Wiki pages.** The full board flow's `parts` step wants an Adom wiki component page for every
  BOM part. It suggests making missing ones or asking Adom's part factory (`part-request`), and
  a `project-page` step publishes the board's page. These would be published under the
  account. Watch for them in the generate run.
- **The Hydrogen dashboard** (AI Flow's timeline) opens in a Hydrogen tab on `intake`/`start`.
  `AIFLOW_DASHBOARD=off` suppresses it; leave it on unless it gets in the way.

## Risks

- **The full flow is much bigger than the prompts.** AI Flow's skill says "No step is skipped"
  for a full run: rules, test plan, components, libraries, 3D models, placement, routing,
  thermal vias, pours, outline, current, thermal, Fields, nets tour, silkscreen, 3D tour, finish,
  export, then a narrated video (`deliver`). Pre-board steps include sourcing, circuit
  calculations, simulation and the schematic. A design run that follows the skill will spend
  time and tokens on steps the prompt did not ask for (videos, tours, wiki pages). The main
  SKILL.md alone is about 146 KB.
- **The router is two-layer.** `route` plans F.Cu and B.Cu only. On a 4- or 6-layer board,
  inner-layer nets are routed by the AI itself (`take route=ai`, its own router, then `gate`
  and `land route`). The dual-ADC design came out 4-layer in every other tool's run.
- **The analysis path is not a separate mode.** AI Flow is built around a board run. On an
  existing board it uses `adopt-board` and the standalone checks: `gate`, `netlist check`
  (+ERC), `analyze current/thermal/impedance/dfa`, `dfa check --board`, `export`. Many of these
  want a `spec.json` (loads, hot parts, rails) that the AI has to write for the design.
- **Live stages are slow and fragile on this PC.** Earlier boards here saw `land route` take
  about 50 s per trace and KiCad IPC timeouts on large boards. The remote kicad-cli round trip
  is about 40 s for DRC on this design.
- **Frequent releases.** Pin or record the version (`adom-aiflow --version`) and disable the
  auto-update hook for the runs (above).
- **Screen use.** The live stages film KiCad's window on HP_Flip. Leave HP_Flip alone during
  the live stages, or set `adom-aiflow capture screen ask`.

Sources: the installed package `~/project/adom_modules/adom/adom-aiflow/` (README.md, SKILL.md,
`docs/bridge-boundary.md`, `docs/eda-backends.md`, `crates/aiflow-copper/src/lib.rs`,
`crates/adom-aiflow/src/main.rs`, `crates/adom-aiflow/src/giveback_policy.rs`,
`tools/kicad-cli-remote`), the installed skills (`adom-aiflow`, `aiflow-schematic-to-board`,
`hydrogen-setup-windows`, `adom-bridge-bridges-guide`), `adom-wiki pkg info adom/adom-aiflow`,
`adom-aiflow --help`, and checks on this machine (`adom-bridge targets`, `bridge_list`,
`kicad_list_versions`, `kicad_status`, `claude mcp list`, `claude plugin list`).
