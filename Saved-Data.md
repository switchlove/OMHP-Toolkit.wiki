## What's kept

Your layout, sizes, order, colours, feature choices, HP history, session, loot, boss log, records and the last 30 days of DAYS are saved in your browser's localStorage. Everything the toolkit keeps stays in your browser.

## Several accounts

Stats (session, DAYS, records, loot, chests, boss log, boss graphs and HP history) are kept per account. Log in as someone else and the toolkit packs the last account's stats away, brings out the new one's (or starts fresh), and reloads the page once. Layout, colours and settings are shared by every account.

The first account the toolkit sees after updating keeps the stats already saved. **[TOOLKIT]** → **STORAGE** → **DROP N OTHER ACCOUNTS** deletes the packed-away ones.

## Several open tabs

With the game open in more than one tab, one tab records the HP history and loot and the others show what it saves, so nothing is counted twice. If that tab closes, another takes over within about 15 seconds.

## Storage size

**[TOOLKIT]** → **STORAGE** shows how much the toolkit keeps. **CLEAN UP** keeps only the last 5 boss graphs and 50 loot lines.

If the browser's storage ever fills up, the toolkit cleans up by itself, and shows **STORAGE FULL** in the ⚠ warning if that still isn't enough.

## Backups

**[TOOLKIT]** → **BACKUP**:

- **EXPORT** downloads all your toolkit settings, layouts and stats as a `.json` file.
- **IMPORT** loads one, for example in another browser. It replaces what's there and reloads the page.

## What it sends

The toolkit changes how the page looks on your own screen and reads data the page already has. The only requests it makes are ones the site makes itself:

- RANKS and HISTORY, repeated while those panels are on screen,
- the boss's board for HOVER CARDS (at most every 30 seconds),
- the DAILY reward's timer,
- POLLS, VOTE ON BOSSES and TICKETS, checked every 3 minutes while the page is on screen so their tabs can [light up](Layout#tab-lights).
