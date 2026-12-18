# Notch Liquid Hover

![Notch Liquid Hover: the notch's top edge swells up under the pointer and follows it along the taskbar](media/preview.gif)

**[Download the full 22-second showcase (MP4, 8.9 MB)](https://github.com/Frozt-src/notch-liquid-hover/raw/main/media/notch-liquid-hover-showcase.mp4)**

*Real recording of the mod running on Windows 11. The icons are neutral placeholders; you will see your own apps.*

A [Windhawk](https://windhawk.net/) mod that adds a liquid hover effect to the **NotchDock** taskbar theme.
Point at an icon and the notch's top edge swells up under it like the surface of a liquid, glides with the
pointer from icon to icon, and sinks back with a soft spring when the pointer leaves. At either end of the
row the notch's curved slope lifts with it, and the icons ride up and down on the surface. Click an icon and
the surface dips, springs back and sends a ripple running out along the notch; sweep the pointer fast and
the swell leans into the motion. When an app asks for attention, the surface breathes over its icon and
then settles into a low swell until you look. The notch around the clock and system icons rises and
ripples too.

Since 0.8.0 window previews are part of the same liquid. A preview swells out of the bar as a drop, stretches
up into its shape and stays joined to the bar by soft feet; move to another icon and it stretches across;
leave, and it sinks back in and sends out a ripple.

The showcase above was recorded with version 0.5.0, before the ripple, the riding icons, the attention swell
and the liquid previews were added.

## Get the whole look in one step

The **[NotchDock pack](pack/README.md)** is one file that Windhawk 2.0 beta imports
(**Settings > Backup & restore > Import...**). It installs and switches on Windows 11 Taskbar Styler with
the full NotchDock theme and its app glyphs, this mod, and the animated Start Orb, with the settings they
are meant to run with. On Windhawk 1.x, follow the manual steps further down.

## Status

- **Not in the Windhawk catalog yet.** For now it is installed with the pack above or from the source in
  this repository.
- **The NotchDock theme is ready to use from this repository**: see [`theme/`](theme/README.md). Its notch
  images are hosted here, so it draws correctly now. It is also awaiting review in the
  [Windows 11 Taskbar Styling Guide](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/pull/729);
  the copy here does not depend on that.

## Requirements

- [Windhawk](https://windhawk.net/)
- [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) with the
  [NotchDock theme](theme/README.md) applied. Without the theme this mod does nothing: it checks for the
  NotchDock notch shape and stays idle on any other taskbar, so it is safe to leave enabled.
- A taskbar at the bottom of the screen.
- Optional: [Taskbar Dock Animation](https://windhawk.net/mods/taskbar-dock-animation) for icon
  magnification; the two work together.

## Install the theme

1. In Windhawk, install [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler).
2. Open its settings, switch to textual mode, and paste the theme YAML from
   [`theme/README.md`](theme/README.md#manual-installation). Save.

## Install from source

1. In Windhawk, create a new mod.
2. Replace the template with the contents of [`notch-liquid-hover.wh.cpp`](notch-liquid-hover.wh.cpp).
3. Compile the mod and enable it.

## Clicks go through

The bulge rises a few pixels above the taskbar. Where a maximised window reaches down to the taskbar, that
part of the bulge is drawn in a thin overlay above the window. The overlay is shown only while the bulge is
up, and the mouse does not see it: clicks land on the window underneath.

## Settings

| Setting | What it does | Default |
|---|---|---|
| App notch > Swell under the pointer | Raises the surface under the pointer on the notch that holds the apps | On |
| App notch > Width | Width of the raised stretch, in pixels (60 to 400) | 168 |
| Clock notch > Swell under the pointer | The same for the notch around the clock and system icons | On |
| Clock notch > Width | Width of the raised stretch, in pixels (40 to 300) | 120 |
| Height | How far the surface may rise, in pixels (2 to 24) | 8 |
| Effects > Liquid window previews | Previews grow out of the bar and sink back into it; off gives Windows' own movement | On |
| Effects > Liquid motion | The dip and ripple on a click, and the lean on a fast sweep | On |
| Effects > Icons ride the surface | App icons rise and fall with the surface under them | On |
| Effects > Attention swell | The surface breathes over an app that asks for attention, then rests as a low swell until you open it | On |
| Colour | The notch's colour as `#RRGGBB`; it must match the theme's notch | `#000000` |

Since 0.9.0 the settings are grouped. If you used an earlier version, set them again once: the old names are
no longer read.

## Known limitations

- Built for NotchDock's notch shape only; other themes are ignored on purpose.
- The tray's bulge, the attention swell and the liquid previews start working after the dock has been hovered
  once since Explorer started.
- The bulge sinks while another program's window covers the taskbar, such as a full-screen app.
- Tested on Windows 11 build 26300 with one taskbar. Taskbars on secondary monitors, top or side taskbars,
  previews opened from the keyboard and other builds are untested.

## How it works

It hooks `TaskbarFrame::OnPointerMoved` in Taskbar.View.dll, as Taskbar Dock Animation does, only to learn
that the pointer has arrived and where the taskbar is. From then on a per-frame callback follows the real
cursor, because pointer events stop once a window preview opens. Each bulge is one XAML `Polygon` redrawn
every frame, plus the click-through overlay window described above.

For window previews it also hooks four functions of `FlyoutFrame`, the element Windows shows them in, to learn
when one comes, goes and where it is. Windows still shows and moves the preview itself. The mod hides the
preview's own background, fades its content, and draws the black body in a second click-through overlay
underneath, melted together with the notch. If those functions are not found, the previews stay as Windows
draws them. For the attention swell it hooks the function with which a taskbar button updates its look, so
it does not have to keep checking. Once nothing moves, the mod stops drawing until the pointer does. Everything the mod adds or hides
is put back when it is disabled or unloaded.

## License

Copyright 2026 [frozt](https://github.com/frozt-src). The code is licensed under the
[Apache License 2.0](LICENSE). If you distribute this mod or a modified version, keep its copyright and
attribution notices, including those in [NOTICE](NOTICE), and mark the files you changed.

The showcase video and GIF in `media/` and the app glyphs in `pack/Glyphs/` are not covered by that
license; all rights reserved. App names and logos belong to their owners.
