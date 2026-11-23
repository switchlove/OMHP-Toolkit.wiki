## HP graph

An ASCII HP graph next to the boss art covers the boss's whole life since you first saw it, and is kept across reloads.

- Hover anywhere on it to see the time, HP, phase, players online, your damage and any world event at that moment.
- Click an entry in the legend under it to hide or show that part (fill, heals, phases, online, your damage, fog, events, kill estimate). Heals, online, your damage, fog and events are only listed once the graph has some.
- **[ALL] [1H] [15M]** zoom in on the recent part of a long fight.
- **[REPLAY]** plays the boss's history back from the start over 10 seconds (**[STOP]** ends it).
- **[VS LAST]** draws the previous boss's fight faintly over this one, lined up from its start, to see if this one is going faster.
- Players online and your own damage each have their own scale, shown on the right.

### What the marks mean

| Mark | Meaning |
|---|---|
| `-` `'` `.` | The HP line (sitting middle, low or high in its row) |
| `.` (dim, under the line) | Fill |
| `\|` | A drop (or heal) taller than one row |
| `^` | A heal |
| `:` (column) and `I` `II` `III`… across the top | A phase change, with the new phase's numeral |
| `~` | FOG: the HP was hidden here |
| `*` | Players online (scale on the right) |
| `+` | Your damage (scale on the right) |
| `=` along the bottom row | A world event, starting with its first letter (M for MERCHANT, and so on) |
| `:` (faint, past now) | The kill estimate, from the HP now down to 0 |
| `>` | The kill is further off than the graph shows |
| `,` | The previous boss's fight ([VS LAST]) |

Phase changes are drawn on top of everything but the HP line.

### Kill estimate on the graph

On the right of the live graph, a faint `:` line runs from the HP now down to 0 at the estimated kill. It uses up to half the width; a kill further off ends the line with `>` at the edge, and the axis says how long.

## ETA line

Under the HP: HP/min, everyone's DMG/min, HP healed and an estimated kill time from the last 5 minutes, with a range from what the last 1 and 15 minutes say, e.g. `DOWN IN ~39m (31–52m)`. It shows `MEASURING…` for the first half minute and `HOLDING` while the boss isn't losing HP.

## World events

World events (MERCHANT, STASH, HUNT...) run along the graph's bottom row as `=` marks starting with the event's first letter; hover one for its name. While an event is running, its name and time left lead the ETA line and the [tab title](Alerts#tab-title).

PICK THE BOSS (the vote for the next boss after a kill) runs on a dead boss, so it isn't counted as that boss's event. The winner's modifier (x2 HEALTH, NO CRITS...) shows next to its name in BOSSES instead, and pop-out windows drop under the vote screen while it's up.

## FOG

During the FOG event the site shows fake HP on screen. The toolkit uses the site's real data instead and never records the fake HP: the graph shades the FOG period with `~`, and the ETA line shows `FOG · ESTIMATE PAUSED`.

## BOSSES

The **BOSSES** section in the left column logs every boss you've seen (the last 100):

- how long it lasted while you watched, and whether you saw it die (KILLED) or not (LEFT),
- your damage and share,
- the most players online (PEAK) and HP healed,
- which world events it had, and its PICK THE BOSS modifier if it had one (`#212 NAME [ x2 HEALTH ]`),
- on hover: when you watched it and your damage, hits and time in each phase.

**[GRAPH]** opens a boss's HP graph in a window you can move, resize, zoom and replay. Graphs are kept for the last 20 bosses.
