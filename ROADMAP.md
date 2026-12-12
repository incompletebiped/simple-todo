# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| 🔨 | [Vault sync loop fix upstream](#-vault-sync-loop-fix-upstream) | High | next upstream release | 2/3 |
| 🔨 | [Done days across time zones](#-done-days-across-time-zones) | High | next upstream release | 1/2 |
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

### 🔨 Done days across time zones

Two machines in different time zones showed a to-do finished near midnight on different ✅ days, and each rewrote the note to its own day every 20 seconds or so. A note now keeps the ✅ day already written when the to-do was finished on that day somewhere in the world.

- [x] Keep a written done day that fits another time zone (fork `main`, 0.3.3)
- [ ] Open a pull request on csavur/simple-todo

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
