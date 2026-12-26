# BACKDROP

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.3, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Backdrop.png" height="380" alt="BACKDROP in VCV Rack">

Dresses up your whole rack: a background, a case around your modules, and new colours for NoiZee ToyZ faceplates. It has no jacks and doesn't change the sound.

## First use

1. Add BACKDROP anywhere in your rack.
2. With **LOOK** lit, click **THEME** and choose one. It sets the background and the case together.
3. Change any part you like on the other pages.

Add only one BACKDROP. A second one does nothing while the first is there.

Choices are shown as keys, in numbered pages. Scroll to turn the pages.

## LOOK

| Page | What it does |
|---|---|
| **BG** | More than 100 backgrounds. **OFF** shows your picture instead. |
| **COLOUR** | The main colour |
| **IMAGE** | 69 built-in pictures, or your own. **LOAD FILE** opens a picture. **MY FOLDER** opens a folder: pictures you put there show up here. |
| **THEME** | A background and a case that go together |
| **PRESET** | **SAVE AS** keeps your look, and your saved ones are listed here |

## CASE

| Page | What it does |
|---|---|
| **CASE** | The style of case |
| **MATERIAL** | Builds the case in a wood or another material |
| **DEPTH** | How deep the case looks |
| **SHADOW** | On or off |
| **FACES** | Faceplate colour for every NoiZee ToyZ module: GREY, MIDNIGHT, GREEN, RED or STEEL. **PANELS** switches them all between dark and light. |

## SIDES

| Key | What it does |
|---|---|
| **OFF** | Only the case |
| **PANELS** | Side panels, with their material, shape and finish |
| **EARS** | Metal rack ears, with no case |

You can have panels or ears, not both. **MORE** turns the case or background off, and shows or hides the NoiZee ToyZ name.

## DREAM and COLLAPSE

- **DREAM** opens [DREAM LAB](https://github.com/NoiZeeToyZ/SynTHBloK/blob/master/docs/modules/DreamLab.md), which draws new backgrounds. Press it again to close it.
- **COLLAPSE** folds BACKDROP down to 7 HP. Press **EXPAND** to open it.

## Right-click menu

Everything on the screen is here too, along with:

- fine-tuning for the size and position of your picture
- **Reset the case options**
- **Open the case library folder**, to add your own cases in `cases.json`

## In this repo

Module: **BACKDROP**. Code as in SynTHBloK 2.4.3:

- [`src/BackdropOrder.hpp`](src/BackdropOrder.hpp)
- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/DreamEngine.hpp`](src/DreamEngine.hpp)
- [`src/DreamLab.hpp`](src/DreamLab.hpp)
- [`src/DreamMath.hpp`](src/DreamMath.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/MixLook.hpp`](src/MixLook.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztKnobLook.hpp`](src/NztKnobLook.hpp)
- [`src/NztLook.hpp`](src/NztLook.hpp)
- [`src/NztSoftKey.hpp`](src/NztSoftKey.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/NztWordKey.hpp`](src/NztWordKey.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/SynTHBloKBackdrop.cpp`](src/SynTHBloKBackdrop.cpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Backdrop/commits): updates from SynTHBloK
- [Every change to `src/SynTHBloKBackdrop.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKBackdrop.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
