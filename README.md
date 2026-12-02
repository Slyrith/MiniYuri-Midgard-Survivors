<div align="center">

# 🌸 MiniYuri — Midgard Survivors

**Free • Unofficial • Community-Driven Windows Tool**

Customize **Midgard Survivors** with combat modifiers, movement controls, free refining and grading, outfit unlocks, automation, and a movable in-game menu.

**Latest version: v1.0.0** · **Windows x64** · **Single-player**

[Download Latest Release](https://github.com/Slyrith/MiniYuri-Midgard-Survivors/releases) · [Join Our Discord](https://discord.gg/DvP8UxQP3J)

</div>

---

## ✨ Features

### ⚔️ Combat & Recovery

- **Invincibility** for supported damage paths.
- Adjustable outgoing and incoming damage.
- Extra basic hits and skill casts.
- Attack-speed, cooldown, and critical-hit controls.
- Adjustable strength and duration for new buffs, plus positive-buff maintenance.
- Auto heal with a configurable HP threshold, manual healing, and revive grants.

### 🪽 Movement & Teleportation

- Adjustable movement and flight speeds.
- **Noclip** and **free flight**.
- Teleport to the nearest loaded enemy, boss, or chest/loot target.
- Read your coordinates and teleport to a chosen position.
- Save, revisit, and delete named locations.

Hide the menu before using movement controls. Flight uses `Space` to rise, `Ctrl` to descend, and `Shift` to boost speed.

### 💎 Equipment, Refining & Grading

- **Free refining & grading** — guaranteed success with no Zeny or material costs, including regular ore, advanced ore, and Valkyrie Feathers where applicable.
- Supports **Nakurusa's Refine and Grade tabs**, equipped-item refinement, and Sword Wings purification.
- Works with zero required resources in your inventory.
- A separate success-only option keeps normal costs while guaranteeing success.
- Legendary eligible chest rolls and perfect potential lines on new rolls.
- Equipment, card, and in-run ore grants.
- Maximum valid refinement and potential for equipped items.

Normal item eligibility and upgrade caps remain. Grading still requires **+10 refinement** and stops at **S grade**.

### 🏆 Progression, Pacts & Outfits

- **Always Legendary level-up choices**, including their actual upgrade rewards.
- Upgrade the current level-up offer without changing its skill identities.
- **All 26 pacts at once** for the selected class, with an optional cap and Danger-requirement override.
- Individual pact selection through Gray's normal menu while the override is enabled.
- **Unlock a selected outfit or all seven full outfits**, then wear them through the game's wardrobe.
- Sword Wings grants and Valkyrie Feather grants.
- Zeny, Poring Coins, crafting materials, and Ymir fragment grants.
- Class, card, pet, tower-checkpoint, and Kafra/Sage progression controls.

Pact bonuses and tradeoffs still apply. Outfit grants skip already-owned entries.

### 🎒 Loot & Automation

- **Auto collect nearby drops** with separate XP, item/material, refining-ore, and potion filters.
- Adjustable collection radius from **5–300 m**.
- **Keep all victory items** instead of stopping at three, subject to normal storage capacity and item rules.
- **Guaranteed pet taming (Slot Time)** through an eligible taming attempt.
- Automatic equipment upgrades and level-up reward selection.
- Optional local bot movement.
- Automatic removal of supported timed hexes, plus a manual cleanse.

Enable **Keep all victory items before the results screen opens**. Auto collect leaves chests in place; taming still needs a valid pet attempt.

### 👁️ Camera, ESP & World Controls

- Free camera, camera distance/zoom, FOV override, and HUD visibility controls.
- Enemy, boss, and pickup markers with customizable colors.
- Names, distances, text size, boxes, health bars, snaplines, and boss-only filtering.
- Game-speed, enemy-freeze, spawn, and world-pause controls.
- Enemy-clear, boss-defeat, and supported phase controls.
- **Instant win** for the current solo run through the normal results flow.

ESP and teleport targets use actors currently loaded in your world.

### 🎨 Interface & Saved Options

- Movable and resizable Yuri menu with eight feature pages.
- **Ctrl+F feature finder**.
- Custom keybinds, ESP colors, and saved teleport locations.
- **Passive option autosave** for toggles, sliders, and filters.
- Saved choices restore when a solo world is ready.
- **All OFF** and **Reset saved options** save the default settings.
- Disconnecting resets live modifiers while preserving your chosen options for next time.

One-shot actions such as grants and Instant win are **not replayed** when settings load.

<details>
<summary>📷 Menu previews</summary>

These are standalone previews of the v1.0.0 interface.

![MiniYuri combat menu](docs/images/menu.png)

![Outfit unlock controls](docs/images/outfits.png)

![Keybinds and passive option saving](docs/images/saved-options.png)

</details>

---

## 📦 Download & Installation

Download **yuri-midgard.exe** or the release ZIP from [GitHub Releases](https://github.com/Slyrith/MiniYuri-Midgard-Survivors/releases).

| Item | Requirement |
|---|---|
| Platform | Windows x64 |
| Game | An installed copy of Midgard Survivors |
| Tool version | v1.0.0 |
| Validated game patch | 0.2.15 |

1. If updating, close the previous Yuri launcher and exit the game normally.
2. Download the latest release. Extract it first if you choose the ZIP.
3. Run **yuri-midgard.exe**.
4. The launcher attaches to the original game if it is running, or starts the installed game before attaching.
5. Press **Insert** to show or hide the in-game menu.

The launcher contains the menu and runtime files it needs. Install the game separately.

---

## 🎮 Quick Start

| Feature | Where to find it |
|---|---|
| Guaranteed upgrades without costs | **Loot & Gear → Free refining & grading (no costs)** |
| All pacts | **Progress → Profile class → Take all pacts for selected class** |
| Outfits | **Progress → Outfits** |
| Feathers and Sword Wings | **Progress → Wallet / Pacts & Sword Wings** |
| Auto collect and filters | **Automation** |
| Passive saving and manual reset | **Keybinds → Saved options** |

### Default Hotkeys

| Key | Action |
|---|---|
| `Insert` | Show/hide menu |
| `F10` | All OFF; save reset options |
| `Ctrl+F` | Find a feature |
| `F6` | Toggle invincibility |
| `F7` | Toggle noclip |
| `F8` | Toggle flight |
| `F9` | Toggle free camera |

Menu and gameplay toggle bindings can be changed under **Keybinds**.

### Launcher Console

| Key | Action |
|---|---|
| `C` | Copy the local report |
| `O` | Open local logs |
| `D` | Restore/disconnect while keeping saved choices |
| `R` | Retry attachment |
| `Q` | Close the launcher console; the game stays open |

Closing the console leaves the in-game menu running. Use **D** to disconnect.

---

## 💾 Settings & Profile Changes

Options save automatically after changes and are also saved when Yuri disconnects or exits. Keybinds, colors, menu size/position, saved locations, and the selected outfit also persist.

Grants, outfit ownership, pact selections, and completed upgrades can persist in the loaded game profile. MiniYuri creates and verifies a pre-change profile backup before supported profile-changing actions. Backups are stored in **yuri-backups** inside the game's user save folder.

**All OFF resets feature settings; it does not remove granted progress or undo completed upgrades.** Close the game before manually restoring a profile backup.

---

## 🔄 Updates & Compatibility

This release targets **single-player** on the supported Windows build. Gameplay controls pause while connected to co-op.

The launcher checks runtime compatibility before attachment. If a game update changes the expected scripts or engine, it reports the mismatch instead of applying an incompatible runtime. Restart the game when switching from an older loaded Yuri revision.

**Validation:** v1.0.0 passed **264 offline integration and gameplay checks**, plus launcher extraction and compatibility-rejection checks. Normal-game live testing, boss-specific mechanics, and long sessions still need further verification.

For updates, visit [GitHub Releases](https://github.com/Slyrith/MiniYuri-Midgard-Survivors/releases) or the [Discord community](https://discord.gg/DvP8UxQP3J).

---

## 🛠️ Support & Bug Reports

Report problems or suggest features through [GitHub Issues](https://github.com/Slyrith/MiniYuri-Midgard-Survivors/issues) or [Discord](https://discord.gg/DvP8UxQP3J).

Please include:

- MiniYuri and game versions.
- The feature and exact steps that produced the problem.
- Expected and actual behavior.
- Relevant screenshots or the launcher's local report.

Remove personal information and private file paths before posting reports.

---

## 💗 Our Philosophy

**MiniYuri is free and community-driven.**

No paid feature subscriptions or paywalls. Suggestions, feedback, and bug reports help shape future updates.

## 🌸 Unofficial Project

MiniYuri — Midgard Survivors is a fan-made project, unaffiliated with and not endorsed by the game's developers. Midgard Survivors and its game assets belong to their respective owners.

---

<div align="center">

### 🌸 Made for the Yuri Community

**Free Tools. Community Development. Continuous Improvement.**

[GitHub Releases](https://github.com/Slyrith/MiniYuri-Midgard-Survivors/releases) · [Discord Community](https://discord.gg/DvP8UxQP3J)

</div>
