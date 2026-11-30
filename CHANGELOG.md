# Changelog

English | [简体中文](CHANGELOG.zh-CN.md)

Every release is also on the [GitHub releases page](https://github.com/shiqkuangsan/claude-mod-usage-statusbar/releases). Update an installed copy with `claude plugin update usage-rings@claude-mod-usage-statusbar`, then `/reload-plugins` or a new session.

## 0.9.0 (2026-11-30)

- **`/rings` lists its subcommands as you type** (terminal only: the desktop app's prompt box does not offer a mod's suggestions): as `/rings` is typed (from `/rin`), and again as a subcommand's first letters are typed after it, the typeahead shows each subcommand with what it does; once one is chosen, it lists the values it takes (`tiles`/`minimal`, the parts, the themes, the color slots), in the band's language.
- `/rings help` now lists every command by group (basics, layout and look, what the band shows, new sessions), each with what it takes and what it does in two columns, then the parts, themes and color slots. Any word `/rings` does not know answers the same list, and the hint after the command name starts with `help`.

## 0.8.0 (2026-11-25)

- **Rings answer the pointer** in the desktop app: point at a ring's colored arc and the arc lifts, thickens and glows in its color, then settles back when the pointer leaves. Only the arc reacts: the grey track, the pace tick and a grey ring (a saved reading) stay as they are. The area that picks up the pointer is wider than the arc and covers at least 8% of the ring, so a short arc is easy to hit.
- While the arc is lifted, the 5h and 7d rings show where usage stands against the pace tick: a bright line along the stretch used ahead of time, or a faint trace of the room left before the tick. The figure inside switches to what is left (`40% left`).
- Each ring's frame is a few pixels wider, to leave room for the hover; the ring itself keeps its size. VS Code draws the rings as images, so hovering does nothing there; the terminal is unchanged.

## 0.7.1 (2026-11-06)

- Fixed: ctx compacted at about 90%, as it measured against the auto-compact window, which compaction never fills. It now measures to the point where auto-compact starts, so 100% is the moment it compacts (`163k / 367k` reads 44%, not 41%). It now reads higher than the session rail and `/context`. The ring's description names the auto-compact window and the model's window.

## 0.7.0 (2026-10-29)

- The `/rings settings` pane names the installed version at its foot (`usage-rings 0.7.0`), or `usage-rings dev` for a working copy.

## 0.6.2 (2026-10-29)

- A fresh session's rings from the last saved rate-limit reading are now grey and marked `last reading`, with no pace tick or forecast, until the session's first response brings its own. That reading may come from another session signed in to another account.
- The README notes that the mod cannot tell accounts apart: sessions sharing one config folder share their totals; a separate `CLAUDE_CONFIG_DIR` per account keeps them apart.

## 0.6.1 (2026-10-27)

- The forecast (`full ~…` and its amber ring) is now off by default: the pace tick already shows a window running ahead of its time, and early in a window the forecast swung on and off. `/rings show forecast` turns it back on.
- Saved settings keep the choice they hold: a band whose settings were saved before this release still shows the forecast until `/rings hide forecast`.

## 0.6.0 (2026-10-27)

- **ctx measures to auto-compact**: the ring now reads against the auto-compact window, as the session rail and `/context` do, and its second line says how many tokens are left before compaction (`204k to compact`). The ring's description keeps the used tokens, the compaction point and the model's window.
- `/rings ctx compact|model` or the settings pane's Context select switches back to the model's whole window (`163k / 1M`). With auto-compact off, ctx measures against the model's window either way.
- The settings pane groups the parts as rings, ring details, spend and speed.

## 0.5.0 (2026-10-26)

- **Totals scope**: today and month total every session (`all`, the default) or this session alone (`session`). Switch with `/rings scope all|session` or the settings pane. The figures now say whose they are: `all: today $… · mo $…` or `session: today $… · mo $…`.
- Month totals now count a session begun this month in full, from its first message, as today already did for a session begun today; one begun earlier counts from when the mod first saw it that month. Both scopes add up the same per-session figures, so `all` is never below `session`.
- Removed the `session-today` part added in 0.4.0; the session scope shows the same figure.

## 0.4.0 (2026-10-26)

- The session's figure is marked `session`, so it reads apart from today's and this month's totals, which cover every session. A session left open for days shows its whole cost there, while today counts only this day.
- New part `session-today`, off by default: this session's own spend today. `/rings show session-today` or the settings pane turns it on.

## 0.3.2 (2026-10-26)

- Fixed: today's and this month's spend left out what a session had spent before the mod loaded in it, so after an install, an update or a reload they could read far below the sessions' own figures. A session begun today now counts from its first message, whenever the mod loaded; one begun on an earlier day counts from when the mod first saw it that day.
- Each session's figure for a day is now recorded as one total rather than added to, so a reload or a resumed session cannot count the same spend twice.
- On the day of this update, today's figure starts from the sessions' own totals; the older ledgers still count for earlier days of the month.

## 0.3.1 (2026-10-26)

- Fixed: with several sessions open, a band's today and month figures stayed where they were until that session spent again; every band now picks up the other sessions' spend within a minute.
- Fixed: two sessions spending at the same moment could overwrite each other's addition to today's and this month's totals. Each session now keeps its own figure and the band sums them. Totals recorded by 0.3.0 carry over.

## 0.3.0 (2026-10-26)

- **Per-surface default visibility**: new sessions show the band in the desktop app and hide it in the terminal; VS Code and mobile follow the desktop choice.
- `/rings default desktop|terminal on|off` changes those defaults, `/rings default` alone shows them, and the settings pane has a toggle for each.
- `/rings` still hides or shows the band in the current session, and a plugin reload keeps that choice.
- A hidden band keeps counting spend, so today's and this month's totals include every session.

## 0.2.0 (2026-10-26)

- **Layouts**: `tiles` (default), each ring with a two-line label sized to fit beside the desktop prompt box, and `minimal`, the rings and leading figures only.
- **Pace tick** on each limit ring marking how much of the window's time has gone by; in the terminal an arrow (`▲` ahead of pace, `▽` behind).
- **Forecast**: when a window's average rate would use it up before it resets, the tile says `full ~1h57m` and the ring turns amber.
- **Output speed**: live tokens per second while a response streams, exact once it ends; optional cache hits and time to first token.
- Optional per-turn and per-hour spend.
- **Settings**: `/rings settings` pane and `/rings mode | lang | show | hide | theme | color | reset` commands; every part can be switched on or off.
- **Themes** `default`, `ocean`, `grape`, `mono`, and per-slot color overrides.
- **English and Chinese** (English by default); a Chinese README.
- Fixed: the rings no longer flash when the band redraws during a response, and the speed figure redraws at most once a second.

## 0.1.0 (2026-10-26)

- First release: a band above the prompt with ring gauges for context, the 5h and 7d limits, any per-model weekly limit, and spend for the session, today and this month.
- SVG rings in the desktop app, `○ ◔ ◑ ◕ ●` glyphs in the terminal.
- `/rings` hides or shows the band.
