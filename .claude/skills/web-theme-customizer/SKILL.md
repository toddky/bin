---
name: web-theme-customizer
description: Use when the user wants a theme customizer, tweaks panel, theme playground, style editor, "website tweaks", or a settings gear on a web page or mockup to try fonts, accent colors, spacing, corner radius, density, or presets live, or wants a link that reproduces a look. Not for a plain light and dark mode toggle, or a switcher between a few fixed themes.
---

# Web theme customizer

A theme customizer is a floating panel that changes a page's look while you watch.
It works on design tokens: named CSS custom properties (`--theme-accent`, `--theme-radius`) that every style on the page reads.
Change a token and the whole page follows, so one page can turn into many different-looking sites.

`examples/theme-customizer.html` is a working page with the full customizer. Open it in a browser before you start, and copy from it.

## What the user gets

- **Gear button** in the bottom right corner. It is invisible until the pointer comes within 140 px of the corner, then fades in semi-transparent, and turns solid while the panel is open.
- **Panel** that pops up over the page from the gear. The gear, the ✕, Esc, and a click outside all close it.
- **Presets**, each a button with a strip of its colors.
- **Type:** body font and heading font menus, and sliders for text size and bold weight.
- **Shape and space:** sliders for corners, density, gap, columns, border width, shadow, and page width, and a menu for pill shapes (round, same as corners, square).
- **Colors:** one color picker per color token.
- **Buttons:** 🎲 Surprise me, 🔗 Link to this look, Copy CSS, and Reset.
- **Memory:** the last look is saved in the browser and comes back on reload.

## Steps

Do them in this order, because the panel can only change what the page reads from tokens.

1. **List the page's look decisions.** Read every style block and inline style. Write down each color, font, font size, radius, padding, gap, border width, shadow, grid column count, and max width.
2. **Turn them into tokens.** Follow "Tokens" below. When you are done, the only hex colors left in the page's styles are inside `:root`.
3. **Copy the customizer.** Take the `.tc-*` styles, the gear button, the panel, and the script from the example. Rename `--theme-` to the page's own prefix if it has one. Match the presets, color list, and sliders to the tokens you made in step 2.
4. **Write the presets.** Follow "Presets" below.
5. **Check it.** Follow "Checking" below.

## Tokens

- Put every token in one `:root` block, with the page's current look as the default values. The page must look the same as before when the customizer has not been touched.
- Give each color one job: page, background, surface, panel, lines, text, dim text, faint text, accent, second accent, good, warning, bad. Map the page's existing colors onto these jobs, and add a token when a color does a job none of them covers.
- Make tints from tokens with `color-mix()`, as in `color-mix(in srgb, var(--theme-accent) 16%, var(--theme-bg))`. A fixed dark tint such as `#183039` stays dark under a light preset and makes text unreadable.
- Set one base `--theme-size` and write other font sizes in `em`. A slider then scales all text together.
- Multiply padding and row heights by `--theme-density`: `padding: calc(8px * var(--theme-density)) 12px`. One slider then makes the page tighter or looser.
- Use `repeat(var(--theme-cols), 1fr)` for card grids and `var(--theme-gap)` for their gap.
- Write smaller radii as fractions of `--theme-radius`, as in `calc(var(--theme-radius) * 0.6)`, so the corners slider changes every corner.
- Set `color-scheme` from the background's brightness, as the example's `apply()` does. Scrollbars and form controls then match a light preset.

## Customizer rules

- Put the gear in the bottom right corner. That is where users look for floating buttons, and the top right usually holds an account or sign-in menu.
- Give the panel its own fixed colors, not the page's tokens. A user who picks white text on a white background must still be able to read the panel and press Reset.
- Build presets, color rows, and swatches with `createElement`, `textContent`, and `append`, never `innerHTML`.
- Save to `localStorage` under a key that includes `location.pathname`, so two pages on one site keep separate looks.
- Keep Surprise me readable. Pick one hue, then step the background shades away from black (or white), set text at the far end, and put the accents at other hues. Fully random colors give gray text on gray backgrounds.
- Make Copy CSS print a `:root { ... }` block of every token, and log it to the console too in case the browser blocks the clipboard.

## Presets

- The first preset is the page's own look, named `Default` or after the site.
- Include at least one light preset, because a dark-only set never tests the `color-mix()` tints or `color-scheme`.
- Include presets that change fonts and shapes along with colors, such as monospace with square corners, or serif with small radii. A set that changes only colors hides what the other sliders can do.
- Mark presets that change only spacing (such as Compact) as layout-only, so they keep the user's current colors.
- If the user names a brand or palette, add it as a preset with its colors. Never invent brand colors; ask for them.

## The link

"Link to this look" puts the look in the address bar with `history.replaceState` and copies the URL.

- Put only the tokens that differ from the defaults in the link, so a link stays short.
- Use the token name without its prefix as the key, and a value a person can read and edit by hand:
  - colors: hex without `#` (`accent=ff3df2`)
  - fonts: the font's menu name (`font=Mono`)
  - sizes: the number without `px` (`radius=0`)
  - pill shapes: `round`, `match`, or `square`
- When the page loads, read each key and check its value against what that token accepts: six hex digits for a color, a known font name, or a plain number. Skip anything else with a console warning. Never pass a raw query value to `setProperty`, because that lets a link inject any CSS into the page.
- Let a link with settings win over the saved look, so whoever opens a shared link sees that exact look.
- Support `?look=<preset>` to start on a preset, with link settings applied on top, and `?tweaks` to open the panel on load.

## Checking

Headless Chrome cannot hover or drag, so check what it can and say what you did not check.

1. Copy the script into its own file and run `node --check` on it.
2. Take a screenshot of the page with no query string, and compare it with the page before your change. It must look the same.
3. Take a screenshot with `?tweaks` to see the open panel, and one with `?look=<a light preset>`. Open each PNG and look at it.
4. Load a link with settings plus a bad value (`?accent=ff3df2&font=Mono&radius=0&bogus=1&page=zzz`) using `--dump-dom`. Check that the `<html style="...">` attribute has the good values and none of the bad ones.

```bash
tmpdir="$(mktemp -d)"
trap 'rm -rf "$tmpdir"' EXIT
page="file://$PWD/index.html"
google-chrome --headless=new --no-sandbox --disable-gpu --hide-scrollbars --user-data-dir="$tmpdir/profile" \
    --window-size=1300,1000 --virtual-time-budget=2000 --screenshot="$tmpdir/open.png" "$page?tweaks"
google-chrome --headless=new --no-sandbox --disable-gpu --user-data-dir="$tmpdir/profile2" \
    --virtual-time-budget=2000 --dump-dom "$page?accent=ff3df2&font=Mono&bogus=1" | grep -o '<html[^>]*>'
```

`--virtual-time-budget` gives the page's script time to run before the screenshot. Each run needs its own `--user-data-dir`, so a look saved by one run does not leak into the next.

Tell the user to try these by hand, since headless Chrome cannot: the gear fading in near the corner, dragging a slider, and the clipboard buttons.
