<img src="https://i.imgur.com/qPfpS1a.png" width="400"/>

# OR2006Sprites — Contributions are welcome!

A fan-driven repository collecting texture dumps from *OutRun 2* / *OutRun 2006* releases, working source files, and HD sprite/texture remakes and reskins for **OutRun2006 Tweaks** (`textures/load`).

Remaking and remastering game and UI textures is a huge ongoing effort—nobody has to do it alone. Whether you are upscaling or redrawing UI elements, making vehicle liveries, dumping original sprites, or writing helper scripts, contributions are very welcome.

---

## Downloads & Latest UI Pack

* **OutRun2006 Tweaks (Required Base Mod):** [emoose/OutRun2006Tweaks](https://github.com/emoose/OutRun2006Tweaks/) — required to load custom and HD textures via `textures/load`.
* **Latest HD UI Texture Pack (Recommended):** [envido32/OR2006Sprites Releases](https://github.com/envido32/OR2006Sprites/releases) — generally more up to date than GameBanana due to upload/submission issues there.
* **Repository Release Folder:** [`/Release`](/Release) — packaged and release assets maintained directly in this repository.
* **Installation Tip:** Always check whether a pack includes subfolders before dropping files into `textures/load`. Some mods go straight into `textures/load`, while others (such as per-stage assets) belong in specific subfolders. Check each folder's notes first.

### Release Pack Notes

* **Button Prompts (Pre-v0.7 vs. Future Auto-Switching):**
  * On `OutRun2006Tweaks` versions prior to `0.7` (including `v0.6.1`), automatic prompt switching is not yet available. To use Xbox, PlayStation, or Switch prompts, copy the files from the matching subfolder into `textures/load` and overwrite existing files.
  * `Keyboard` is the default set. Its subfolder is not read directly by Tweaks and is included only as a backup in case any key prompt is missing.
* **Clarissa (Japanese vs. International):**
  * The release pack defaults to the **Japanese** sprite option (uncensored Clarissa). The **International** version (with a more modest outfit) is not yet distributed in the release pack.
  * To match the 3D in-game model with the Japanese sprite, open `OutRun2006Tweaks.ini` and set `RestoreJPClarissa = true`.

### Language & Translation Notes

* **English as the Primary Base:** Many UI and character graphics contain baked-in text or belong to `Xxst` / `_Exst` sets (where `X` denotes a language code such as `E`, `F`, `G`, `I`, or `S`). Because of this complexity, remasters focus first on artwork and **English** text sprites as a foundation for translations.
* **Playing in Another Language:** Some textures may not appear or match when the game runs in a non-English language. If you would like to contribute translations, see the [Better Translations Thread (#52)](https://github.com/Sonic-TV/OR2006Sprites/issues/52) and [Issue #51](https://github.com/Sonic-TV/OR2006Sprites/issues/51) for context.

---

## Community, Tracking & Useful Links

* **[OutRun Tweaks Discord](https://discord.gg/GFjKAMg83t)** — The most active hub for the community: a small, tight-knit, and welcoming group where players organize online races, share high scores, trade driving tips and strategies, and share work in progress.
* **[ORTweaks Texture & Misc. Mods Thread](https://github.com/emoose/OutRun2006Tweaks/issues/20)** — Showcase and discussion thread for texture and miscellaneous mods.
* **[OutRun 2006 Tweaks Server Browser](http://clarissa.port0.org/)** — Live server list for Tweaks multiplayer sessions.
* **[GameBanana Mod Page](https://gamebanana.com/games/20751)** — Additional community mods *(note: the HD UI pack may lag behind envido32's releases)*.
* **[Better Translations Thread (#52)](https://github.com/Sonic-TV/OR2006Sprites/issues/52)** — Thread for sharing community translations built on the English assets.
* **[Texture Remake & Labeling Spreadsheet](https://docs.google.com/spreadsheets/d/1UB8UadeAfIDp05Gx6LE92d3eSLO_aBP4eAzCSLXt0Q4/edit?gid=0#gid=0)** — Legacy reference sheet from past sprite identification efforts. *Note: Outdated and no longer maintained; treat it only as a rough historical reference and expect inaccuracies.*

---

## Repository Structure

* **[`/Official Media Assets`](/Official%20Media%20Assets)** — Promotional, press, and media kit artwork, high-resolution cars, logos, and related assets.
* **Reference Texture Dumps** — Dumps from *OutRun 2*, *OutRun 2006*, arcade, and console builds:
  * [`Original (PC)`](</Original%20(PC)>), [`Original (JP Xbox)`](</Original%20(JP%20Xbox)>), [`Original (Chihiro OR2)`](</Original%20(Chihiro%20OR2)>), [`Original (Chihiro 2SP EN)`](</Original%20(Chihiro%202SP%20EN)>), [`Original (Chihiro 2SP JP)`](</Original%20(Chihiro%202SP%20JP)>), [`Original (2SP SDX)`](</Original%20(2SP%20SDX)>)
  * **Which PC dump should I use as a reference?** Use **[`Original (PC)/Original (Tweaks dumps)`](</Original%20(PC)/Original%20(Tweaks%20dumps)>)** for *OutRun2006 Tweaks*—filenames follow the hash + dimensions format Tweaks expects (for example, `D237E3FE_256x64.dds`). **[`Original (PC)/Original (or2tool dumps with json atlases)`](</Original%20(PC)/Original%20(or2tool%20dumps%20with%20json%20atlases)>)** uses a different naming scheme with JSON atlases (useful for inspecting atlases or unused assets like alternate girlfriend colors, though Tweaks will not load generic names like `texture2.dds`).
* **[`/PSDs, XCFs, SVGs, and other Working Source Assets`](/PSDs%2C%20XCFs%2C%20SVGs%2C%20and%20other%20Working%20Source%20Assets)** — Editable source files, templates, and working assets for creators. Also see [Xbox car selection renders](https://github.com/emoose/OutRun2006Tweaks/discussions/271) and [High Resolution Logos](https://github.com/emoose/OutRun2006Tweaks/discussions/283) on ORTweaks discussions.
* **[`/Remakes and Reskins`](/Remakes%20and%20Reskins)** — HD remakes, reskins, and texture mods organized across `UI` (menus, fonts, button prompts, tachometers, album covers, characters, staff credits), `Levels`, `Girlfriends`, `Player`, and **[`Car Skins and Details`](/Remakes%20and%20Reskins/Car%20Skins%20and%20Details)**. Treat `WIP` folders with caution, as some contain early or AI-assisted placeholders that may change.
* **[`/Release`](/Release)** — Packaged release files maintained in the repository.

---

## Misc. Recommended Mods & Related Projects

* **[Looping FLAC Soundtrack](https://github.com/emoose/OutRun2006Tweaks/issues/20#issuecomment-2273911728)** — Proper loop tags for Tweaks FLAC playback, plus bonus tracks and high-quality `Titlescreen.bik` audio by Danhanado.
* **[Louder Engine Sound](https://github.com/ksdomino/OR2LouderEngineSound/releases)** — Reduces non-engine road/effect volume by 50% (addressing how road effects are grouped in the original `.pak` audio) so the engine stands out cleanly without overpowering the music.
* **[SEGA Jingle (FLAC)](https://files.catbox.moe/t3qja5.flac)** — Rename to `sega441.flac` and place inside your `Sound` folder.
* **[2SP Titlescreen Remake](https://github.com/emoose/OutRun2006Tweaks/issues/20#issuecomment-2328433846)** — 4K *OutRun 2 SP*-inspired titlescreen by Sonic-TV.
* **[OutRun 2 Titlescreen Remake](https://gamebanana.com/mods/583388)** — Titlescreen remake by thegreatprophetzarquon (iguanaclerk).
* **[Multi-Device Input / FFB Fork (hyp36rmax)](https://github.com/hyp36rmax/multi-device-input)** — One of the *OutRun2006 Tweaks* forks focused on Force Feedback and wheel/multi-device input support (external project; worth checking out if you race with a wheel).
* **[OutRun 2 Decompilation (r4dius)](https://github.com/r4dius/outrun2-decomp)** — Related decompilation project aiming to bring *OutRun 2* / *2006* to additional platforms (such as Switch) alongside Tweaks-inspired and extra features.

---

## License, Rights & Disclaimer

This repository separates original game material from original community work:

1. **Original Game Assets & Third-Party Trademarks (Reference Only)**
   Textures ripped from *OutRun 2* / *OutRun 2006: Coast 2 Coast*—including original SEGA characters, logos, vehicle designs, promotional artwork, and third-party brand or sponsor marks on billboards, plates, or UI—are provided solely as technical references and compatibility baselines. All rights belong to **SEGA**, **Sumo Digital**, and their respective owners.
2. **Original Community Contributions ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/))**
   Original HD remakes, reskins, edits, and editable source files created by contributors to this project are licensed under **CC BY-NC 4.0** (see `LICENSE` for full terms), applying to new contributions and existing community work approved by their authors:
   * **Non-commercial use only:** You may use, adapt, and redistribute community-made assets for non-commercial purposes.
   * **Attribution & changes:** Give proper credit to the project and contributors, and indicate if changes were made.

* **Fonts Notice:** Commercial or proprietary TrueType/OpenType fonts are not included. If you edit source files with matching typography, source the fonts from their official distributors or use free alternatives.
* **Disclaimer:** A non-profit, fan-made project created in good faith with no commercial intent and no affiliation with, endorsement by, or connection to SEGA or Sumo Digital.

---

## Special Thanks

Special thanks to **[emoose](https://github.com/emoose/)** for **OutRun2006 Tweaks**, which makes all of this possible.

Thanks as well to everyone who has contributed remakes, reskins, dumps, tools, or feedback (let us know if anyone should be added):

`Sonic-TV` · `sharkcheese` · `Bisboch` · `espiox` · `DonelBueno` · `Don Don` · `Dragoonglue` · `.k.s.d.` · `darillone` · `Habanero` · `thegreatprophetzarquon` · `Danhanado` · `k0pp0` · `Envido32` · `kormann` · `SecularSteve`
