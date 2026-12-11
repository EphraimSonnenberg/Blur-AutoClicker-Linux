# v3.10.3 | Linux Port

> [!IMPORTANT]
> This is a Linux build and as such will NOT work on Windows.

This release brings the Linux port up to upstream **v3.10.3**. See `CHANGELOG.md` for everything that changed upstream.

## New from upstream
- Seasonal snow effect from December 1 to January 31. It can be turned off under Settings > Appearance.
- A card for Anode, the upstream author's macro app, in the click points panel. It can be turned off in the settings.
- Dependency updates.

## Fixed on Linux
- Hotkeys no longer stop working after the kernel drops input events while a lock light (Num, Caps or Scroll Lock) is on.

## Requirements
- Add your user to the `input` group for full Wayland support: `sudo usermod -aG input $USER`, then log in again.

## Known limitations
- Stop zones and position picking need the cursor position, which Wayland only exposes over XWayland windows.
- The process list only sees X11 / XWayland windows.
