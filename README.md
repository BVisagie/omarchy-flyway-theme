![Flyway · A patrol walker and a flock of flamingos crossing a salt pan at dusk](.github/hero.jpg)

# Flyway

A dark theme for [Omarchy](https://omarchy.org/) 4.6 and later, set on the South African Highveld.

The first time you see the walker, it’s standing in the shallows on one leg. So is nearly every bird around it.

Flyway borrows the heavy machinery of *MechWarrior* and the Johannesburg skyline of *District 9*. The four prints follow a patrol through flamingo country, out along a farm road and back across the pan.

## Install

```sh
omarchy theme install https://github.com/BVisagie/omarchy-flyway-theme
```

The theme files take about 104 MiB. A full Git clone downloads about 290 MiB including earlier artwork. A fresh install opens on **Salt Pan**. Run `omarchy theme bg next` to move through the four scenes or `omarchy theme set flyway` to return to Flyway.

Each 3840 × 2160 print has a silent eight-second introduction and a seamless 24-second loop at 30 fps. To skip introductions, run `omarchy theme bg intro disable`. Use `omarchy theme bg intro enable` to bring them back.

## The four prints

Select a picture to open the 4K still. Each title links to its animation.

| Print | Field notes |
| --- | --- |
| [![Flamingos feeding beneath the hull of a vast craft at dusk](.github/01-salt-pan.jpg)](backgrounds/01-salt-pan.webp) | **[01 · Salt Pan](backgrounds/loops/01-salt-pan.mp4)**<br><br>The curve overhead gives away the size of the ship. Look for the cables hanging below its rim. |
| [![An elephant and her calf crossing a road in the walker’s headlights](.github/02-right-of-way.jpg)](backgrounds/02-right-of-way.webp) | **[02 · Right of Way](backgrounds/loops/02-right-of-way.mp4)**<br><br>A calf stops to investigate the moths in a pair of headlamps. The patrol waits. |
| [![A moonlit walker with a huge grass nest on its roof](.github/03-roost.jpg)](backgrounds/03-roost.webp) | **[03 · Roost](backgrounds/loops/03-roost.mp4)**<br><br>Weavers have built on every pole along the line. The walker has stood still long enough to qualify. |
| [![A running walker keeping pace with twelve flamingos over water](.github/04-formation.jpg)](backgrounds/04-formation.webp) | **[04 · Formation](backgrounds/loops/04-formation.mp4)**<br><br>Down at wing height, you can see each foot strike the water as the patrol tries to keep up. |

## On the desktop

![Neovim, btop and the Omarchy menu over Roost](preview.png)

The [palette](colors.toml) takes its peach accent from the flamingos and its deep violet shadows from the water. Neovim is showing the wing animation from *Formation*.

Captured in a private 4K Omarchy shell session under Sway. The GitHub install includes custom [menu colours](shell.menu.toml), [btop graphs](btop.theme) and a [Chromium tint](chromium.theme). The Marketplace generates these details from the palette.

## Credits and licence

By Bernard Visagie. [Sumi](https://github.com/HANCORE-linux/omarchy-sumi-theme) inspired the approach to desktop theming. The cover and backgrounds use AI-assisted illustration. The flight, walking and water effects were animated in code and rendered at 4K.

[MIT License](LICENSE) © 2026 Bernard Visagie. Flyway is an independent project. The references to *MechWarrior* and *District 9* imply no endorsement.
