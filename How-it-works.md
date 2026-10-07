# How it works

Plain-language overview. The other pages cover the syntax.

## What is a state?

A normal uosc button is one icon. A **ucm button** is a small set of **states**, and a state is a complete look for the button: its icon, badge, tooltip and command.

Think of states like RPG loadouts: you don't equip every weapon at once — you switch to the set that fits the situation.

- One loadout for **music** (loop, shuffle), one for **anime** (subtitles, codec), one for **fullscreen** — ucm switches between them so the control bar always shows the buttons you need.
- Holding a modifier key (via [inputevent](https://github.com/natural-harmonia-gropius/input-event)) holds an alternate loadout; release the key and ucm reverts.
- The player itself can switch a button's state: a button that shows the current resolution, or that lights up while the audio device is `auto`.

The state shown when nothing else is active is the button's **default state**.

## Why placeholders?

Button fields can be static, but the player's situation changes while you watch: the codec, the resolution, shuffle on/off, which audio device is in use. Placeholders make fields **follow the player** instead of being hardcoded:

- `[[property]]` — the field shows the property's current value (a tooltip with the codec, a badge with the playlist count).
- `?(p)` — shows the current resolution as a label (FHD, 4K, …) instead of numbers.
- `?(f)` — shows the media format label.
- `[[property??value]]` — highlights the button (active) while the property equals `value`.

So a button can show *the current* resolution on its badge, light up when shuffle is on, or show which audio device is in use — no hardcoded values, no manual updates. See [Placeholders](Placeholders) for the full list.

## How switching happens

1. You define buttons and states in `ucm.conf` (or push them from another script).
2. ucm translates them and pushes them to uosc, where `button:<name>` renders them.
3. Something changes — a modifier key, a property, a script message — and ucm re-translates and pushes the new state.

The things that switch states or update fields:

- **Modifier keys** (inputevent) hold alternate states; releasing reverts (a short delay is built in).
- **`input.conf` keys** send `set` / `cycle` to jump or cycle states.
- **Auto-profiles** change the default state per situation (fullscreen, media type) — see [Per-profile button layouts](Profiles).
- **Other scripts** can read and change buttons anytime via script messages — see [Script messages](Script-messages).
- **Properties** — fields that reference a property update automatically when it changes.
