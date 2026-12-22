# Waybar Configuration

The Waybar setup here is heavily customized and managed through Home Manager. The main files are:
- `~/.config/waybar/config.jsonc` (Main bar configuration)
- `~/.config/waybar/style.css` (Main styling)
- `~/.config/waybar/trigger.jsonc` (Trigger bar configuration)
- `~/.config/waybar/trigger.css` (Trigger bar styling)

## Custom Behaviors

### Swipe to Hide / Show
The Waybar has a custom "swipe to hide" behavior. Swiping UP on the Waybar with the touchpad hides it. Swiping DOWN on the top edge of the screen brings it back.

*Note on Touchpad Scrolling*: With `natural-scroll` enabled for the touchpad (as set in Niri), a physical swipe UP becomes a `ScrollDown` event in Wayland and a swipe DOWN becomes a `ScrollUp` event. The Waybar bindings are swapped to match this.

#### How the Trigger Bar Works
Waybar does not capture scroll events while it is hidden. To work around this, a second transparent "trigger" bar (`trigger.jsonc` and `trigger.css`) sits 1-pixel high at the top of the screen. It listens for scroll events and sends a `SIGUSR1` signal (`systemctl --user kill -s SIGUSR1 waybar.service`) to toggle the main Waybar. Its CSS sets `min-width: 5000px` so it catches scroll events anywhere along the top edge.

### Nextcloud Calendar Integration
The native `clock` module does not sync with external calendars, so this setup adds a custom calendar module built on `vdirsyncer` and `khal`:
1. `vdirsyncer` runs in the background and syncs Nextcloud's CalDAV endpoint to `~/.local/share/calendars/nextcloud`.
2. `khal` provides the command-line calendar interface.
3. A custom script `~/.config/waybar/scripts/waybar-khal.sh` reads today's and tomorrow's events from `khal` and turns them into the JSON that Waybar shows as a tooltip.
4. Clicking the calendar module in Waybar opens `khal interactive` in a `ghostty` terminal.

The Nextcloud app password needs to be in `~/.config/nextcloud_caldav` for `vdirsyncer` to authenticate.
