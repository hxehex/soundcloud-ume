# SoundCloud Ume

The **Ume** palette (dark plum and rose) as a userstyle for [SoundCloud](https://soundcloud.com), built for Stylus.

## Palette

| Role        | Hex       |
|-------------|-----------|
| Background  | `#332729` |
| Surface     | `#433336` |
| Text        | `#fcd9e0` |
| Muted text  | `#c2a4ab` |
| Accent      | `#e89393` |
| Error       | `#ac4142` |

## Install

1. Install [Stylus](https://github.com/openstyles/stylus) in your browser.
2. Open the [raw userstyle](https://raw.githubusercontent.com/hxehex/soundcloud-ume/main/soundcloud-ume.user.css) — Stylus will detect `.user.css` and offer to install it. Or use **Stylus → Manage → Install from URL** with the same link.
3. Open SoundCloud and enable the style.

Stylus checks `@updateURL` for updates, so future changes land automatically.

## Notes

- Both SoundCloud themes (`theme-light` / `theme-dark`) receive the same dark palette.
- The waveform is drawn in a canvas, so its default orange is remapped to the accent with a CSS filter.
- Based on the [Catppuccin SoundCloud userstyle](https://github.com/catppuccin/userstyles/tree/main/styles/soundcloud) (MIT).

## License

MIT
