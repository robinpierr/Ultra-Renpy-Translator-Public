<div align="center">

# 🎮 Ultra Ren'Py Translator

**Traducí juegos Ren'Py, RPG Maker, Unity y Godot a tu idioma — automáticamente, en segundos.**
*Translate Ren'Py, RPG Maker, Unity & Godot games to your language — automatically, in seconds.*

[![Última versión](https://img.shields.io/github/v/release/robinpierr/Ultra-Renpy-Translator-Public?label=Descargar&style=for-the-badge)](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest)
[![Patreon](https://img.shields.io/badge/Patreon-Apóyanos-f96854?style=for-the-badge&logo=patreon)](https://www.patreon.com/cw/ultrarenpytranslator)
[![Discord](https://img.shields.io/badge/Discord-Únete-5865F2?style=for-the-badge&logo=discord)](https://discord.gg/TzaPdszWG)

</div>

---

## ⚡ Quick Start (English)

1. **[Download the latest `.zip`](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest)** → extract anywhere.
2. Run **`UltraRenpyTranslator.exe`** (portable — no Python needed).
3. Select your game's `.exe`, choose target language, pick **Bing (Ultra)** engine, hit **Translate**.
4. Play the game — it's now in your language. ✅

> 💡 **Tip:** Use **Bing (Ultra)** as the engine — it's the fastest and won't get your IP blocked.

---

## 📖 ¿Qué es?

**Ultra Ren'Py Translator** es una herramienta gratuita y portable para **traducir visual novels y juegos automáticamente** a cualquiera de **150+ idiomas**. No necesitás saber programar ni instalar nada: descargás, abrís, seleccionás el juego y traduce.

Funciona con:
- 🕹️ **Ren'Py** (6.x, 7.x, 8.x) — visual novels
- 🎲 **RPG Maker** (MV / MZ / XP / VX / VX Ace)
- 🧩 **Unity** (vía XUnity AutoTranslator + BepInEx)
- 👾 **Godot** (experimental)

---

## ⬇️ Descarga e instalación

1. Andá a **[Releases](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest)** y bajá el `.zip` más reciente (`UltraRenpyTranslator-vX.YY.zip`, ~70 MB).
2. **Extraé** el `.zip` en cualquier carpeta (Escritorio, Documentos, etc.).
3. Ejecutá **`UltraRenpyTranslator.exe`**.

> ✅ **100% portable.** No requiere instalar Python ni dependencias. No modifica tu sistema.
> 🔄 **Auto-actualizable.** El programa avisa cuando hay una versión nueva y se actualiza solo.

**Requisitos:** Windows 8 / 10 / 11 (64-bit).

---

## 🚀 Cómo usar (paso a paso)

1. **Seleccioná el juego** → botón "📂 Seleccionar Juego" → elegí el `.exe` del juego.
2. **Elegí el idioma destino** (ej. Español) en el desplegable "A:".
3. **Elegí el motor** de traducción → recomendado: **Bing (Ultra) ⚡🌐**.
4. *(Opcional)* Activá extras:
   - 🧑 **Preservar nombres de personajes** — no traduce nombres propios (John, Sakura, etc.)
   - 🔤 **Inyección de fuente** — para idiomas con caracteres especiales (japonés, ruso, árabe…)
   - 📜 **Traducir menú** — traduce también la UI del motor Ren'Py
5. Presioná **▶ INICIAR TRADUCCIÓN** y esperá (segundos a pocos minutos según el tamaño).
6. **Abrí el juego** — ya está en tu idioma. 🎉

Para revertir, usá el botón **🗑️ Borrar Traducción**.

---

## 🌐 Motores de traducción

| Motor | Velocidad | Recomendación |
|-------|-----------|---------------|
| **Bing (Ultra) ⚡🌐** | ⚡⚡⚡ Muy rápido (1000-4000 str/s) | ⭐ **Recomendado** — no bloquea tu IP |
| **Bing (Estable) 🛡️🌐** | ⚡⚡ Rápido | Si Bing Ultra falla |
| **Google (ULTRA/Turbo/Estable)** | ⚡ Variable | Calidad alta, pero Google puede bloquear tu IP con uso intensivo |
| **LLM (OpenRouter / Claude / OpenAI) 🤖** | 🐢 Más lento, máxima calidad | Para jerga, modismos y contenido que otros motores censuran *(requiere API key)* |

> ⚠️ **¿Google te da error de "rate-limit"?** Es normal con uso intensivo — Google bloquea IPs que traducen mucho. **Cambiá a Bing (Ultra)**: es más rápido y no tiene ese problema. El programa también cambia automáticamente al LLM si lo tenés configurado.

---

## ✨ Características

- 🧠 **Caché inteligente** — re-traducir un juego (o uno parecido) es casi instantáneo.
- 🤖 **3 motores de IA** (Claude, GPT, OpenRouter) para jerga, modismos y NSFW que Google censura.
- 🔴 **Traducción en vivo** estilo XUnity — el juego se traduce mientras jugás.
- 🧬 **Extracción profunda** — captura diálogos incluso en juegos con scripts empaquetados (`.rpa`) o custom.
- 🧑 **Preservar nombres de personajes** — opción para no traducir nombres propios.
- 🔤 **Inyección automática de fuentes** Unicode para idiomas asiáticos/cirílicos/árabes.
- 🐛 **Reporte de diagnóstico** — exportá un reporte si algo sale mal, para resolverlo rápido.
- 🔒 **Seguro** — conexiones HTTPS verificadas, sin telemetría invasiva.

---

## ❓ Solución de problemas

| Problema | Solución |
|----------|----------|
| **Google da "rate-limit" / 0% éxito** | Cambiá a **Bing (Ultra)**. Google bloquea IPs con uso intensivo (esperá 12-24h o usá VPN). |
| **El juego no se traduce / faltan diálogos** | Re-traducí con la última versión. Si persiste, exportá el **reporte de diagnóstico** y compartilo en Discord. |
| **Error al abrir el `.exe`** | Bajá la **última versión** (versiones viejas tenían bugs ya corregidos). |
| **El juego crashea al iniciar** | Borrá la traducción (🗑️) y re-traducí con la última versión. |
| **Caracteres raros / cuadrados** | Activá **🔤 Inyección de Fuente** antes de traducir. |

📄 Si el programa falla, revisá el archivo **`ultra_renpy_crash_log.txt`** (se genera junto al `.exe`) y compartilo para diagnóstico.

---

## 🤖 Configurar IA (opcional, avanzado)

El motor **LLM** traduce jerga, modismos y NSFW que Google/Bing no pueden. Es opcional y requiere una API key:

1. **OpenRouter** (recomendado): creá una cuenta gratis en [openrouter.ai](https://openrouter.ai), generá una API key.
   - Con ~$5 USD de crédito traducís miles de strings con Gemini Flash.
2. En el programa → sección **🤖 LLM Fallback** → pegá tu API key → guardá.
3. Elegí **"LLM (OpenRouter) 🤖"** como motor, o dejalo como fallback automático.

---

## 💜 Apoyá el proyecto

Esta herramienta es **gratis** y se mantiene gracias a la comunidad:

- ☕ **[Patreon](https://www.patreon.com/cw/ultrarenpytranslator)** — apoyá el desarrollo y desbloqueá features anticipadas.
- 💬 **[Discord](https://discord.gg/TzaPdszWG)** — soporte, reportar bugs, sugerencias y comunidad.

---

## ⚠️ Aviso legal

Ultra Ren'Py Translator es una **herramienta de traducción**. No incluye, distribuye ni descarga juegos. Usala únicamente con juegos que poseés legalmente. Las traducciones automáticas pueden contener errores. El proyecto no se responsabiliza por el uso que se le dé a la herramienta ni por el contenido de los juegos traducidos.

Las marcas Ren'Py, RPG Maker, Unity y Godot pertenecen a sus respectivos dueños. Este proyecto no está afiliado a ellos.

---

<div align="center">

**Hecho con 💜 para la comunidad de visual novels.**

[⬇️ Descargar](https://github.com/robinpierr/Ultra-Renpy-Translator-Public/releases/latest) · [💬 Discord](https://discord.gg/TzaPdszWG) · [☕ Patreon](https://www.patreon.com/cw/ultrarenpytranslator)

</div>
