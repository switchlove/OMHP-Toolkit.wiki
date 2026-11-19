**[TOOLKIT]** in the top bar is the toolkit's settings menu (**Alt+T** opens it).

## COLOUR and THEME

- **COLOUR**: a highlight colour.
- **THEME**: TERMINAL (the site's own colours), MIDNIGHT, PHOSPHOR, PAPER, or **CUSTOM** with a colour picker for each of the theme's colours. Each theme also has a colour for the background mist (CUSTOM's is **MIST**), used when [MIST](#background-and-mist) is set to THEME.
- **SHARE** copies your custom theme (and highlight colour, and mist colour) as a code such as `OMHP1-0b1020-121a30-dfe6f5-7f8aa6-2c3550-ffb000-6a7fb4`, and **USE CODE** applies one. Codes from before the mist colour still work.

## FEATURES

Switch parts of the toolkit on or off. Changes apply after a reload.

| Feature | What it is |
|---|---|
| HP GRAPH | The [boss HP graph](Boss#hp-graph) |
| ETA | The [ETA line](Boss#eta-line) |
| SHARE | [YOUR SHARE](Fight#your-share) |
| SESSION | [SESSION](Fight#session) |
| FULL IN | [FULL IN and IDLE](Fight#full-in-and-idle) |
| LOOT | The [LOOT](Fight#loot) section |
| CLOCK | The clock and DAILY in the top bar |
| FLAT TABS | The [flat tab bar](Layout#flat-tab-bar), its HELP ▸ menu and [tab lights](Layout#tab-lights) |
| NAME | Your badges, PRESTIGE stars and name on the account button |
| TAB TITLE | The [tab title](Alerts#tab-title) |
| BOSS LOG | The [BOSSES](Boss#bosses) section |
| SHORTCUTS | The [Alt shortcuts](Shortcuts-and-Filters#shortcuts) |
| FILTERS | [FILTER](Shortcuts-and-Filters#filter) |
| COMPACT | [COMPACT](Shortcuts-and-Filters#compact) (off by default) |
| STATS THEME | [STATS THEME](Shortcuts-and-Filters#stats-theme) |
| BOX ORDER | BAG's boxes in SHOP's order |
| HOVER CARDS | [HOVER CARDS](Shortcuts-and-Filters#hover-cards) |
| CHAT+ | [CHAT+](Shortcuts-and-Filters#chat) |
| NOTIFY | [Desktop notifications](Alerts#notify) (off by default) |

## LOOT ALERT

The lowest rarity that gets a notification. Click to step through the rarities: COMMON, RARE, EPIC, LEGENDARY, GODLY and BOSS UNIQUE (Season 2's).

## SOUNDS

Which alerts play a sound; see [Alerts](Alerts#sounds).

## BACKGROUND and MIST

The site's **[FX]** LOW turns all its effects down at once. These rows set the background mist on its own, and apply straight away:

- **BACKGROUND**:
  - **LIVE**: the site's moving mist.
  - **STILL**: the mist stands still. It's drawn again when the picture would change (the boss's phase or colour, your theme or highlight colour, the window's size), so it costs next to nothing.
  - **OFF**: no mist at all. It isn't drawn either, which saves the most work on slower computers.
- **MIST**, its colour:
  - **SITE**: the site's own colours, amber and then red in the later phases, or the boss's own colour.
  - **THEME**: the [theme's](#colour-and-theme) mist colour.
  - **HIGHLIGHT**: your highlight colour.
- **MIST**, its strength: **FAINT**, **NORMAL** (the site's) or **BRIGHT**.

## EFFECTS

Parts of the site's effects to switch off on their own, straight away:

- **NO SCANLINES**: no CRT scanlines and dark corners over the page.
- **NO DAMAGE NUMBERS**: no floating hit numbers over the boss. Loot and other callouts still show.

## KEYS

A reminder of the [shortcuts](Shortcuts-and-Filters#shortcuts).

## ADD-ONS

Other userscripts it found and themed (see [STATS THEME](Shortcuts-and-Filters#stats-theme)).

## LAYOUT

- **DEFAULT** puts everything back to how it started (your stats and settings stay).
- **BOSS FOCUS** collapses the left column.
- **TILE** arranges the open pop-out windows in a grid.
- **+ SAVE** stores your current layout (column sizes, section order and heights, pins and pop-out windows) under a name. **×** next to a saved layout deletes it.

Switching layouts reloads the page.

## BACKUP

**EXPORT** downloads all your toolkit settings, layouts and stats as a file; **IMPORT** loads one, for example in another browser. See [Saved Data](Saved-Data#backups).

## STORAGE

How much the toolkit keeps in your browser. **CLEAN UP** keeps only the last 5 boss graphs and 50 loot lines. **DROP N OTHER ACCOUNTS** (shown when other accounts have played in this browser) deletes their saved stats. See [Saved Data](Saved-Data).

## PERF

Which features take the most time, as milliseconds per minute over the last 5 minutes, plus the slowest single run. A few ms is nothing; hundreds means that feature is slowing the page, and switching it off under FEATURES should help. **[RESET]** starts counting again.

## HELP

**COPY DEBUG** copies details to paste into a bug report. See [Troubleshooting](Troubleshooting#reporting-a-bug).

## Other tabs

Colours, themes, filters and graph settings changed in one tab apply in your other open tabs straight away.

# The rest of the top bar

- Local time, and how long the page has been open.
- How long until the next **DAILY** reward, or **DAILY READY** while today's is waiting (with NOTIFY on, you get one reminder a day after it's waited 30 minutes).
- The account button shows your badges and name (between your PRESTIGE stars, if you have any) instead of [LOGIN].
- A warning such as **⚠ 2 OFF** if parts of the toolkit couldn't start; see [Troubleshooting](Troubleshooting#-n-off).
