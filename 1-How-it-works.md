Plain-language overview. The other pages cover the syntax.

## What is a state?

A normal uosc button has one fixed icon and one fixed command. A **ucm button** has several **states** — each state is a complete look for the same button slot: its own icon, badge, tooltip and command, plus whether the button is active or hidden. The button shows its **current state**; the state shown when nothing else applies is the **default state**.

Why bother: the control bar only fits so many buttons, and you rarely use every action at once. ucm lets you

- put **several similar actions on one button** — the main one on the face, the rarer ones revealed when you need them,
- let a button **follow the player** — current resolution, current audio device, loop/shuffle on or off,
- show a **different set of buttons per situation** — fullscreen, music, anime (hide the buttons you don't need, keep the bar minimal).

## Switching states

- **Keys** (the basic way — no extra tools needed) — a key in `input.conf` sends `set <state>` or `cycle` to ucm; the button shows that state and stays there.
- **Modifier keys** (needs [inputevent](https://github.com/natural-harmonia-gropius/input-event)) — hold a modifier (e.g. right mouse button) and the button shows the state mapped to it; release and it reverts to the default (short delay).
- **The player itself** — a field can reference an mpv property and updates automatically when it changes (a badge with the resolution, a button active while loop is on).
- **Other scripts** — can read and change buttons anytime via script messages — see [Script messages](4-Script-messages).

## Real examples (the commented buttons in ucm.conf)

- **Sibling actions** — `alt_previous` / `alt_next`: previous *track* on the face of the button, previous/next *chapter* behind the modifier key. Same for `alt_control_items`: playlist, open file, file dialog — three actions, one button.
- **Following the player** — `alt_control_loop` is active exactly while `loop-playlist` is on; `alt_resolution`'s badge shows `?(p)` (the current resolution) and its tooltip the exact `w x h`; `alt_format` shows the media format and the codec.
- **Audio device** — `audiodevice_button` has one state per device and is active while that device is in use; a script can promote a state so the button always shows the device you're listening on.
- **Fullscreen** — a button can carry a dedicated `fullscreen` state (`alt_control_items` has one), and auto-profiles switch the default state per situation — see [Profiles](6-Profiles).

## Why placeholders?

Button fields can be static, but the player's situation changes while you watch: the codec, the resolution, loop/shuffle on/off, which audio device is in use. Placeholders make fields **follow the player** instead of being hardcoded:
- `[[property]]` — the field shows the property's current value (a tooltip with the codec, a badge with the playlist count).
- `?(p)` — shows the current resolution as a label (FHD, 4K, …) instead of numbers.
- `?(f)` — shows the media format label.
- `[[property??value]]` — highlights the button (active) while the property equals `value`.

So a button can show *the current* resolution on its badge, light up when loop is on, or show which audio device is in use — no hardcoded values, no manual updates. See [Placeholders](3-Placeholders) for the full list.
