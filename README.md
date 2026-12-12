# Mudlet Scripts for Aardwolf

Mudlet add-ons for [Aardwolf MUD](https://www.aardwolf.com/): window layouts, chat and character windows, leveling helpers, gear tools and epic helpers. One small add-on, **MCheck**, installs and updates the rest for you.

<p align="center">
  <img width="100%" alt="The Lumina layout with map, chat, inventory and vitals bar" src="images/g_layout_lumina.jpg" />
</p>

---

## Quick start

### 1. Download MCheck

**[⬇ Download mcheck.mpackage](https://raw.githubusercontent.com/Noobgonewild/Mudlet-scripts/main/mcheck.mpackage)**

That one file is all you need. You don't need the other files in this repository, and you don't need to unzip anything.

### 2. Install it in Mudlet

Open the Mudlet profile you play Aardwolf on, then do either of these:

- drag `mcheck.mpackage` onto the Mudlet window, or
- press **Alt+O** (Package Manager), click **Install**, and pick the file.

### 3. Pick your add-ons

When you connect, MCheck sees that none of these add-ons are installed yet and opens its setup window. Choose a starting package:

| Package | What you get |
| --- | --- |
| **Basic** | Mapper, Search & Destroy, DINV, window layouts, chat window, character window and group monitor. |
| **Startup** | Basic, plus spellups and the leveling, maze, practice and search helpers. |
| **Full** | Every add-on in this repository except Hadar Spellup Caster. |

MCheck downloads each add-on, checks it against the repository's checksum, and installs it. When it's done it switches you to the Lumina layout.

Want to pick add-ons one by one instead? Type `mcheck` and open the **Catalog** tab, or type `mcheck catalog`. You can reopen the setup window at any time with `mcheck setup`.

<p align="center">
  <img width="80%" alt="MCheck setup window with the Basic, Startup and Full packages" src="images/mcheck.jpg" />
</p>

> [!NOTE]
> **Your Mudlet profile does not have to be named `Aardwolf`.** Add-ons save their settings under `<profile>/persistence/` in whichever profile is open. Installing, updating or removing an add-on never deletes those settings.

---

## Keeping add-ons updated

MCheck checks for updates for you every 6 hours (`mcheck notify off` turns that off). When updates are available it shows how many; type `mcheck` and open the **Updates** tab to install them. You can also use these commands:

```text
mcheck scan              list installed add-ons and their status
mcheck update all        install every available update
mcheck update <number>   update one add-on from the scan list
```

MCheck covers DINV, Mapper and Search & Destroy too. Before replacing an add-on it backs up the old copy, so you can go back with `mcheck backup list` and `mcheck restore <addon> <number>`.

**Updating MCheck itself:** when a new MCheck is out, MCheck says so and shows a download link. Download it, then uninstall the old `mcheck` in Package Manager (**Alt+O**) and install the new file.

Type `mcheck help` for every command.

<details>
<summary><b>Installing without MCheck</b></summary>

You can still install any add-on by hand:

1. Download the `.mpackage` files you want from the file list above (don't unzip them).
2. Press **Alt+O** in Mudlet, click **Install**, and pick the file. Or drag the file onto the Mudlet window.
3. Run the add-on's help command from the tables below.

To update by hand, uninstall the old copy in Package Manager first, then install the new file. Mudlet won't replace an add-on that's already installed.

Get DINV from the [DINV repository](https://github.com/Noobgonewild/Mudlet-DINV), and Mapper and Search & Destroy from the [Mapper and S&D repository](https://github.com/Noobgonewild/Mapper-and-S-D).

The `mobile` folder holds builds for the Aardwolf Android app. Don't install those in desktop Mudlet.

</details>

---

## Before choosing add-ons

- **DINV required:** Brandish, Envenom, ShinyKeep and Enchanter use [DINV](https://github.com/Noobgonewild/Mudlet-DINV). Install DINV and let it finish its first scan before using them. All three setup packages include DINV.
- **DINV optional:** BIS, MarketWatch, Winds and Hadar Spellup Caster work without DINV but do more with it.
- **Search & Destroy database:** MobSearcher reads `SnDdb.db` from your profile folder. If it can't find it, run `snd db` to see where S&D keeps it.
- **Mapper optional:** MobSearcher and Potion Search can walk you to a room if [Mapper](https://github.com/Noobgonewild/Mapper-and-S-D) is installed.
- **Market prices:** Fantasy Cards and Archaeology show item prices when `persistence/mmarket.db` exists. MarketWatch records market and auction sales into that file. The other features work without it.
- **Layouts need Mudlet 5.1 or newer.**
- **Destructive command:** `kdedup` keeps one copy of each key, then unkeeps and destroys the duplicates. Read `kdedup help` first.

---

## Available add-ons

### Core (from their own repositories, installed by MCheck)

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| Mapper (`mmapper`) | Aardwolf mapper: bigmap and minimap, quiet pathing, portal tools with DINV, `xrt` to bookmarks, maze entrances. | `mapper help` |
| Search & Destroy | Target tracking, campaign hunting, ConWin with number keys and player warnings, quest/CP/GQ stats pages. | `snd help` |
| DINV | Tracks and scores gear, inventory window to move items and sets between bags, identify cards on click. | `dinv help` |

### Interface

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| `g_layout` | Window layouts, tab groups, the HALO, Lumina, Vanguard and Meridian desks, backgrounds and a layout dock. | `layout help` |
| `g_channels` | Tabbed channel history with bubbles, Stream cards, Lanes with pinned tells, and an Info tab. | `gcom help` |
| `g_character` | Stats window in three styles, status bars, stats pill and ribbon, right-click reports and instinct reports. | `gstats help` |
| `g_group_monitor` | Draggable group monitor with invites, filters and health alerts. | `gmon help` |
| `g_atlas` | Gaardian area maps redrawn in your layout's style: rooms and keys you can search, doors, aggro mobs and your position. | `atlas help` |
| `m_spamreduce` | Combines kill rewards, combat, equip, lotus, shop sales and `where` output into short summary lines. | `sreduce help` |

### Leveling

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| `g_spellup` | Level-aware spellup caster with tiered slots and silencing; pauses Hadar while active. | `gsp help` |
| `g_itrain` | Instinct planner: best goals for your trains and gold, a forecast of what more pups buy, and buys the plan without overspending. | `itrain help` |
| `g_areapicker` | Lists areas for your current level, with alignment and offset controls. | `lvl help` |
| `Bypass_Mudlet` | Bypasses areas per ten-level band, with a window to pick areas, level reach, maze hints and wish detection. | `bypass help` |
| `g_autotrain` | Weighted stat training with class templates, tier and wish checks, and a template creator. | `autotrain help` |
| `g_maze solver` | Maze helper driven by room GMCP: finds mobs and rooms, plus Deathtrap master chains. | `#maze_help` |
| `m_Loqui practice` | Picks and practices skills by class, priority, exclusions and limits. | `lph help` |
| `msleep` | Sleeps just before a tick when vitals are low, then wakes; optional camp, fire and PK-room handling. | `ts help` |
| `Hadar_Spellup_Caster` | Spellup caster with spellup, aura, visibility and landing helpers. Not in the Full package; install it from the catalog if you prefer it to `g_spellup`. | `had help` |

### Gear & economy

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| `m_marketwatch` | Watches the market and live auction for items you want and alerts you; shows DINV upgrades and price history. | `mwatch help` |
| `m_enchanter` | DINV-backed enchanting analyzer and command helper, including guarded batch enchanting. | `eqa help` / `eqb help` |
| `m_dulltracker` | Tracks sessions, timers, XP, gold, combat, areas and milestones in SQLite, with a 5-tab window. | `dull help` |
| `g_Brandish` | Uses DINV to manage and brandish charge-safe staves. Off until configured. | `gbr help` |
| `g_envenom` | Uses DINV to keep venom on owned or borrowed weapons and restore your equipment. | `genv help` |
| `g_shinykeep` | Picks up shiny items of the tiers you choose and keeps them with DINV. | `shinykeep help` |

### Collections & epics

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| `m_aarchaeology` | Tracks archaeology collections, bags, reports, sounds and optional market costs. | `arch help` |
| `g_Fantasy_Cards_Mudlet` | Tracks Fantasy Card sets, owned and missing cards, scans, summaries and optional market costs. | `lft help` |
| `m_BCC` | Black Claw Crag solo epic: breath grid with your position, mist finder, run timer, cooldown and loot stats. | `bcc help` |
| `m_Fractal` | Fractals of the Weave: phase-by-phase directions, arena map with safe rooms, automatic turn-in and run reports. | `fractal help` |
| `g_winds` | Winds of Fate epic: obelisk sides, pedestal steps, group commands, cooldowns and card duplicates. | `winds help` |

### Utility

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| `mobsearch` | Searches mobs and rooms in S&D's database; a campaign window lists mobs in and next to your target's room. | `msearch help` |
| `m_potionsearch` | Records appraised shop potions, pills, scrolls, wands and staves, and searches them by spell and level. | `potionsearch help` |
| `g_bis` | Finds farmable gear upgrades per slot and level, compared with DINV's set for that level. | `bis help` |
| `g_keydedup` | Moves duplicate keys onto the keyring and destroys the extra copies. | `kdedup help` |
| `mudbin` | Uploads game text or the clipboard to mudbin with colours, and keeps a history. | `mudbin help` |

### Extras

| Add-on | What it does | Help |
| :--- | :--- | :--- |
| `aard_sounds` | Shared sounds for S&D, Channels, DullTracker, Archaeology and MarketWatch, with a window to switch each one. | `msounds help` |
| `g_restring` | Restring editor with live counters that skip colour codes, a colour preview and `help restring` checks. | `restring help` |
| `g_RemindMe` | Reminders when level, remort, tier, quest points, trivia points, trains, practices or gold reach a threshold. | `remindme help` |
| `g_rainbow_chat` | Adds colour gradients to your outgoing tells and channels. | `rainbow help` |
| `g_jokes` | Shows a joke on S&D's idle quest page after each level or 15 idle minutes. | `snd joke on\|off` |

---

## Feature gallery

### Layouts

Four desks, each with its own top bar drawn from GMCP, a layout dock and four backgrounds. Switch with `layout lumina`, `layout vanguard`, `layout meridian` or `layout halo`; `layout <desk> off` restores your previous layout. Drag or resize a window and the desk remembers it.

**Lumina:** avatar, vitals gauges and pills on top; chat and S&D tabs on the right.

<p align="center">
  <img width="100%" alt="Lumina layout" src="images/g_layout_lumina.jpg" />
</p>

**Vanguard:** a single line of bar segments on top, with S&D, ConWin and stats along the bottom.

<p align="center">
  <img width="100%" alt="Vanguard layout" src="images/g_layout_vanguard.jpg" />
</p>

**Meridian:** a vitals HUD under the game text and a pill bar of layout and tool buttons at the bottom.

<p align="center">
  <img width="100%" alt="Meridian layout" src="images/g_layout_meridian.jpg" />
</p>

**HALO:** a round health, mana and moves dial around the minimap.

<p align="center">
  <img width="100%" alt="HALO layout" src="images/g_layout_halo.jpg" />
</p>

### Atlas

Gaardian area maps in your layout's style. Hover a room for its exits, search rooms and keys, and see doors, danger and services.

<p align="center">
  <img width="80%" alt="Atlas map of Kingsholm" src="images/g_atlas_area_map.jpg" />
</p>

### Channels

`gcom style stream` shows one line per message with a channel badge. `gcom style lanes` groups messages by sender and pins incoming tells. `gcom style bubbles` and `gcom style log` are also available. Other add-ons report to the `gchan` channel.

<p align="center">
  <img width="60%" alt="Channels in the Stream style" src="images/g_channels_stream.jpg" />
</p>
<p align="center">
  <img width="45%" alt="Channels in the log style" src="images/g_channels_window.jpg" />
</p>
<p align="center">
  <img width="62%" alt="GCHAN output" src="images/g_channels_gchan_output.jpg" />
  <img width="34%" alt="GCHAN configuration" src="images/g_channels_gchan_config.jpg" />
</p>

### Character window and status bars

Three stats window styles, switched with `xstats mode1`, `xstats mode2` or `xstats mode3`: character sheet, big stat tiles, or stat bars that split base stats from gear and spells.

<p align="center">
  <img width="32%" alt="Character sheet style" src="images/g_character_desk_stats.jpg" />
  <img width="32%" alt="Big stat tiles style" src="images/g_character_desk_tiles.jpg" />
  <img width="32%" alt="Stat bars style" src="images/g_character_desk_bars.jpg" />
</p>

Status bars in compact or detailed, vertical or horizontal layouts, with clickable configuration.

<p align="center">
  <img width="24%" alt="Vertical character statistics" src="images/g_character_vertical_stats.jpg" />
  <img width="46%" alt="Character window configuration" src="images/g_character_config.jpg" />
  <img width="22%" alt="Compact vertical character bars" src="images/g_character_compact_vertical_bars.jpg" />
</p>
<p align="center">
  <img width="62%" alt="Wide horizontal character status bars" src="images/g_character_wide_horizontal_bars.jpg" />
</p>
<p align="center">
  <img width="34%" alt="Compact character status bars, layout one" src="images/g_character_compact_bars_1.jpg" />
  <img width="34%" alt="Compact character status bars, layout two" src="images/g_character_compact_bars_2.jpg" />
  <img width="19%" alt="Narrow vertical character status bars" src="images/g_character_narrow_vertical_bars.jpg" />
</p>

### Group Monitor

Several compact layouts for tracking group members, health, status and alerts.

<p align="center">
  <img width="24%" alt="Group Monitor layout one" src="images/g_group_monitor_layout_1.jpg" />
  <img width="24%" alt="Group Monitor layout two" src="images/g_group_monitor_layout_2.jpg" />
  <img width="24%" alt="Group Monitor layout three" src="images/g_group_monitor_layout_3.jpg" />
  <img width="24%" alt="Group Monitor layout four" src="images/g_group_monitor_layout_4.jpg" />
</p>

### SpamReduce

Type `sreduce` to choose which kinds of output are combined into one line.

<p align="center">
  <img width="70%" alt="SpamReduce options" src="images/m_spamreduce_options.jpg" />
</p>

### Instinct planner

`itrain` suggests where to spend your trains and gold, shows the bonus of each next point, forecasts what more pups would buy, and buys the plan.

<p align="center">
  <img width="75%" alt="Instinct planner plan tab" src="images/g_itrain_plan.jpg" />
</p>

### Spellup

`gsp config` opens the settings: what to cast at each level, mana floors, flight, speed and sanctuary slots, and modules such as Aura of Sanctuary.

<p align="center">
  <img width="60%" alt="Spellup settings" src="images/g_spellup_settings.jpg" />
</p>

### Bypass

Pick the areas to bypass for each ten-level band. Each area shows whether it's in reach and whether it's a maze.

<p align="center">
  <img width="75%" alt="Bypass settings window" src="images/bypass_mudlet_settings.jpg" />
</p>

### Area Picker

Type `lvl` to show areas in your level range.

<p align="center">
  <img width="90%" alt="Area Picker results" src="images/g_areapicker_results.jpg" />
</p>

### AutoTrainer

Weighted training plans based on your class and stats.

<p align="center">
  <img width="65%" alt="AutoTrainer configuration and plan" src="images/g_autotrain_plan.jpg" />
</p>

### MarketWatch

Watches the market and auction for items you want. Each item shows the DINV upgrade it would give and the bid against the average price.

<p align="center">
  <img width="100%" alt="MarketWatch window" src="images/m_marketwatch_window.jpg" />
</p>

### Enchanter

DINV-backed item analysis and enchanting guidance, with guarded batch planning and execution.

<p align="center">
  <img width="100%" alt="Enchanter analysis and recommendations" src="images/m_enchanter_analysis.jpg" />
</p>

### DullTracker

Session, timer, area, combat and level tabs with rates and an XP trend.

<p align="center">
  <img width="35%" alt="DullTracker session tab" src="images/m_dulltracker_session.jpg" />
</p>

### MobSearcher

Search S&D's mob database, look at likely rooms, report a result, or walk there with Mapper.

<p align="center">
  <img width="100%" alt="MobSearcher results" src="images/mobsearch_results.jpg" />
</p>

### Potion Search

Appraise a potion, pill, scroll, wand or staff in a shop to store it, then search by spell and level.

<p align="center">
  <img width="75%" alt="Potion Search help" src="images/m_potionsearch_help.jpg" />
</p>

### KeyDedup

Read the warning and command help before letting it destroy duplicate keys.

<p align="center">
  <img width="45%" alt="KeyDedup results" src="images/g_keydedup_results.jpg" />
</p>

### Restring

`restring new` opens the editor. It counts characters the way the game does (colour codes skipped), previews the colours, and runs the `help restring` checks.

<p align="center">
  <img width="65%" alt="Restring editor" src="images/g_restring_editor.jpg" />
</p>

### Sounds

`msounds` lists every sound the add-ons use, shows whether its file is found, and lets you play or switch each one.

<p align="center">
  <img width="75%" alt="Sounds window" src="images/aard_sounds_window.jpg" />
</p>

### RemindMe

Reminders when a character value crosses a threshold.

<p align="center">
  <img width="40%" alt="RemindMe notification" src="images/g_remindme_notification.jpg" />
</p>

### MCheck updates

`mcheck scan` compares every installed add-on with the repository. `mcheck update <number>` then downloads, checks and reinstalls that add-on.

<p align="center">
  <img width="60%" alt="MCheck scan list with two updates available" src="images/mcheck_updater_2.jpg" />
</p>
<p align="center">
  <img width="80%" alt="MCheck updating Search and Destroy" src="images/mcheck_updater_1.jpg" />
</p>

---

## Troubleshooting

### MCheck says it rejected the repository index
Your MCheck is probably too old. Download the latest [mcheck.mpackage](https://raw.githubusercontent.com/Noobgonewild/Mudlet-scripts/main/mcheck.mpackage), uninstall the old `mcheck` in Package Manager (**Alt+O**), and install the new one.

### Mudlet says the command is unknown
- Press **Alt+O** and check that the add-on is in the installed list.
- Make sure you installed it in the profile you're playing. Add-ons installed in one profile don't appear in another.

### An add-on cannot find DINV
Install [DINV](https://github.com/Noobgonewild/Mudlet-DINV) (MCheck's setup packages include it), reconnect if needed, and let DINV finish its first scan.

### MobSearcher cannot open its database
Run `snd db` to check that Search & Destroy has a working `SnDdb.db` in your profile folder (`lua openMudletHomeDir()` opens it).

### Settings or history seem to be missing
Check that you opened the same Mudlet profile as before. Most add-ons save under `<profile>/persistence/`.

### Sounds do not play
Sounds live in `<profile>/sounds/`. Type `msounds` to see which files are missing.

---

## Useful links

- [Mudlet Package Manager manual](https://wiki.mudlet.org/w/Manual:Package_Manager)
- [Mudlet file locations](https://wiki.mudlet.org/w/Mudlet_File_Locations)
- [DINV repository](https://github.com/Noobgonewild/Mudlet-DINV)
- [Mapper and S&D repository](https://github.com/Noobgonewild/Mapper-and-S-D)
- [MCheck add-on index](https://raw.githubusercontent.com/Noobgonewild/Mudlet-scripts/main/mcheck-index.json)

These are community add-ons and may contain bugs. Read each add-on's in-game help before turning on automation that sends commands or changes your inventory.
