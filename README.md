<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/aristocratos/btop">Btop</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.theme`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Btop themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.theme`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Btop themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.theme`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Btop themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

btop reads themes from `~/.config/btop/themes/`.

Grab the flavour you want (or all three):

```sh
mkdir -p ~/.config/btop/themes
curl -Lo ~/.config/btop/themes/sp_night_noite.theme \
  https://raw.githubusercontent.com/sp-night/btop/main/themes/sp_night_noite.theme
```

Then pick it from the menu (`Esc` → Options → Color theme), or set it in
`~/.config/btop/btop.conf` while btop is closed, since it rewrites that file on
exit:

```ini
color_theme = "sp_night_noite"
truecolor = true
```

## What gets themed

| Btop key | Role | Meaning |
|---|---|---|
| `main_bg` / `main_fg` | `ui.bg` / `ui.fg` | *laje* under the main text |
| `cpu_box` / `mem_box` / `net_box` / `proc_box` / `div_line` | `ui.border` | every frame is *fiação*, so the colour left on screen is data |
| `title` / `hi_fg` | `ui.fg_bright` / `ui.accent` | the key to press is in *sódio*, inside a bright label |
| `selected_bg` / `selected_fg` | `ui.selection` / `ui.fg_bright` | *vidro*, glass reflecting the street |
| `inactive_fg` / `graph_text` | `ui.fg_muted` / `ui.fg_dim` | idle processes and empty graphs recede, readouts stay legible |
| `cpu_*` / `temp_*` / `used_*` / `process_*` | `diagnostic.ok` → `warn` → `error` | load is the traffic light, from *ibira* through *táxi* to *brasa* |
| `free_*` | `diagnostic.error` → `warn` → `ok` | the same light reversed, because running out is the problem |
| `cached_*` / `available_*` | `ansi.cyan` / `ansi.blue` | neither is good or bad at any level, so neither uses the light |
| `download_*` / `upload_*` | `ansi.blue` → `cyan` / `ansi.magenta` | traffic is told apart by hue, and never by red |
| `proc_pause_bg` / `proc_follow_bg` / `followed_bg` | `diagnostic.warn` / `ui.accent_alt` | a frozen list is a warning, a followed process is a focus |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`btop.theme.tmpl`](btop.theme.tmpl) is the full record of which Btop key means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding which graphs are allowed to turn red.

## License

[MIT](LICENSE)
