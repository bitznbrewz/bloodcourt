# Bloodcourt

A gothic theme for T3 Code on desktop and web. Dark mode pairs a blood moon with warm ivory text, ruby accents, and gold headings. Light mode turns the same scene into a faint illustration on parchment.

![A blood moon behind the spires of a cliffside palace, with bats above a bridge in the mist](bloodcourt.webp)

The scene dims behind active conversations. If your browser reports a preference for increased contrast, the wallpaper disappears. Body text and code keep your existing fonts.

## Install

1. Clone this repository or choose **Code → Download ZIP** on GitHub and extract the archive.
2. Open the folder in T3 Code with an agent that has access to the theme tools.
3. Give the agent this request.

> Install Bloodcourt from this folder. Use `t3_theme_read` to locate the themes directory. Copy `bloodcourt.webp` into that directory. Use `t3_theme_set` to publish the contents of `bloodcourt.json` with theme ID `bloodcourt` and switch to dark mode. Keep my sidebar layout unchanged.

Switch between dark and light in **Settings → Appearance**. To return to the default theme, choose **T3 Code**. Mobile clients do not apply these themes.

## What gets installed

T3 uses two files with the same base name. [`bloodcourt.json`](bloodcourt.json) contains the palettes and CSS. [`bloodcourt.webp`](bloodcourt.webp) is the AI-generated wallpaper. The theme has no installer scripts, runtime dependencies, remote fonts, or external image requests.

## Customize

- Change `colors` for dark mode or `variants.light` for light mode in the JSON.
- Edit [`bloodcourt.css`](bloodcourt.css) to adjust the winged jewel, heading colors, or background. Increase `--bc-center` to dim the scene behind messages in dark mode.
- After changing the stylesheet, update the JSON’s `css` string with its contents and republish the theme. T3 reads the embedded copy.
