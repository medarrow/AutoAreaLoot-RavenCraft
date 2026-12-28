# AutoAreaLoot

AutoAreaLoot automatically loots nearby corpses when it is safe to do so.

This is a merged fork of [Foulwerp/AutoAreaLoot](https://github.com/Foulwerp/AutoAreaLoot)
(the original) and [teogiampietro/AutoAreaLoot](https://github.com/teogiampietro/AutoAreaLoot)
(loots only out of combat), with extra safety for raids.

## What this fork changes

- Loots only out of combat by default, as teogiampietro's fork does. Turn on
  **Allow looting in combat** for the original's behavior. An existing choice
  from the original addon is kept.
- **Pause while I'm master looter** (on by default): no area looting while you
  are the master looter. With it off, a warning appears in chat and on screen
  whenever area looting is active while you have the role.
- **Master loot guard** (on by default): while the group uses master loot,
  nothing at or above the group's Loot Threshold is auto-looted, from corpses
  or chests, whoever the master looter is. See below.
- **Master looter: open bodies with roll loot** (on by default): after area
  looting, the addon opens each body that still holds items at or above the
  threshold, once, so you can hand them out. Loot addons such as RollFor then
  announce them as if you had clicked the body. Only for the master looter, out
  of combat and standing still, and not while area looting is paused.
- Doesn't start looting while a chest or other world object is under your
  cursor, or for one second after.

The addon only ever asks for creature corpses, never chests. But loot requests
name a slot, not a corpse, so one sent just as you open a chest could reach the
chest instead. These changes are there to avoid that.
The object check lowers the risk but can't stop a corpse walk that has already
started.

### Master loot guard

- Right-clicking a corpse or chest always opens the loot window, even with
  auto-loot on or the auto-loot key held. If your settings asked for auto-loot,
  the addon then takes the money and the items below the threshold. The window
  closes by itself when nothing is left in it.
- Area looting takes money and the items below the threshold, and leaves the
  protected items on the corpses. It relies on the server for that, which
  refuses to hand out protected items from corpses under master loot. It first
  looks without taking anything, and skips corpses when only protected items
  are left.
- If the threshold was lowered while you were in the group, older corpses may
  not be protected by the server. If one in reach could hold such an item, all
  of them are left for you to open by hand.
- **Master loot: auto-loot money only** protects items of every quality, also
  when the threshold option is off. `/aal master off` turns both off. Area
  looting then leaves all corpses in reach alone if one of them holds an item
  or can't be read.
- Other addons' calls to `C_Loot.LootAllCorpses` are refused while it is active.
- It never applies while you're solo or the group uses another loot method, such
  as free for all. Then everything is looted as usual.
- It works even when **Loot enabled** is off.
- It doesn't change another addon's own master loot features, such as RollFor's
  auto-loot list, or items you click yourself.

Addons can ask `AutoAreaLootAPI.GetOpenedBody()` for the `guid, name` of the body
behind a loot window that this addon opened; it returns nil for other windows.
If `RollForAPI.IsRolling()` exists and returns true, the next body waits until the
roll is over.

Taking money and items from the window needs SuperWoW. Without it, the window
just stays open. Controlling the client's auto-loot needs SuperWoW or a
ClassicAPI version with `C_AutoLoot`.

## Behavior

- Loots nearby corpses when an NPC death event fires
- Ignores Nampower death events whose units are clearly beyond loot range
- Individually configurable death and movement-stop triggers
- Optional in-combat looting, off by default
- Coalesces blocked triggers into one pending loot pass
- Runs one final pass after combat when a combat-time trigger occurred
- Avoids interrupting manual loot windows
- Preserves new death requests received during an active loot walk
- Coalesces same-area movement stops into the active walk, while preserving one
  follow-up after moving into a new loot area even if the active walk succeeds
- Limits same-area movement-stop scans to one every 0.5 seconds, but permits an
  immediate scan after moving at least five yards into a new loot area
- Waits 0.15 seconds after movement stops and cancels the attempt if movement
  resumes; death requests received while moving remain queued for that stop
- Detects actual player speed so RMB strafing, jumping, and other displacement
  are not dependent on forward/back movement events
- Uses a bounded latency-adjusted settling period after successful walks,
  avoiding rescans while loot is still being delivered
- `/aal` opens a small settings panel with enable, death, movement-stop, combat and master looter toggles, and the version number
- `/aal why` opens a window that explains what the addon is doing right now, what
  holds it back and what it did last, and why
- `/aal log` opens a compact, scrollable session loot log
- `/aal debug` opens a bounded, copyable diagnostic trace without flooding chat
- Confirms item loot from the player's localized loot messages and filters it against the corpse scan
- Uses corpse GUIDs to prevent repeated scans from creating duplicate live
  loot-confirmation expectations
- Shows money totals and optionally combines matching item rows
- Shows the newest 500 loot events first with timestamps when rows are uncombined
- Keeps timestamps aligned in a fixed column and shows item tooltips on hover
- Keeps full-session combined item totals and money totals independently of
  the recent-event display limit
- Reuses only the visible loot-log rows and defers redraws while the log is closed
- Supports resizing the loot log down to a compact minimum size
- Remembers the loot log's size and screen position
- Can optionally open the loot log automatically on login or `/reload`
- Automatically uses a built-in pfUI theme when pfUI is loaded
- Slash commands can still enable, disable, or report the addon status

## API requirement

AutoAreaLoot requires the `C_Loot.LootAllCorpses` function provided by the ClassicAPI DLL. It checks for that function at runtime and displays a chat message if it is unavailable.

Nampower is optional. When its `UNIT_DIED` event is available, the addon uses it; otherwise it falls back to `CHAT_MSG_COMBAT_HOSTILE_DEATH`.

## Installation

1. Download `AutoAreaLoot.zip` from the
   [latest release](https://github.com/medarrow/AutoAreaLoot-RavenCraft/releases/latest).
2. Delete the old `Interface/AddOns/AutoAreaLoot` folder. Your settings are in
   the `WTF` folder and are kept.
3. Extract the ZIP into `Interface/AddOns`.

The folder must be named `AutoAreaLoot`, or the addon won't load. The "Source
code" downloads and the green **Code** button use a different folder name, so
rename the folder if you use those. `/aal version` shows the version that is
running.

Or in the launcher, choose **Add Addon from Git** and use:

```text
https://github.com/medarrow/AutoAreaLoot-RavenCraft.git
```

## Commands

```text
/aal on
/aal off
/aal status
/aal why
/aal version
/aal master on
/aal master off
/aal master threshold
/aal master all
/aal log
/aal debug
/aal debug off
/aal debug clear
```

Typing `/aal` without an argument opens or closes the settings panel.
The debug window records precise trigger, scheduling, ClassicAPI scan, and loot
confirmation steps. Choose **Select All** to pause capture and select the trace,
then press `Ctrl+C` to copy a report.
