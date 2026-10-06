# Placeholders and special values

Any field can reference mpv properties; they update on the fly when the property changes.

| Notation | Meaning |
|---|---|
| `[[property_name]]` | Property reference in any field (e.g. `tooltip=[[video-codec]]`) |
| `[[property??value]]` | Compare — the field resolves to `true`/`false`; in `active` it marks the button active while the property equals `value` |
| `[[property?!value]]` | Swap-default placeholder — marks the state for `swap-default` (see below); never marks the button active |
| `[[property!!values]]` | Value cycle — creates a custom `user-data/<property>` cycled through `values` (like `cycle-values`) |
| `?(f)` | Media file format label (uses `video_types` / `audio_types` / `image_types`) |
| `?(p)` | Resolution label (uses `resolution_mapping`) |
| `?(c)` / `?(c-)` | State cycle — shows the current state; as a `command` it cycles to the next / previous state |

## `[[property_name]]`

Plain reference. The field re-substitutes whenever the property changes.
Example: `tooltip=[[video-codec]]`, `badge=[[playlist/count]]`.

## `[[property??value]]` — compare

Live-checks the property: the field becomes `true` when `mp.get_property(property) == value`, else `false`.
Typically used in `active`:

```
state_1@icon=earbuds:active=[[audio-device??auto]]:tooltip=Audiodevice is auto
```

The button is active exactly while `audio-device` equals `auto`.

## `[[property?!value]]` — swap-default marker

This does **not** mark the button active (it resolves to `false` in `active` fields).
It marks the state as a swap target: sending

```
script-message-to ucm swap-default <value> <button_name>
```

promotes the matching state of the button to its default state (the contents of the default state are swapped, then the button is pushed to uosc).

Example — three audio-device states, each marked with its device id:

```
state_1@icon=earbuds:active=[[audio-device??auto]]:tooltip=Audiodevice is auto:command=script-binding uosc/audio-device
state_2@icon=speaker:active=[[audio-device??wasapi/{…}]]:tooltip=Audiodevice is speaker
state_3@icon=headphones:active=[[audio-device??wasapi/{…}]]:tooltip=Audiodevice is headphones
```

## `[[property!!values]]` — value cycle

Creates a custom `user-data/<property>` property (like mpv's `cycle-values`) and cycles it through `values` when the button is pressed.

- Only the property name goes in the placeholder — `user-data/` is prepended automatically. Writing `[[user-data/name!!values]]` would produce `user-data/user-data/name`.
- In an `active` field the button is active while the cycled value is in `active_truthy_values`.

Example:

```
state_1@icon=shuffle:active=[[uosc_shuffle!!no yes]]:tooltip=Shuffle:command=script-binding uosc/shuffle
```

## `?(f)` / `?(p)`

- `?(f)` — media file format label, derived from the file type/codec (uses `video_types` / `audio_types` / `image_types` for the label). Empty when no file is loaded.
- `?(p)` — resolution label from `resolution_mapping` (e.g. `1920x1080` → FHD). Needs a video with a resolution.

## `?(c)` / `?(c-)` — state cycle

- In any field: shows the current state name.
- As a `command`: `?(c)` sends `cycle`, `?(c-)` sends `cycle-back` (per `state_cycle_map`).

## `UCM_NIL`

The explicit-nil sentinel for field values (badge etc.) that should be cleared rather than inherited — see [Button configuration](Button-configuration.html#field-values-and-coercion). In JSON payloads (`set-button` / `set-buttons`) a `null` value is mapped to `UCM_NIL` automatically.
