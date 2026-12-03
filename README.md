# Omarchy: Glassy blur turns Chromium/Electron menu shadows into a halo

Evidence for an Omarchy issue: with the Glassy bar (or Glassy windows) enabled,
right-click menus in Chromium and Electron apps show a blurry halo where their
drop shadow should be, and look shadowless.

## Before

![Before: blurry halo where the menu shadow should be](before.png)

## After

![After: clean shadow, no blur halo](after.png)

## Cause

- Chromium/Electron render context menus as Wayland `xdg_popup` surfaces and
  draw their own drop shadow into that surface with semi-transparent pixels.
- Omarchy's Glassy toggles load `default/hypr/glass.lua`, which enables
  Hyprland blur globally with `decoration.blur.popups = true`.
- Hyprland blurs those semi-transparent shadow pixels, producing a blurry halo
  instead of a shadow.
- Omarchy ships `decoration.shadow.enabled = false`, so there is no
  compositor-drawn shadow to compensate.

## Workaround (verified)

Add this at the end of `~/.config/hypr/hyprland.lua`, below
`require("default.hypr.toggles")`, so the Glassy toggle cannot override it:

```lua
hl.config({ decoration = { blur = { popups = false } } })
```

The Glassy bar still blurs through its own layer rules; only app popups stop
being blurred. `hyprctl reload` applies it live.

A milder alternative that keeps blur for near-opaque popups while skipping the
shadow's low-alpha pixels:

```lua
hl.config({ decoration = { blur = { popups_ignorealpha = 0.9 } } })
```

## System

- Omarchy 4.6.0rc3
- Hyprland 0.57.2

## References

- Hyprland #4282 — added `decoration:blur:popups_ignorealpha`
  <https://github.com/hyprwm/Hyprland/issues/4282>
- Hyprland #9374 — client-side shadow alpha gets blurred
  <https://github.com/hyprwm/Hyprland/issues/9374>
- Omarchy `default/hypr/glass.lua` — sets `popups = true` when Glassy is on
- Omarchy `default/hypr/looknfeel.lua` — `decoration.shadow.enabled = false`
