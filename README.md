<div align="center">

# Ultra Translator — game translator for every engine

**Translate Ren'Py, RPG Maker, Unity, Unreal Engine (UE4 / UE5), Godot, TyranoScript, Wolf RPG Editor and GameMaker games into 208 languages.**
Free, portable, Windows. With **Babelith**, the game translates itself while you play.

*Formerly Ultra Ren'Py Translator.*

[![Download](https://img.shields.io/github/v/release/robinpierr/Ultra-Renpy-Translator-Public?label=Download&style=for-the-badge)](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest)
[![Website](https://img.shields.io/badge/Website-ultra--translator.com-7c5cff?style=for-the-badge)](https://www.ultra-translator.com/)
[![Patreon](https://img.shields.io/badge/Patreon-Support-f96854?style=for-the-badge&logo=patreon)](https://www.patreon.com/cw/ultrarenpytranslator)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord)](https://discord.gg/EdNg5cBQgZ)

**[ultra-translator.com](https://www.ultra-translator.com/)** · [All engines](https://www.ultra-translator.com/engines) · [Español](#español)

</div>

---

## Quick start

1. **[Download the latest `.zip`](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest)** and extract it anywhere.
2. Run **`UltraRenpyTranslator.exe`** — portable, no Python needed, it updates itself.
3. Drop the game folder in. It detects the engine and opens the right tab.
4. Pick the language and translate — or install Babelith to translate live while you play.

**Requirements:** Windows 8 / 10 / 11, 64-bit.

---

## Supported game engines

| Engine | Versions | Full translation (before you play) | Babelith (live, in-game) |
|---|---|---|---|
| [**Ren'Py**](https://www.ultra-translator.com/renpy) | Ren'Py 7 and 8 · .rpyc · .rpa | ✅ `tl/` files | ✅ |
| [**RPG Maker**](https://www.ultra-translator.com/rpg-maker) | MV · MZ · XP · VX · VX Ace | ✅ data files | ✅ MV / MZ |
| [**Unity**](https://www.ultra-translator.com/unity) | Mono · IL2CPP | ✅ through the plugin's cache | ✅ |
| [**Unreal Engine**](https://www.ultra-translator.com/unreal-engine) | UE4 · UE5 | — | ✅ |
| [**Godot**](https://www.ultra-translator.com/godot) | Godot 3 · Godot 4 (up to 4.7) | ✅ Godot 4 | ✅ |
| [**TyranoScript**](https://www.ultra-translator.com/tyranoscript) | .ks · .asar | ✅ scripts | ✅ |
| [**Wolf RPG Editor**](https://www.ultra-translator.com/wolf-rpg) | 2.0x · 2.1x · 2.2x | — | ✅ |
| [**GameMaker**](https://www.ultra-translator.com/gamemaker) | data.win · YYC | ✅ data.win + .ini/.txt | — |

### Ren'Py translator
Extracts dialogue, choices and interface text, decompiles `.rpyc` scripts and `.rpa` archives, and writes the translation into Ren'Py's own `game/tl/` folder with a startup script that switches the language. Babelith translates live from inside the game, with Google, Bing or a local AI (Ollama, LM Studio). It also ports the translated game to Android (JoiPlay folder or APK).
→ [How the Ren'Py translator works](https://www.ultra-translator.com/renpy)

### RPG Maker translator (MV, MZ, VX Ace, VX, XP)
Translates dialogue, database and menus in the game's data files after a backup, with font-size (MV/MZ) and window-size (VX Ace) options; encrypted XP / VX / VX Ace archives can be decrypted. On MV and MZ, Babelith is a plugin that translates live — including text built by plugins at runtime or decrypted by anti-translation plugins.
→ [How the RPG Maker translator works](https://www.ultra-translator.com/rpg-maker)

### Unity game translator (Mono and IL2CPP)
Babelith installs as a BepInEx plugin (BepInEx 5 for Mono, 6 for IL2CPP — installed for you) and translates from inside the game: Unity UI and TextMeshPro text, Unity Localization tables, text inside images on IL2CPP, and fallback fonts for Chinese, Japanese and Korean. Shift+B opens its panel.
→ [How the Unity translator works](https://www.ultra-translator.com/unity)

### Unreal Engine translator (UE4 and UE5)
Unreal games are packed and compiled, so Babelith goes inside as a **UE4SS** mod (bundled) and translates live: UMG menus and dialogue, voice subtitles, and — for games whose interface is written in C++ (Slate) — their data and, when the game ships its `.pdb`, the menus, dialogue and choices themselves. Texts travel through a file bridge to the app, or to a hidden translator if the app is closed. Shift+B opens the in-game panel. Tested on UE 4.24, 4.27, 5.5 and 5.8.
→ [How the Unreal Engine translator works](https://www.ultra-translator.com/unreal-engine)

### Godot game translator (Godot 3 and 4)
Translates a Godot 4 game's data pack and repacks the `.exe` with a backup (with an optional capture mode for menus built on the fly); Babelith translates Godot 3 and 4 games live. Free with a Patreon follow.
→ [How the Godot translator works](https://www.ultra-translator.com/godot)

### TyranoScript translator
Rewrites the `.ks` scripts — and rebuilds `.asar` packs — after a backup, or Babelith translates live through the engine's own tag events.
→ [How the TyranoScript translator works](https://www.ultra-translator.com/tyranoscript)

### Wolf RPG Editor translator
Babelith translates messages, choices, menus and the database once and serves them to the game through a small library next to it, without modifying the game's files. Wolf 2.x only draws Shift-JIS text, so accents are lost and only Latin-alphabet languages, Russian and Greek can be shown.
→ [How the Wolf RPG Editor translator works](https://www.ultra-translator.com/wolf-rpg)

### GameMaker translator
Rewrites the text inside `data.win` and the `.ini` / `.txt` files the game reads, with a backup and one-click restore. Works with games compiled to native code (YYC).
→ [How the GameMaker translator works](https://www.ultra-translator.com/gamemaker)

---

## Translation services

None of them needs an account, except the cloud AI, which uses your own key.

| Service | How it works |
|---|---|
| **Bing (Ultra)** — default | Microsoft's translator, a whole batch per request |
| **Bing (Estable)** | The bing.com translator |
| **Google** (ULTRA · Turbo · Estable · Chrome · Lotes) | Google's web translator, each with its own speed and rate limit |
| **Multi-Engine** | Rotates Bing and Google and skips whichever is rate-limiting you |
| **Local AI** | Ollama, LM Studio or llama.cpp on your own machine — private and free |
| **Cloud AI** | OpenRouter, Claude or OpenAI, with your own API key |
| **OCR** | A live OCR translator reads text on screen (Windows OCR); Ren'Py images can be translated and redrawn in place |

---

## Babelith: live in-game translation

Babelith goes inside the game and translates what appears while you play, including text no tool can extract in advance — menus, plugin text, anything built at runtime. On most engines you can change the language from a panel inside the game (Shift+B).

| | Free | Free Patreon follow | Any paid tier | Gold |
|---|:-:|:-:|:-:|:-:|
| Translate Ren'Py, RPG Maker, Unity, GameMaker, TyranoScript games | ✅ | ✅ | ✅ | ✅ |
| Every translation service and tool | ✅ | ✅ | ✅ | ✅ |
| Godot · Android port (JoiPlay / APK) | | ✅ | ✅ | ✅ |
| Babelith | | 2 games a week | ✅ unlimited | ✅ unlimited |
| Babelith inside Android APKs | | | ✅ | ✅ |
| Your signature in the Babelith panel · Godot banner removed | | | | ✅ |

Tiers and prices: **[Patreon](https://www.patreon.com/cw/ultrarenpytranslator)**.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| **Google says "rate-limit" / nothing translates** | Switch to **Bing (Ultra)** or **Multi-Engine**. Google limits IPs that translate a lot. |
| **Missing lines after translating** | Update to the latest version and translate again. On supported engines, Babelith covers text that can't be extracted in advance. |
| **Empty boxes instead of letters** | The game's font lacks those characters. On Unity, Babelith adds fallback fonts for Chinese, Japanese and Korean. |
| **The game crashes after translating** | Remove the translation (or restore the backup) from the app and report it on Discord with the diagnostic report. |

If the app itself fails, it writes **`ultra_renpy_crash_log.txt`** next to the `.exe` — share it on [Discord](https://discord.gg/EdNg5cBQgZ).

---

## Español

**Ultra Translator** (antes Ultra Ren'Py Translator) traduce juegos de **Ren'Py, RPG Maker, Unity, Unreal Engine, Godot, TyranoScript, Wolf RPG y GameMaker** a 208 idiomas. Gratis, portable y para Windows. Con **Babelith**, el juego se traduce solo mientras juegas.

1. [Descarga el `.zip`](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest) y extráelo donde quieras.
2. Abre **`UltraRenpyTranslator.exe`**: no hace falta Python y se actualiza solo.
3. Suelta la carpeta del juego: detecta el motor y abre la pestaña que corresponde.

Qué hace con cada motor, explicado: [Ren'Py](https://www.ultra-translator.com/es/renpy) · [RPG Maker](https://www.ultra-translator.com/es/rpg-maker) · [Unity](https://www.ultra-translator.com/es/unity) · [Unreal Engine](https://www.ultra-translator.com/es/unreal-engine) · [Godot](https://www.ultra-translator.com/es/godot) · [TyranoScript](https://www.ultra-translator.com/es/tyranoscript) · [Wolf RPG](https://www.ultra-translator.com/es/wolf-rpg) · [GameMaker](https://www.ultra-translator.com/es/gamemaker) — [todos los motores](https://www.ultra-translator.com/es/engines).

---

## Support the project

- **[Patreon](https://www.patreon.com/cw/ultrarenpytranslator)** — supporters get Babelith without limits and keep the project moving.
- **[Discord](https://discord.gg/EdNg5cBQgZ)** — help, bug reports and suggestions.

---

## Legal notice

Ultra Translator is a **translation tool**. It does not include, distribute or download games. Use it only with games you legally own. Machine translations can contain mistakes.

Ren'Py, RPG Maker, Unity, Unreal Engine, Godot, TyranoScript, Wolf RPG Editor and GameMaker are trademarks of their respective owners. This project is not affiliated with any of them.

<div align="center">

[Download](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest) · [Website](https://www.ultra-translator.com/) · [Discord](https://discord.gg/EdNg5cBQgZ) · [Patreon](https://www.patreon.com/cw/ultrarenpytranslator)

</div>
