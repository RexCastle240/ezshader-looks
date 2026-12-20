# EZShader looks for Batocera

Fifteen free shader sets that make games look like they did on the real screens: arcade monitors, living room TVs and
handhelds. They are built to be light. Pick one in Batocera's own menu, for a whole system or for a single game.

![X-Men on the Mega Drive with a TV look and Batocera's default decoration](pictures/top.jpg)

## The looks

**Arcade**

| Shader set | What you get |
| --- | --- |
| Arcade Soft | Lines, a little glow and full reflections in the bezel |
| Arcade Medium | Like Soft, with more glow |
| Arcade Light | Lines and simpler reflections. The easiest of the three to run |
| Arcade Gun | Flat lines, no curve and no reflections, so a light gun that aims by a border on the screen can still see it |

| Arcade Soft | Arcade Medium | Arcade Light |
| --- | --- | --- |
| ![X-Men in the arcade with Arcade Soft](pictures/arcade-soft.jpg) | ![X-Men in the arcade with Arcade Medium](pictures/arcade-medium.jpg) | ![X-Men in the arcade with Arcade Light](pictures/arcade-light.jpg) |

Arcade Gun, with the white border a Sinden light gun aims by:

![Mobile Suit Gundam: Final Shooting with Arcade Gun](pictures/arcade-gun.jpg)

**Consoles**

| Shader set | What you get |
| --- | --- |
| TV Sharp | A good TV: crisp picture, fine lines |
| TV Cable | The old yellow plug: softer, and the colors bleed a little |

| TV Sharp | TV Cable |
| --- | --- |
| ![Metroid on the NES with TV Sharp](pictures/tv-sharp.jpg) | ![Metroid on the NES with TV Cable](pictures/tv-cable.jpg) |

The same letters up close, TV Sharp on the left and TV Cable on the right:

![Close-up of the Metroid title with TV Sharp and TV Cable](pictures/tv-close-up.jpg)

**Handhelds**

| Shader set | What you get |
| --- | --- |
| Game Boy Screen | The first Game Boy: green, with its dots showing and long trails |
| Game Boy Pocket Screen | Grey and clearer, with shorter trails |
| Game Boy Color Screen | Paler, blended colors, the pixel grid and a short trail |
| GBA Screen | The first GBA: its pixel grid, paler colors and trails |
| GBA SP Screen | The lit SP: brighter, truer colors, same grid and trails |
| Game Gear Screen | Lit and washed out: wide pixels, dark grey blacks and long trails |
| DS Lite Screen | Both screens with their pixel gaps and a short trail, inside your DS bezel |
| 3DS Screen | Both screens sharp, with a short trail, inside your 3DS bezel |
| PSP Screen | The wide screen at its real size: fine pixel gaps and a long trail, inside your PSP bezel |

| Game Boy Screen | Game Boy Color Screen |
| --- | --- |
| ![Metroid II with Game Boy Screen](pictures/game-boy.jpg) | ![Zelda: Link's Awakening DX with Game Boy Color Screen](pictures/game-boy-color.jpg) |

| GBA Screen | GBA SP Screen |
| --- | --- |
| ![Metroid: Zero Mission with GBA Screen](pictures/gba.jpg) | ![Metroid: Zero Mission with GBA SP Screen](pictures/gba-sp.jpg) |

| Game Gear Screen | PSP Screen |
| --- | --- |
| ![Ninja Gaiden with Game Gear Screen](pictures/game-gear.jpg) | ![Mega Man Maverick Hunter X with PSP Screen](pictures/psp.jpg) |

| DS Lite Screen | 3DS Screen |
| --- | --- |
| ![New Super Mario Bros. with DS Lite Screen](pictures/ds-lite.jpg) | ![Metroid with 3DS Screen](pictures/3ds.jpg) |

## What you need

- A wide screen (16:9 or 16:10).
- The game running in RetroArch (libretro).
- **Decorations turned on.** Without a bezel, the arcade, TV, Game Boy, GBA and Game Gear looks can't show.
- Game aspect ratio on Auto.

A few looks need one more setting:

| Shader set | Setting |
| --- | --- |
| Game Boy Screen, Game Boy Pocket Screen | Colorization: GB - Black and White |
| Game Boy Color Screen | The emulator's own color correction off, or the colors get corrected twice |
| 3DS Screen | The Azahar core in RetroArch, at 3 times the normal resolution |
| PSP Screen | The PPSSPP core in RetroArch, at 480x272 |

## Install

Copy `ezshader-looks-1.2-1-any.pkg.tar.zst` into the `userdata` share, then run this on the cabinet:

```
pacman --noconfirm -U /userdata/ezshader-looks-1.2-1-any.pkg.tar.zst --overwrite 'userdata/*'
```

Then open the system's advanced options or a game's own options, and choose a look under Shader Set.

## Remove

```
pacman --noconfirm -R ezshader-looks
```

Any system or game that was set to one of these looks then needs another shader set.

## What it changes on your machine

- It adds the fifteen shader sets and the shaders they use. Your own shader sets and Batocera's are left alone.
- While a game with one of the arcade, TV, Game Boy, GBA or Game Gear looks runs, it adds three lines to that system's
  file in `/userdata/system/configs/retroarch`, so the picture fills the screen. They are taken out when the game ends.

## Credits

Idea, testing and packaging: RexCastle240.

The looks stand on other people's work:

- **HyperspaceMadness**: the Mega Bezel
- **guest.r**: CRT shaders
- **DariusG**: crt-gdv-mini
- **Harlequin**: Game Boy shaders, used for the trails on the handheld screens
- **cgwg** and HyperspaceMadness: the LCD grid the Game Boy dots follow
- **Pokefan531**: the GBA and Game Boy Color colors

## License

GNU General Public License, version 3. See [LICENSE](LICENSE).
