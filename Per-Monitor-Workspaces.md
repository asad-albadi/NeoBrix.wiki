# Per-monitor workspaces

NeoBrix can give every display its own local workspace set, similar to macOS:
each monitor presents local spaces `1` through `3`, `5`, or `10`, instead of
sharing one global row of numbers.

Hyprland workspace IDs are global internally. NeoBrix maps the local numbers to
separate IDs for each physical display and keeps that mapping in
`$XDG_STATE_HOME/neobrix/workspaces.json` (normally
`~/.local/state/neobrix/workspaces.json`). The state file is private (`0600`) and
uses the display make, model, serial and description rather than a connector
name, so a display retains its set through a dock or cable change where possible.

## Enable it

Open **Control Center** with `Super` + `X`, choose **Other**, then enable
**Per-monitor workspaces**. Select the required number of local spaces: **3**,
**5**, or **10**.

The option is off by default. With it off, NeoBrix retains the normal global
Hyprland workspace behavior.

After enabling or changing the space count, restart the NeoBrix session once if
you already had windows on legacy global workspaces. This lets Hyprland recreate
the persistent local sets cleanly on their displays.

## Controls

When enabled, these controls target the focused display's local set:

| Keys / gesture | Action |
|---|---|
| `Super` + `1`…`0` | Switch to local workspace 1–10 |
| `Super` + `Shift` + `1`…`0` | Move the focused window to a local workspace |
| `Super` + `Ctrl` + `←` / `→` | Previous / next local workspace |
| `Super` + `Ctrl` + `Tab` | Next local workspace |
| `Super` + mouse scroll | Previous / next local workspace |
| Workspace bar chip | Switch to that monitor's local workspace |

The workspace island on every monitor always labels its own spaces locally. For
example, two displays with five spaces each both show `1 2 3 4 5`, even though
their underlying Hyprland IDs differ.

`Super` + `Tab` remains the global “return to the last workspace” shortcut, and
`Super` + `Shift` + `,` / `.` still moves the current whole workspace between
monitors.
