# Script messages

`ucm` registers script messages that can be triggered from `input.conf`, other scripts, or uosc button commands.

## For `input.conf` / general use

| Message | Effect |
|---|---|
| `set` statename | All buttons with the given state show it; writes the current-state index to `user-data/ucm_currstate` |
| `cycle` | Next state per `state_cycle_map` (writes `ucm_currstate`) |
| `cycle-back` | Previous state (writes `ucm_currstate`) |
| `set-default` statename | Marks a different state as the default; the new default moves to cycle position 1 (modifier-key bindings are not re-registered) |
| `revert-default` | Restores the original default state (the one from startup) |

```
ctrl+1    script-message-to    ucm    set    state_1
ctrl+3    script-message-to    ucm    cycle
ctrl+4    script-message-to    ucm    cycle-back
```

## For other scripts

Recipient is the **calling script's name**; replies arrive back as `receive-<message>` with the recipient as first argument.

| Message | Effect |
|---|---|
| `get-buttons` recipient | All buttons as a JSON map (`receive-buttons`) |
| `set-buttons` buttons_json | Sets all buttons (JSON map `button_name` → `{state_name → fields}`) |
| `get-button` recipient button_name | One button as JSON (`receive-button`) |
| `set-button` button_name button_json | Sets one button (`receive-button` reply with the button name) |
| `get-state-map` recipient | The current `state_map` as JSON (`receive-state-map`) |
| `set-state-map` new_map | Sets the `state_map` (`state:KEY,…`), re-parses new states and re-registers the inputevent bindings |
| `get-cycle-states` recipient | The `state_cycle_map` as JSON |
| `set-cycle-states` new_states | Sets the `state_cycle_map` |
| `update-button` button_name | Re-translates one button (should be automatic; manual fallback) |

### `swap-default` value button_name

Promotes the state whose field carries `[[<prop>?!value]]` (the `?!` placeholder) to the button's default state. See [Placeholders](Placeholders.html#property-value--swap-default-marker).

### `cycle-prop-values` property

Cycles a `user-data/<property>` value-cycle property through its values (registered per button that uses a `[[property!!values]]` placeholder).

## Details and caveats

- **Compact JSON** — script-message arguments are split on whitespace, so JSON payloads must be compact (no spaces). `mp.utils.format_json` output qualifies; pretty-printed JSON does not.
- **`set-button` deep-copies** its payload before fill-up, so the sending script's tables are not mutated; unknown state names are logged, not silently dropped.
- **`set-state-map`** makes new state names reachable by `set` / `cycle` immediately (it re-parses states); unlike `set-default`, it does re-bind the inputevent keys.
- **`set`** maps the state to a `ucm_currstate` index (position in the cycle map) — `?(c)` displays it.
- **Waiting for readiness** — a script that drives `ucm` should wait for the `ucm_ready` broadcast before sending `set-state-map`, and for `ucm-refresh-done` before relying on button round-trips. See `examples/ucm_inject_buttons.lua` for the full pattern.

## Example

Other script setting the state map and reading a button:

```lua
mp.commandv('script-message-to', 'ucm', 'set-state-map', 'state_1:default,state_2:MBTN_RIGHT,state_3:MBTN_MID,state_2:x')

mp.commandv('script-message-to', 'ucm', 'get-button', script_name, 'alt_cycle')
mp.register_script_message('receive-button', function(name, json)
    print("name:", name, "json:", json)
end)
```

Changing a button's content via key (input.conf, compact JSON):

```
ctrl+7 script-message-to ucm set-button new_button {"state_1":{"icon":"play_arrow","tooltip":"Play","command":"set pause no"},"state_2":{"icon":"pause","tooltip":"Pause","command":"set pause yes"}}
```
