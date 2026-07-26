# HaloScript Reference — Halo Reach (MCC) + Campaign Evolved

A static, self-contained reference for **HaloScript** commands across **Halo: Reach (MCC)**
and **Halo: Campaign Evolved**. Every documented verb is listed with its call signature,
usage examples, and a per-game status badge so you can tell at a glance whether a command
actually works, is a no-op stub, or is unique to one game.

## Viewing

Open `index.html` in a browser. Because it loads its data with `fetch()`, serve the folder
over HTTP rather than opening the file directly:

```sh
python -m http.server 8000
# then visit http://localhost:8000
```

(Any static host works — GitHub Pages, etc.)

## Features

- **Sidebar** with search and commands grouped by domain (Players, Units, Vehicles, AI,
  Cinematic, Objectives & HUD, Sound, Objects, Game & Session, Control Flow, Math & Logic, …).
- **Per-game status badges** on every command:
  - **CE**: `active` · `stub` · `dev` · `removed`
  - **MCC**: `✓` (works) · `stub` (dead-in-retail no-op) · `—` (not present)
- **Filter chips** for CE status, including a CE-only view for verbs new to Campaign Evolved.
- **Expandable cards** with signature, examples (copy-to-clipboard), argument notes,
  use cases, gotchas, and related commands.
- Deep-linkable — `index.html#command_name` opens straight to a command.

## Data files

| File | Contents |
|---|---|
| `index.html` | The entire app (HTML/CSS/JS, no dependencies). |
| `user/_all_commands.json` | MCC retail-working commands with enriched docs. |
| `ce_status.json` | Campaign Evolved status per command. |
| `ce_extra.json` | Every verb outside the MCC working set — CE-only verbs and MCC dead-in-retail stubs — so all documented commands are searchable. |
| `ce_commands_enriched.json` | Signature + examples + notes for Campaign Evolved's new commands. |

Status is derived from each game's `hs_doc.txt` plus static analysis of the engine's
HaloScript function tables.
