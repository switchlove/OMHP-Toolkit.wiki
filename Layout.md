## Columns

- Three columns: feed/chat/messages | boss | side panels. Under 1300px wide, the left column moves below everything else.
- Drag the gaps between columns to resize them. Double-click any drag handle to reset it.
- The boss column and the right column stay pinned in view while you scroll.
- Hides clutter: the duplicate MESSAGES heading, the key hints and the footer (the site's error line stays).

## Left column

The left column holds the **ATTACKS**, **CHAT**, **MESSAGES**, **LOOT** and **BOSSES** sections. Each one:

- collapses with **[-]** / **[+]** on its header,
- moves up or down with **▲** / **▼**,
- pops out into a floating window with **⧉**,
- resizes by dragging its bottom edge (double-click the edge to reset).

CHAT stays in its section: the site's own [ POP OUT ] is hidden there (use **⧉** instead), and a chat the site had popped out comes back.

ATTACKS and CHAT also have **FILTER** (see [Shortcuts and Filters](Shortcuts-and-Filters)). LOOT is described under [Fight](Fight#loot), BOSSES under [Boss](Boss#bosses).

## Right column

- The [flat tab bar](#flat-tab-bar) (below).
- **[PIN]** keeps the open panel above the others. Pin up to three, stacked, each with:
  - its own **[UNPIN]**,
  - a line under it you can drag to resize it (double-click to reset),
  - **[_]** to fold it down to its name (remembered), so the others get its room. Click the name or **[+]** to open it again.
- A folded pin keeps updating, and its name lights up when something changes. It clears when you open the pin again.
  - TICKETS, POLLS and VOTE show **· N NEW** for new tickets, polls or ballots. They count only what's in your view, so the site's own HIDE toggles in TICKETS apply.
  - They show **· UPDATED** when a ticket changes status, a poll ends or a ballot moves to YOUR VOTES.
  - Other panels show **· UPDATED** when new text appears in them. Changing numbers and times don't count.
- **[POP OUT]** opens the open panel in a floating window.
- [PIN] and [POP OUT] sit at the right of the tab bar's first line.
- BAG's loot-box cards are smaller, so more fit across the right column, and they're in the same order as SHOP (**BOX ORDER** in FEATURES).
- CLAN's MEMBERS list folds away with **[-]** / **[+]** on its heading, and stays folded until you open it again.
- In DESIGN (the ASCII BOSS FORGE), YOUR SUBMISSIONS and YOUR BOSSES fold the same way, each with **[-]** / **[+]** on its heading.
- Also in DESIGN, a **LINES** slider next to the site's **[ GRID ]** sets how strong the drawing grid's lines are, from gone to strong, and is remembered. Clicking [ GRID ] (or double-clicking the slider) goes back to the site's own faint or bright grid.
- PROFILE's and INVENTORY's LEVEL rows add how far you are through the current level after the XP, e.g. `29 (1,349,994 / 1,417,683 XP) 54.6%`. It's counted from where the level started, like INVENTORY's bar, and rounded down.
- INVENTORY's LEVEL UNLOCKS folds down to its heading with **[-]** / **[+]** (hover [+] to see what's next). GAME → HELP → [ LEVEL UNLOCKS ] still shows the whole list.
- YOUR EQUIPMENT gets a **HIDE** row under its RARITY / EFFECT / SORT: one button per rarity, each with how many are in the list, to hide any mix of them at once (the site's RARITY only shows one). The heading adds **· N HIDDEN**. Both are remembered.
- RANKS (every 30 seconds) and HISTORY (every minute) reload while they're on screen (open, pinned or popped out), instead of only when you open the tab.
- POLLS gets HIDE and SORT rows under the site's own filter, like TICKETS has (see [POLLS](#polls) below). The rows in both panels line up on the left, one under the other.
- CHALKBOARD's [ FULL SIZE ] covers the whole page, pinned column, pinned panel or pop-out window alike.

### Flat tab bar

With **FLAT TABS** in FEATURES on, the right column's menus open out into one bar. Each section of the site's menu (WORLD, YOU, LEADERBOARD, GAME) is a line of buttons, so every unlocked tab is one click away.

- Long names are shortened: ACHIEVEMENTS shows as ACHIEVE, HALL OF FAME as FAME, CHANGELOG as CHANGES, THE DIG as DIG, SPREAD THE WORD as SHARE, ANNOUNCEMENTS as NEWS, DESIGN A BOSS as DESIGN, VOTE ON BOSSES as VOTE, CREATE EMOTES as EMOTES and CHALKBOARD as CHALK.
- COMMUNITY's tabs join the GAME line.
- **HELP ▸** stays a dropdown at the end of the GAME line. It holds the site's help pages, RARITIES and ODDS, and the outside links: DISCORD, WIKI, PRIVACY, TERMS and BUY ME A COFFEE. CHANGES sits on the line itself. The list closes when you pick something, click elsewhere or press Esc.
- A section with nothing unlocked stays hidden, and a running event's countdown (THE DIG's, for example) sits in the line next to its tab.

### Tab lights

A tab with something new in it shows in your highlight colour, in bold, until you open it. If you've picked a ping colour in the site's GAME → SETTINGS (anything but the default grey), it uses that instead. An unread NEWS post flashes rainbow, as the site does it. That covers CHANGES, ACHIEVE (achievements to claim) and:

- **POLLS** and **VOTE**: new polls and boss ballots. The site only checks for these when the page opens, so the toolkit checks again every 3 minutes while the page is on screen (not while that panel is open, so it isn't redrawn under you).
- **TICKETS**: keeps the site's own stars for tickets filed since you last opened it, purple for features still in their vote and red for issues (**TICKETS \*2 \***).

With the site's own pings switched off (GAME → SETTINGS), the tabs are dimmed instead of lit.

### POLLS

POLLS gets two rows of buttons under the site's own **[ ALL ] [ NOT VOTED ] [ VOTED ]** filter, which picks voted or not. Both rows are remembered.

- **HIDE**: **ENDED** (polls that passed or failed), **SKIPPED** (the ones you hid with the site's [ SKIP ]) and **FROM TICKETS** (polls that came from a player's ticket). Each shows how many polls it covers. ENDED is on to start with. If everything is hidden, the panel says so.
- **SORT**: **NEWEST** (the site's order, and the default), **ENDING SOON** (open polls ending soonest first, then the ended ones) or **MOST VOTES**. The site only shows a poll's vote count once you've voted or skipped it, or it has ended, so open polls you haven't voted on go last.

## Floating windows

- Drag the title bar to move a window, and the bottom-right corner to resize it.
- **[_]** minimises it to its title bar, and the slider fades it (30% to 100%).
- **[DOCK]** puts the panel back where it came from.
- Several can be open at once. They snap to the screen's edges and to each other while you drag; hold **Shift** to place one freely.
- **TILE** (in [TOOLKIT] → LAYOUT) lays them all out in a grid over the right two-thirds of the screen.
- Windows that were open when you left reopen where they were.
- DESIGN's drawing grid scales up to fill its window.

## Saved layouts

Column sizes, section order and heights, collapsed sections, pins and pop-out windows make up a layout. **[TOOLKIT]** → **LAYOUT** switches between them; see [Toolkit Menu](Toolkit-Menu#layout).
