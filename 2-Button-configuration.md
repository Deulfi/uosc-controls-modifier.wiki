Buttons are defined in `ucm.conf` as `button1` … `button15` (15 slots, gaps allowed).
Each button is a name followed by comma-separated states; each state is a name plus `@`-separated `key=value` fields separated by `:`.

```
# conf format: one line, states separated by commas, fields by @/:
button1=example,state_1@icon=list_alt:badge=1:active=true:tooltip=Files:command=script-message-to uosc open-file,state_2@icon=folder_open:tooltip=File Dialog:command=script-message-to uosc show-in-directory
```

The same button, pushed from another script, is the same data as a compact JSON table (see [Script messages](4-Script-messages)):

```lua
local button = {
    state_1 = {
        icon = "list_alt", badge = "1", active = true,
        tooltip = "Files",
        command = "script-message-to uosc open-file",
    },
    state_2 = {
        icon = "folder_open",
        tooltip = "File Dialog",
        command = "script-message-to uosc show-in-directory",
    },
}
mp.commandv('script-message-to', 'ucm', 'set-button', 'example', mp.utils.format_json(button))
```

You can name states anything — `state_1` / `state_2` is just a convention (numbers are easy to keep in mind).

Buttons are referenced in `uosc.conf` with `button:<name>`:

```
controls=button:alt_control_items,button:alt_control_loop,gap,fullscreen,gap,button:alt_format,gap,<video>button:alt_resolution
```

## Fields

All fields are optional; a state inherits missing fields from the button's **default state** (see *Fill-up*).

| Field | Meaning |
|---|---|
| `icon` | Material Design icon name ([picker](https://fonts.google.com/icons?icon.platform=web&icon.set=Material+Icons&icon.style=Rounded)) |
| `badge` | badge text; keep it short (use `gap` in uosc.conf to fix spacing) |
| `active` | makes the button active (white background) when its value is true |
| `tooltip` | hover text |
| `command` | command(s) executed on press; `command1;command2;...` — passed through to uosc |
| `hide` | hides the button (useful when you want to unhide it later via script) |

## Field values and coercion

**badge**
- `UCM_NIL` or `{}` → nil (badge hidden — explicit nil intent, survives fill-up)
- any other string is kept as literal badge text — including `"false"`, `"0"`, `""`
- automatically hidden when empty after substitution (e.g. `?(f)` with no file loaded)

**active**
- `"true"` / `true` → active; `"false"` / `false` → inactive
- other values are checked against `active_truthy_values` (anything not in the list = inactive)
- a `[[property]]` reference makes the button active while the property is truthy
- a `[[property??value]]` reference makes the button active while the property equals `value`

**hide**
- `"true"` / `true` → hidden; `"false"` / `false` → visible; other values preserved

## Fill-up (state inheritance)

States missing fields inherit them from the button's **default state** (the state mapped to `default` in `state_map`; without a `state_map`, the first state of the first button).

- Scalars are copied by value — states don't share references.
- To *clear* a field in a non-default state, set it explicitly to `UCM_NIL` / `{}` (for badge) or an explicit value — omission means "inherit".
- Buttons pushed via `set-button` are deep-copied, so the sending script's payload tables are never mutated.

## Global options (ucm.conf)

- **`state_map`** — `state:KEY` pairs, e.g. `state_map=state_1:default,state_2:MBTN_RIGHT,state_3:MBTN_MID`. `default` is the state shown normally; the other keys are inputevent modifiers (hold them to see that state). Without inputevent: `state_map=state_1,state_2,state_3`. Empty (`state_map=`): the first state of the first button becomes the default. Modifier keys are registered with inputevent automatically (when it is in use).
- **`state_cycle_map`** — the order states are cycled through by `cycle` / `cycle-back` / `?(c)`; by default it's the states from `state_map`, in order.
- **`resolution_mapping`** — `resolution:description` pairs for `?(p)` labels (empty by default — until you add mappings, `?(p)` shows the raw height like `1080p`).
- **`video_types` / `audio_types` / `image_types`** — file types used by `?(f)` (defaults built in).
- **`active_truthy_values`** — string values that count as true for `active` (default `yes,true,1,inf`).
- **`revert_delay`** — extra delay in ms before the buttons revert after an inputevent modifier key is released (added to the 300 ms base).
- **`supress_input_warnings_key`** — optional; if set, the inputevent binding for the `default` state uses this key instead of `default` (avoids an inputevent warning about the generic key).

## Notes

- Fields are separated by `:`, but the parser only splits at `:` followed by a known field name — commands containing colons (ports, UUIDs, `wasapi/{…}`) are safe.
- Buttons already have a default command fallback: states without a `command` get `command=noop`, so pressing them is a no-op ping instead of an undefined message.
