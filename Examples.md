# Examples

## `state_map` variations (ucm.conf)

```
# with inputevent — modifier keys hold the alternate states
state_map=state_1:default,state_2:MBTN_RIGHT,state_3:MBTN_MID
# without inputevent — states are cycled/switched via script messages only
state_map=state_1,state_2,state_3
# without both — the first state of the first button becomes the default
state_map=
```

## Toggle between states without modifier keys (input.conf)

```
ctrl+1    script-message-to    ucm    set    state_1
ctrl+2    script-message-to    ucm    set    state_2
ctrl+3    script-message-to    ucm    cycle
ctrl+4    script-message-to    ucm    cycle-back
```

## Different default buttons in fullscreen vs. windowed mode (mpv.conf)

Useful when you use modifier keys — the default state changes per mode and reverts with the modifier:

```
[fullscreen-profile]
profile-cond=(function()if get("fullscreen") then mp.commandv("script-message-to", "ucm", "set-default","fullscreen") return true end end)()

[windowed-profile]
profile-cond=(function() if not get("fullscreen") then mp.commandv("script-message-to", "ucm", "revert-default") return true end end)()
```

## uosc.conf controls with example buttons

```
controls=button:alt_control_items,button:alt_control_loop,gap,fullscreen,gap,button:alt_format,gap,<video>button:alt_resolution
```

## Interaction from other scripts

Setting the state map (wait for `ucm_ready` first — see the inject example below):

```lua
mp.commandv('script-message-to', 'ucm', 'set-state-map', 'state_1:default,state_2:MBTN_RIGHT,state_3:MBTN_MID,state_2:x')
```

Reading a button (reply arrives as `receive-button`):

```lua
mp.commandv('script-message-to', 'ucm', 'get-button', script_name, 'alt_cycle')
mp.register_script_message('receive-button', function(name, json)
    print("name:", name, "json:", json)
end)
```

## Changing a button's content via key (input.conf)

Compact JSON (no spaces — script-message args split on whitespace):

```
ctrl+7 script-message-to ucm set-button new_button {"state_1":{"icon":"play_arrow","tooltip":"Play","command":"set pause no"},"state_2":{"icon":"pause","tooltip":"Pause","command":"set pause yes"}}
```

## Programmatic button injection (other script)

The working reference is [`examples/ucm_inject_buttons.lua`](https://github.com/Deulfi/uosc-controls-modifier/blob/main/examples/ucm_inject_buttons.lua). Key points:

1. Wait for the **`ucm_ready`** broadcast before sending `set-state-map` — messages sent during script load arrive before ucm registered its handlers and are dropped.
2. Push buttons with `set-buttons` (compact JSON), and wait for **`ucm-refresh-done`** before reading the buttons back.
3. State names pushed by the script automatically become reachable by `set` / `cycle` — `set-state-map` re-parses states.

```lua
local mp_utils = require('mp.utils')

mp.register_script_message('ucm_ready', function()
    mp.commandv('script-message-to', 'ucm', 'set-state-map',
        'state_1:default,state_2:MBTN_RIGHT,state_3:MBTN_MID')
    -- push buttons here (set-buttons), compact JSON
end)
```

## Sponsorblock-style plugin

A minimal script that manages a ucm button itself: on `ucm_ready` it pushes the initial button (hidden), and on each `update-icon` message from the sponsorblock script it updates the icon, the badge (segment count) and pushes the button again via `set-button`.
