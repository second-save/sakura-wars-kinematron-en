# Sakura Wars: Kinematron Flower Division Mail — English translation (Dreamcast)

A fan translation of *Sakura Taisen Kinematron Hanagumi Mail* (Sega / Red, Dreamcast), サクラ大戦 キネマトロン花組メール. **Version 1.0**, 1 disc.

The e-mail program of the series: write illustrated letters with stamps, stationery and pictures of the Flower Division.

![Sakura Wars: Kinematron Flower Division Mail in English](docs/media/sakura-wars-kinematron-en.gif)

| | | |
|---|---|---|
| ![](docs/media/01_title.png) | ![](docs/media/02_dial.png) | ![](docs/media/03_write-mail.png) |
| ![](docs/media/04_editor.png) | ![](docs/media/05_letter-menu.png) | ![](docs/media/06_letter-paper.png) |
| ![](docs/media/07_letter.png) | ![](docs/media/08_stamps.png) | ![](docs/media/09_network.png) |

## Translation status

| Part | Status |
|---|---|
| Menus, messages, help, address book, album | English |
| Stamps, stationery and letter tools | English |
| On-screen kana keyboard | Japanese kana, plus Latin letters and digits (keys in English) |
| Dream Passport web browser on the disc | Japanese |

No honorifics. One glossary keeps names, places and terms the same in all eight Dreamcast games of the series.

The other games: [Sakura Wars](https://github.com/second-save/sakura-wars-1-en), [Sakura Wars 2](https://github.com/second-save/sakura-wars-2-en), [Sakura Wars 3](https://github.com/second-save/sakura-wars-3-en), [Sakura Wars 4](https://github.com/second-save/sakura-wars-4-en), [The Struggles of Ichiro Ogami](https://github.com/second-save/struggles-of-ichiro-ogami-en), [Sakura Wars Online](https://github.com/second-save/sakura-wars-online-en).

## Applying the patch
You need your own copy of the game as GDI. On each disc only the last data track changes:

| track3.bin | Japanese SHA-1 | patched SHA-1 |
|---|---|---|
| Disc 1 | `ee736d9ad11e5e6e63eba4978641d95146594ade` | `d040a9f189207f8388e2fd712e981863c823d167` |

Download the zip from the [Releases page](https://github.com/second-save/sakura-wars-kinematron-en/releases/latest) and apply it with [xdelta3](https://github.com/jmacd/xdelta) or [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher):

```
xdelta3 -d -s track3.bin disc1-track03.xdelta track3.en.bin   # Disc 1
```

Put each new file in place of `track3.bin`, under the same name, and keep the `.gdi` and the other tracks. A checksum error means your image is a different dump.

## Known issues
- Tested in the Flycast emulator only, not on a real Dreamcast. It was checked by jumping to scenes and battles, not by playing from start to finish. If a line overflows, reads wrong or a scene misbehaves, please open an issue with a screenshot.
- The mail service closed long ago: letters can be made and saved, but sending and receiving are gone and could not be tested.
- Unused leftovers of other mail programs on the disc stay as they are.
- Saves from the Japanese version were not tested with the patch: start a new game.

## Building from source
This repository holds the shared source of all eight translations. Python 3 with `numpy` and `pillow`, ffmpeg, xdelta3 and your own discs; `AGENTS.md` lists the commands, `docs/status.md` what was checked, `docs/formats-*.md` the file formats, `glossary.md` the names.

Unofficial fan work, not affiliated with Sega or Red. No game data is distributed: do not ask for discs or pre-patched images. Translated with AI assistance (Claude) and checked in the emulator.

If you enjoy it: [ko-fi.com/second_save](https://ko-fi.com/second_save)
