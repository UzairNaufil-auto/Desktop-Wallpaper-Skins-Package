# Desktop Wallpaper Skins Package

A growing collection of **interactive animated desktop wallpapers** ("skins") built with plain HTML, CSS and JavaScript (Canvas 2D). Each skin is one self-contained `index.html` that runs as a live wallpaper in [Lively Wallpaper](https://www.rocksdanister.com/lively/) (Windows) and also runs in any modern browser for testing.

This README is the **global guide**. It applies to every skin in the package, including skins added later. Each skin is a separate download with its own README and license.

![Spider Unit preview](docs/assets/spider-unit-preview.gif)

## Skins

| Skin | Description | Download |
|---|---|---|
| Spider Unit | A rusted robot spider hanging from a power-line spine. Its eye follows your cursor, it attacks where you click, sweeps around to look for you, and grinds scrap metal when you leave the mouse idle. | [`skins/Spider-Unit.zip`](skins/Spider-Unit.zip) |

More skins will be added over time. Each new skin gets its own zip in the `skins/` folder and a new row in this table.

## What is inside each skin zip

Every skin zip contains only that skin, laid out the same way:

```
<Skin-Name>/
  README.md          guide for this skin: what it does, install steps, settings
  LICENSE.txt        the license for this skin
  wallpaper/         the live wallpaper itself
    index.html         the whole wallpaper in one file (load this into Lively)
    LivelyProperties.json   the settings panel for Lively (keep next to index.html)
  preview/           images of the skin (still image and short animation)
```

## What is in this repository

```
README.md                   this global guide
CREATE-YOUR-OWN-SKIN.txt    fill-in-the-blanks prompt template for making your own skin
PROMPTS.txt                 the exact prompt used to recreate each skin with an AI model
LICENSE.txt                 license for the files in this repository
skins/                      one zip per skin
docs/                       static live-demo website (deployable to GitHub Pages or Netlify)
```

## Quick start

1. Install [Lively Wallpaper](https://www.rocksdanister.com/lively/) (free, Windows).
2. Download a skin zip from `skins/` and unzip it somewhere permanent. Lively reads the files from where they are, so do not delete the folder afterwards.
3. In Lively click **+**, then **Browse**, and select `wallpaper/index.html` from the unzipped folder.
4. Right-click the wallpaper in your library and choose **Customise** to change its settings.

To test a skin without Lively, double-click its `wallpaper/index.html`. Adding `?debug` to the address shows the current state and frame time.

## Create your own skin

- **`CREATE-YOUR-OWN-SKIN.txt`** is a template prompt. Replace each `[PLACEHOLDER]` with your own character, colours and behaviours, give the whole prompt to an AI model, and you get a single `index.html`. Test it in a browser, then load it into Lively.
- **`PROMPTS.txt`** contains the exact prompt behind each skin in this package, so you can see how a finished skin was described, or recreate one.

AI output varies between models and between runs, so expect to iterate. Treat the prompts as a strong starting point, not a guarantee. Skins you create yourself with the template are yours.

## Performance

The skins are built to run on computers without a dedicated graphics card: static art is drawn once and re-used, particle counts are small, and effects thin out automatically if frames run late. As a rough guide, in a software-rendered headless-browser test at 1280x720 the Spider Unit took roughly 6 to 8 ms per frame. Your results depend on your computer and Lively settings, so check your own CPU usage. Each skin's settings panel has sliders to reduce the load.

## Known limitations

- Live-wallpaper use is Windows only (through Lively). The HTML itself runs in any modern browser.
- A wallpaper is only visible when the desktop is exposed (not covered by maximised windows).
- Mouse movement and clicks reach a wallpaper only if Lively forwards them, which depends on your Lively version and settings.

## License

Every skin is **free to use and modify, but may not be sold or resold**, including modified versions. You may share it for free as long as you keep the license file, credit the author, and say if you changed it. To discuss resale or commercial distribution, contact the author first.

This is a custom license, not an open-source license. The full terms are in `LICENSE.txt` (and in each skin's own zip).

## Contact

Uzair Naufil
Email: uzairnaufil0@gmail.com
Website: https://uzairnaufil.netlify.app
