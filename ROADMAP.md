# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| 🔨 | [Vault sync loop fix upstream](#-vault-sync-loop-fix-upstream) | High | next upstream release | 2/3 |
| 🔨 | [Safe syncing across machines](#-safe-syncing-across-machines) | High | next upstream release | 7/7 |
| ✅ | [Shipped](#-shipped) | — | v0.3.2 | 14/14 |
| 🚫 | [Not planned](#-not-planned) | — | — | — |

<sub>✅ Done · 🔨 In progress · 📋 Planned · 💭 Idea · 🚫 Not planned · Last updated: 2026-12-12</sub>

---

## 🔨 In progress

### 🔨 Vault sync loop fix upstream

A stray `%%` before a to-do's hidden part made every sync read the line as a new to-do and write it back with one more hidden part, until a note reached 296 MB and took Obsidian and the plugin down.

- [x] Fix the parser, collapse piled-up hidden parts, refuse notes over 5 MB (fork `main`)
- [x] Open a pull request on csavur/simple-todo ([#16](https://github.com/csavur/simple-todo/pull/16))
- [ ] Upstream merges and releases it

### 🔨 Safe syncing across machines

Machines sharing one vault folder must never disagree on how a note reads: two that do rewrite it in turn every few seconds, and a sync service merging those writes can splice lines together until the note balloons (the 296 MB note). A desktop on Eastern time and a laptop on Central did exactly that with ✅ days, and machines with the list in a different order would too.

- [x] Keep a written ✅ day that fits another time zone (0.3.3)
- [x] Follow a note's order when it was changed there and not here (0.3.4)
- [x] Simulated machines in different zones and orders settle on one note within a round (tests)
- [x] Stop writing a note this machine keeps putting back over another's change, and any write that would balloon a note; say so once (0.3.4)
- [x] Newest edit wins: each to-do carries when it was last edited (`edited:`, a moment in UTC), so when two machines changed it while apart, or Obsidian Sync brings back an older copy, the later edit stays on both (0.3.5)
- [x] Tests for Obsidian closed on one machine, edits on both while apart, and both machines' lines kept by a merge (0.3.5)
- [x] Open a pull request on csavur/simple-todo (added to [#16](https://github.com/csavur/simple-todo/pull/16))

## ✅ Shipped

<details>
<summary>Show completed work</summary>

**Synced with upstream** · 2026-12-07 to 2026-12-11
- [x] Fork main matches csavur/simple-todo 0.3.1, which merged the fork's work (#4, #5, #6)
- [x] Fork main takes csavur/simple-todo 0.3.2 (the agent skill is opt-in)

**Contributed upstream** · 2026-11-19 to 2026-12-01
- [x] Lists kept in step with an Obsidian vault folder (#4)
- [x] Vault folder set from the list menu (#4)
- [x] Each list has a default project (#5)
- [x] All lists view of every list's to-dos (#6)
- [x] Bundled orca CLI runs on Windows
- [x] Agent skill link check fixed on Windows

**Upstream releases** · 2026-11-12 to 2026-12
- [x] v0.1.0: Markdown to-dos with priorities, due days, tags and lists in Orca's sidebar, and an agent skill for adding to-dos
- [x] v0.2.0: agents that report back
- [x] v0.3.0 / v0.3.1: colors, simpler list menu, inbox read in any encoding, new screenshots
- [x] v0.3.2: the agent skill is opt-in

**Fork only**
- [x] Cover image for the GitHub social preview (`docs/media/cover.png`)
- [x] This roadmap

</details>

## 🚫 Not planned

- **The simple-todo-vault rename.** The fork ran as a separately named plugin (own id, `~/.simple-todo-vault` inbox, Mod+Alt+Shift+/ shortcut) so it could sit beside the original. Dropped once upstream took the features: the fork now tracks upstream as `simple-todo`.
