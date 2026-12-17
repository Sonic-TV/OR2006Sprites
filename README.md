<img src="https://i.imgur.com/qPfpS1a.png" width="400"/>

# OR2006Sprites — Contributions are welcome!

A fan-driven repository collecting texture dumps from OutRun 2 / OutRun 2006 releases, working source files, and HD sprite/texture remakes and reskins for **OutRun2006 Tweaks** (`textures/load`).

Remaking and remastering game and UI textures is a huge ongoing effort—nobody has to do it alone. Whether you are upscaling/redrawing UI elements, making vehicle liveries, dumping original sprites, or writing helper scripts, contributions are very welcome!

---

## Downloads & Latest UI Pack

* **OutRun2006 Tweaks (Required Base Mod):** Get the mod at [emoose/OutRun2006Tweaks](https://github.com/emoose/OutRun2006Tweaks/) to load custom/HD textures via `textures/load`.
* **Latest HD UI Texture Pack (Recommended):** Check the [envido32/OR2006Sprites Releases](https://github.com/envido32/OR2006Sprites/releases) page. The UI pack there is generally more up to date than the version on GameBanana due to upload/submission issues on GameBanana.
* **Repository `Release` Folder:** Check [`/Release`](/Release) in this repository for packaged/release assets.
* **Install Tip:** When dropping remakes into `textures/load`, check whether a pack comes with subfolders—some mods expect files directly inside `textures/load`, while others (like per-stage assets) go into specific folders. Always check the notes inside each folder.

### Release Pack Notes (Button Prompts & Clarissa)
* **Button Prompts:** If you are using `Xbox`, `PlayStation`, or `Switch` prompts on a version of `OutRun2006Tweaks` less than `0.7` (not yet supported as of `v0.6.1`), copy the files from the respective `Xbox`, `PlayStation`, or `Switch` folder into the main `textures/load` directory and overwrite existing files. Automatic switching is planned for a future `OutRun2006Tweaks` release. `Keyboard` is the default prompt set, and its `Keyboard` folder is not read directly by Tweaks—it is included only as a backup in case any keyboard key is missing.
* **Clarissa (Japanese vs. International):** For now, the remake/remaster release pack defaults to the Japanese sprite option (which uses the uncensored Clarissa sprite), while the International version (with a more modest outfit) is not yet distributed in the release pack. To match the 3D in-game model with the sprite, open `OutRun2006Tweaks.ini` and set `RestoreJPClarissa` to `true`.

### Language Note (English Base & Translations)
* **English is the main focus:** Many UI and character graphics contain embedded text or belong to `Xxst` / `_Exst` sprite sets (where `X` indicates language codes such as `E`, `F`, `G`, `I`, `S`). Because of this complexity, remasters focus primarily on graphics and **English** text sprites as a base for translations.
* **If your game isn't in English:** Some textures may not appear or match when playing in another language. If you want to help translate assets into your language, check the [Better Translations Thread (#52)](https://github.com/Sonic-TV/OR2006Sprites/issues/52) (see also [Issue #51](https://github.com/Sonic-TV/OR2006Sprites/issues/51) for context on language/UI behavior).

---

## Community, Tracking & Useful Links

* **[OutRun Tweaks Discord](https://discord.gg/GFjKAMg83t):** The best place to connect with contributors and the community. It's a small, tight-knit, and welcoming crowd where people organize online races, share high scores, swap driving tips/strategies, and show work in progress.
* **[ORTweaks Texture & Misc. Mods Thread](https://github.com/emoose/OutRun2006Tweaks/issues/20):** Community showcase and discussion thread for texture and miscellaneous mods.
* **[OutRun 2006 Tweaks Server Browser](http://clarissa.port0.org/):** Check active servers for OutRun 2006 Tweaks multiplayer sessions.
* **[GameBanana Mod Page](https://gamebanana.com/games/20751):** Additional community mods (note that the HD UI pack may lag behind `envido32`'s releases).
* **[Better Translations Thread (#52)](https://github.com/Sonic-TV/OR2006Sprites/issues/52):** Where community translations based on English assets can be shared.
* **[Texture Remake & Labeling Spreadsheet](https://docs.google.com/spreadsheets/d/1UB8UadeAfIDp05Gx6LE92d3eSLO_aBP4eAzCSLXt0Q4/edit?gid=0#gid=0):** Legacy reference sheet for identifying sprites and past notes. **Note:** It is outdated and no longer actively maintained, so treat it only as a rough reference and expect possible inaccuracies.

---

## Repository Structure

* **`/Official%20Media%20Assets`:** Promotional/press/media kit images, high-res cars, logos, and related assets.
* **`/Original%20(PC)`**, **`/Original%20(JP%20Xbox)`**, **`/Original%20(Chihiro%20OR2)`**, **`/Original%20(Chihiro%202SP%20EN)`**, **`/Original%20(Chihiro%202SP%20JP)`**, **`/Original%20(2SP%20SDX)`:** Reference texture dumps from different OutRun 2 / 2SP / arcade / console versions.
  * **Which PC dump should I use as a reference?** Use **`/Original%20(PC)/Original%20(Tweaks%20dumps)`** as your primary reference for OutRun2006 Tweaks—filenames follow the format Tweaks expects (with hash and dimensions, e.g., `D237E3FE_256x64.dds`). **`/Original%20(PC)/Original%20(or2tool%20dumps%20with%20json%20atlases)`** uses a different naming scheme and JSON atlases (helpful for inspecting atlases/unused assets like alternate girlfriend colors, though Tweaks will not load generic filenames like `texture2.dds`).
* **`/PSDs%2C%20XCFs%2C%20SVGs%2C%20and%20other%20Working%20Source%20Assets`:** Editable source files, templates, and working assets for creators. Also check [Xbox car selection renders](https://github.com/emoose/OutRun2006Tweaks/discussions/271) and [High Resolution Logos](https://github.com/emoose/OutRun2006Tweaks/discussions/283) on ORTweaks discussions.
* **`/Remakes%20and%20Reskins`:** HD remakes, reskins, and texture mods across categories such as `UI` (menus, fonts, button prompts, tachometers, album covers, characters, staff credits), `Levels`, `Girlfriends`, `Player`, and `Car%20Skins%20and%20Details`. Treat `WIP` folders carefully—some contain early or AI-assisted placeholders that may change.
* **`/Release`:** Release/package files maintained in the repository.

---

## Misc. Recommended Mods & Related Projects

* **[Looping FLAC Soundtrack](https://github.com/emoose/OutRun2006Tweaks/issues/20#issuecomment-2273911728):** Adds proper loop tags for Tweaks FLAC playback, plus bonus tracks and HQ `Titlescreen.bik` audio by Danhanado.
* **[Louder Engine Sound](https://github.com/ksdomino/OR2LouderEngineSound/releases):** Lowers non-engine road/effect volume by 50% (fixing how road effects are grouped in the original `.pak` audio) so the engine stands out more clearly without drowning out the music.
* **[SEGA Jingle (FLAC)](https://files.catbox.moe/t3qja5.flac):** Rename to `sega441.flac` and place in your `Sound` folder.
* **[2SP Titlescreen Remake](https://github.com/emoose/OutRun2006Tweaks/issues/20#issuecomment-2328433846):** 4K OutRun 2 SP-inspired titlescreen by Sonic-TV.
* **[OutRun 2 Titlescreen Remake](https://gamebanana.com/mods/583388):** Titlescreen remake by thegreatprophetzarquon (iguanaclerk).
* **[Multi-Device Input / FFB Fork (hyp36rmax)](https://github.com/hyp36rmax/multi-device-input):** One of the Tweaks forks focused on Force Feedback and wheel/multi-device input support (not hosted here; worth checking out if you race with a wheel).
* **[OutRun 2 Decompilation (r4dius)](https://github.com/r4dius/outrun2-decomp):** Related decompilation project aiming to bring OutRun 2 / 2006 to additional platforms (such as Switch) along with Tweaks-inspired and extra features—great to follow if you're interested in the broader technical scene.

---

## License, Rights & Disclaimer

This repository contains two distinct categories of content:

1. **Original Game Assets & Third-Party Trademarks (Reference Only):**
   Textures ripped from *OutRun 2* / *OutRun 2006: Coast 2 Coast* (including any original SEGA characters, logos, vehicle designs, promotional artwork, or third-party brand/sponsor logos appearing on billboards, plates, or UI elements) are included strictly as technical references and compatibility baselines for the modding community. All rights to those assets belong to **SEGA**, **Sumo Digital**, and their respective owners.
2. **Original Community Contributions (HD Remakes, Reskins & Source Files):**
   Original HD texture remakes, reskins, edits, and editable source files (`.psd`, `.xcf`, `.svg`, etc.) created by contributors to this project are licensed under **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)** (see the `LICENSE` file for full details), effective for new contributions and existing community work approved by their respective authors.
   * **You are free to** use, adapt, and redistribute the community-made assets **for non-commercial purposes**, provided that you **give proper credit** to the project and contributors and **indicate if changes were made**.

* **Fonts Notice:** This repository does **not** include commercial or proprietary TrueType/OpenType fonts. If you plan to edit source `.psd` files with matching typography, please obtain the fonts directly from their official distributors or use free alternatives.
* **Disclaimer:** This is a non-profit, fan-made project created in good faith with no commercial intent and no affiliation with, endorsement by, or connection to SEGA or Sumo Digital.

---

## Special Thanks

Huge thanks to **[emoose](https://github.com/emoose/)** for **OutRun2006 Tweaks**, which makes all of this possible.

Thanks as well to everyone who has contributed remakes, reskins, dumps, tools, or feedback—and if anyone is missing from this list, please speak up so it can be updated:
* Sonic-TV
* sharkcheese
* Bisboch
* espiox
* DonelBueno
* Don Don
* Dragoonglue
* .k.s.d.
* darillone
* Habanero
* thegreatprophetzarquon
* Danhanado
* k0pp0
* Envido32
* kormann
* SecularSteve
