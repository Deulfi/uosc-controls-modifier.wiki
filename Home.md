# uosc-controls-modifier (ucm)

Extends the uosc control bar so a single button slot can show several states and switch between them.

It lets you define buttons with multiple **states** and switch between them on events:

- Holding a modifier key ([inputevent](https://github.com/natural-harmonia-gropius/inputevent))
- Keys in `input.conf`
- Property observers — fields referencing `[[property]]` update on the fly
- Auto-profiles — e.g. different default buttons in fullscreen

## Requirements

- [MPV player](https://mpv.io/)
- [uosc user interface](https://github.com/tomasklaen/uosc)
- [inputevent](https://github.com/natural-harmonia-gropius/input-event) — optional, but recommended

## Installation

1. Copy the **`ucm/`** folder into your mpv `scripts` folder. MPV loads it as the script named **`ucm`**.
2. Copy **`ucm.conf`** into `script-opts` (MPV only auto-reads `script-opts/<script-name>.conf`).
3. Reference your buttons in `uosc.conf` with `button:<name>`.

## Getting started

1. Configure buttons in `ucm.conf` (the file starts with the full syntax and commented example buttons).
2. Map states to modifier keys with `state_map`.
3. Add `button:<name>` entries to `uosc.conf`.

## Pages

- [How it works](1-How-it-works) — what a state is, why placeholders exist (read this first)
- [Button configuration](2-Button-configuration) — conf syntax, fields, fill-up, global options, coercion
- [Placeholders](3-Placeholders) — `[[property]]`, `??` / `?!` / `!!`, `?(f)`, `?(p)`, `?(c)`, `UCM_NIL`
- [Script messages](4-Script-messages) — everything other scripts / input.conf can send, and the replies
- [Examples](5-Examples) — input.conf, other-script snippets, button injection
- [Per-profile button layouts](6-Profiles) — different button sets per situation (fullscreen, anime, music)
