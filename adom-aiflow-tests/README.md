# Adom AI Flow — tests

## Tool under test

[Adom AI Flow](https://wiki.adom.inc/adom/adom-aiflow) (`adom/adom-aiflow`, published on the Adom
wiki, MIT-licensed) is a CLI, `adom-aiflow`, plus 18 Claude Code skills. Adom calls it a
"dynamic skill". It has no MCP server and no LLM of its own. Claude reads the skills and runs
the binary from Bash. The binary keeps the steps of a board run in order. It does the
deterministic work, answers every command with `OK`/`ERROR` and `Hint:` lines, and records
every turn in a ledger with a clock that starts at the human's prompt. It never refuses to go
on: `finish` is a report card.

- **Before the board:** `intake` (requirements), `sourcing check` (BOM with MPNs and dated
  stock), `parts` / `part-request` (an Adom wiki component page for every part), `evidence add`
  (design calculations, simulation; ngspice through the `aiflow-simulate` skill),
  `schematic check` (ERC through kicad-cli), `testplan check`, `rules use` (fab rule packs).
  The `aiflow-schematic-to-board` skill builds the `.kicad_sch` and `.kicad_pcb` from one
  `netlist.json` with KiCad's own Python.
- **Board work:** `place pack/check/land`, `route` (its own grid router, two layers; inner
  layers are routed by the AI with `take route=ai`), `pour`, `thermal-vias`, `outline round`,
  `silkscreen-*`, `models` (3D model check).
- **Checks and analysis:** `gate` (KiCad DRC on the routing plan), `netlist check` (schematic vs
  board pin by pin, plus ERC), `measure` (filled copper), `analyze current/thermal/impedance/si/dfa`
  and the `fields` step (through `adom-fields`: current density, temperature rise, EMC, PDN, SI
  with a fix plan), `dfa check`, `impedance table/check`.
- **Live in KiCad:** `land route/vias/pours/moves`, `adopt-board`, `capture`, `tour nets/3d`.
  Each edit lands on the board open in the KiCad GUI through the KiCad Bridge, one undo step
  at a time, and is filmed.
- **Outputs:** `export` (Gerbers, drill, CPL, BOM, read back against the board), `step-export`,
  `project-page` (an Adom wiki page for the board), `report`, `compose`/`deliver` (the run's
  narrated video).

Here KiCad 10 runs on a Windows PC (HP_Flip) and Claude Code runs in WSL on the same PC. AI Flow
reaches `kicad-cli` through Adom Bridge with its `adom-aiflow-kicad-cli-remote` wrapper, and the
live board through the KiCad Bridge. Installation and the full list of departures from
`/new-tool` are in [`setup.md`](setup.md).

The tool is a **hybrid**:

- It creates designs: `intake`, `sourcing`, `schematic check`, the schematic-to-board skill,
  `place`, `route`, `pour`, `thermal-vias`, `export`.
- It reviews existing ones: `adopt-board`, `gate`, `netlist check`, `analyze`, `dfa check`,
  `fields`, `export`.

So it is tested in both roles.

- **Version:** adom-aiflow 0.2.185 (published 2026-12-07 23:29 UTC, integrity
  `sha256-8d0c637f…`), with adom-fields 0.10.28, adom-lbr 2.47.15, step2glb 0.13.2.
- **Bridges:** Adom Bridge 2.1.211 and KiCad Bridge 1.1.20 on HP_Flip.
- **Backend:** KiCad 10.0.8 on Windows (`C:\Program Files\KiCad\10.0`): `kicad-cli.exe`, the
  bundled Python 3.11 `pcbnew`, and the GUI over IPC for the live stages.
- **Model:** TODO. **Claude Code version:** TODO (v2.1.339 at setup time).

## Why this tool

TODO

*Draft, from its docs:* it is the only tool here built around **measuring** an AI's board run.
Every step is declared, timed and checked, with a ledger meant to compare engines (Claude,
Codex) on the same flow. It also covers what most tools here leave out: current-density and
thermal analysis of the finished copper, live landing in the KiCad GUI, and Gerber/CPL/BOM
outputs that are read back against the board.

## Runs

| Run | What it tests | Prompts | Outcome | Equiv. API cost | Time |
|---|---|---|---|---|---|
| [`analyze-1`](analyze-1/) | **Analysis** and JLCPCB fab outputs for an existing design (Konnect run 2) | 1 (multi-part, [`analysis_prompt.txt`](analyze-1/analysis_prompt.txt)) | TODO | TODO | TODO |
| [`generate-1`](generate-1/) | A **full design** from the dual-ADC requirements | 1 ([`design_prompt.txt`](generate-1/design_prompt.txt)) | TODO | TODO | TODO |

In both prompt files, the line that gives the KiCad 10 executable's path was changed to say how
KiCad 10 is reached here: on HP_Flip, through Adom Bridge. The analysis prompt also names
the tool in its first line, as for the other tools. Everything else is word for word.

### analyze-1

TODO

### generate-1

TODO

## Layout

```
adom-aiflow-tests/
├── README.md                   <- this file
├── setup.md                    <- install, how KiCad 10 is reached, changes from /new-tool,
│                                  contamination, risks
├── analyze-1/                  <- run 1: analysis of the Konnect run-2 design
│   ├── analysis_prompt.txt     <- the prompt
│   ├── session_cost.py         <- writes claude_cost.txt at the end of the run
│   ├── dual_adc_usb.kicad_pro, .kicad_pcb, .kicad_dru, .kicad_prl, .kicad_sch
│   └── afe_a, afe_b, adc, fpga, usb, power .kicad_sch
└── generate-1/                 <- run 2: full design from the dual-ADC prompt
    ├── design_prompt.txt       <- the prompt
    └── session_cost.py
```
