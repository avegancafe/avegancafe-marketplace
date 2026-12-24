# avegancafe-marketplace

My personal [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin marketplace.

## Add the marketplace

```bash
/plugin marketplace add avegancafe/avegancafe-marketplace
```

## Plugins

| Plugin | Description |
|--------|-------------|
| [**kitchen-brigade**](https://github.com/avegancafe/kitchen-brigade) | Lean, stack-agnostic multi-agent orchestration modeled on the brigade de cuisine. `/chef` routes to strategize / implement / workflow / diagnose; the chef runs the cast (sous-chef, cook, expediter). |
| [**beadwork**](https://github.com/avegancafe/beadwork) | Beads (`bd`) toolkit: a live pane (mod) with Claude's task list + open beads, capture/triage logging, tight bead titles, and a parent-epic-status hook. |
| [**session-management**](https://github.com/avegancafe/session-management) | Titles sessions in `feat\|fix\|chore(Scope): imperative summary` form on demand: `/autoname` titles from the session history; nothing renames a session on its own. Public. |
| [**juliet**](https://github.com/avegancafe/claude-plugin-juliet) | Shared Claude tooling for [Juliet](https://github.com/avegancafe/Juliet), the scripted macOS + Fedora setup: the `noelle` agent and the Juliet config skills it preloads. The baseline for anyone running Juliet. |
| [**hairline**](https://github.com/avegancafe/claude-plugin-hairline) | Hairline figures: isometric line-drawing animations that answer the pointer, as one self-contained HTML file. `hairline-create` draws one from an idea; `hairline-adopt` rebuilds an SVG as one. From Lucas Marques' MIT-licensed hairline skills. |
| [**ascii-magic-art**](https://github.com/avegancafe/ascii-magic-art) | 734 animated ASCII art pieces (MIT, a fork of kailashsr38/ascii-magic-art) plus two skills: `embed-ascii-art` puts a piece on a web page, README or terminal, self-hosted and themed to the page; `make-ascii-piece` writes a new one by hand, as lettering, or from a photo. |
| [**task-graph**](https://github.com/avegancafe/claude-plugin-task-graph) | A live task graph pane you and Claude edit together: Claude records, claims and completes the outcomes you ask for, and your edits in the pane reach it. A mod. |
| [**ghost**](https://github.com/avegancafe/ghost-plugin) | Removes your own info from data brokers and people search sites: a dynamic workflow finds and double-checks your listings, and requests go out only after you say yes. Tracks each one for a weekly recheck. |

## Install a plugin

```bash
/plugin install kitchen-brigade@avegancafe-marketplace
/plugin install beadwork@avegancafe-marketplace
/plugin install session-management@avegancafe-marketplace
/plugin install juliet@avegancafe-marketplace
/plugin install hairline@avegancafe-marketplace
/plugin install task-graph@avegancafe-marketplace
/plugin install ascii-magic-art@avegancafe-marketplace
/plugin install ghost@avegancafe-marketplace
```

Then restart Claude Code.

**avegancafe**, **duet** and **linear-todos** moved to my private marketplace in 4.0.0, since they're tied to my own accounts and devices.

> **Note:** the marketplace and every plugin repo are public, and every plugin installs over HTTPS from its own repo, so anyone can add them. This repo is only the index: plugin code and changes live in each plugin's repo (see [CONTRIBUTING.md](CONTRIBUTING.md)).
