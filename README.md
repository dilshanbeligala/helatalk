# HelaTalk · Sinhala Translation Assistant
**Speak freely. Connect globally.**  
Version 1.1.0 — improved developer preview, 31 December 2026.

HelaTalk is an independent Manifest V3 Chrome / Microsoft Edge extension for translating English, Sinhala (සිංහල), and Singlish in WhatsApp Web. It uses our original Arctic Intelligence blue / cyan branding. It is not affiliated with or endorsed by WhatsApp or Meta.

[Download HelaTalk 1.1.0 (ZIP)](HelaTalk-1.1.0.zip) · [Previous version](HelaTalk-1.0.0.zip)

## What’s new in 1.1.0
- Free full-message translation via the optional MyMemory service, including Unicode-safe chunking for long text; up to 12,000 characters with the local model. Online mode is restricted by its daily allowance.
- Better Singlish spelling variants, language detection and mixed-language handling.
- Standalone code/number/link lines and message layout preserved; translation quality depends on the engine.
- More flexible WhatsApp text detection, compact inline results, and a **Translate selection** alternative.
- Settings opened directly from WhatsApp, online setup shortcut, daily usage display, private local connection test, and local startup scripts.
- Automatic incoming translation is paced, separately consented online, and no longer capped at ten attempts per chat.
- No paid API, paid account or store listing required.

## Install HelaTalk (Windows, macOS or Linux)

**Upgrade from 1.0.0:** extract the new ZIP. Replace the old extension folder contents (or remove the old unpacked extension and load the new HelaTalk/extension folder). Reload the extension at chrome://extensions and refresh WhatsApp Web. Do not run both versions together.

1. Extract the entire HelaTalk ZIP file into a normal folder on your computer. Do not try to load the ZIP directly.
2. In Chrome, type `chrome://extensions` in the address bar. In Edge, use `edge://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the **HelaTalk/extension** folder (the folder containing `manifest.json`).
5. Pin HelaTalk using the browser's extensions menu.
6. Open https://web.whatsapp.com/ and sign in to your own account as normal. Reload the page after installing or updating the extension.
7. Click a conversation. Use **Translate** under a supported rendered message, or **HelaTalk · Translate reply** beside the message composer. Use the extension popup to translate text manually even without WhatsApp.

### Quick smoke test
- Open the HelaTalk popup, click **Try an example**, then **Translate message**. “Mama heta ennam” produces “I will come tomorrow” from the offline phrasebook.
- Paste “Good morning!” with automatic source and target. Expected: “සුබ උදෑසනක්”.
- Paste “මම හෙට එන්නම්”. Expected: “I will come tomorrow”.
- Try a novel sentence. Offline mode should clearly tell you it needs a translation engine, rather than pretending to translate it.
- In an open chat, translate a displayed plain text message. For outgoing text, review the result and click **Insert as draft** or **Copy**. Send it yourself only if correct.
- Use **Pause here** to pause that conversation for this tab session. **Resume here** restores it.
- In extension Settings, activate automatic incoming translation if desired. It is off by default. Automatic requests are paced one at a time, and apply only to visible rendered incoming messages. Online translation also requires separate automatic consent. Manual buttons remain available.

## Choose a translation engine

### 1. Offline phrasebook (default, no setup)
Curated everyday and work-related phrases in three input formats. Case and ending punctuation are normalized. English and Sinhala exact matches translate in both directions; common Singlish aliases translate into either language. Unknown text is explicitly identified rather than guessed. For new Singlish sentences, an expanded word dictionary can perform approximate Sinhala conversion, preserving unrecognized or code-mixed tokens; review carefully. This is not a general-purpose AI translator.

### 2. Free-quota online translation (optional, no API key)
For broader English/Sinhala translation:
- Open HelaTalk → **Settings** → **Translation engine** → **MyMemory**.
- Read the privacy notice, enable your consent and click **Authorize online access**.
- Only the text you choose to translate is transmitted for manual requests; automatic network translation is separately opt-in and requires the auto-translate switch. Do not use this mode for confidential chats, passwords, banking or visa documents. 
- MyMemory is a third-party service, may process/store queries under its own terms, and its anonymous free quota is currently documented as 5,000 characters per day. Single calls have a 500 UTF-8 byte input ceiling; Sinhala text typically uses multiple bytes per character. HelaTalk splits long text into smaller requests and tracks an additional device-local 5,000-character daily budget (attempted queries count, and the provider can impose its own quota). Text is not persisted; only the daily usage number is stored. The provider quota is not unlimited.
- Availability, Sinhala quality, rate limits and free access may change. No provider account, paid API key or payment is included. The live endpoint has not been tested in the build environment; the adapter is tested with mocked responses.
- HelaTalk uses only the read/translate endpoint. It never contributes messages to the public translation memory.
- Docs: https://mymemory.translated.net/doc/spec.php and https://mymemory.translated.net/doc/usagelimits.php

### 3. Private local machine translation (optional, separate setup)
Use the included Python server to translate new Sinhala and English sentences with the open-weight M2M100 model without transmitting the messages to an online translation provider. The first launch requires an Internet connection to install dependencies and download the model (~1.94 GB weights plus dependencies). Local engine performance depends on your hardware. The model is MIT-licensed according to its model card, and Sinhala is documented as supported. Model weights and dependencies are **not bundled** in this ZIP.

**macOS / Linux (Terminal)** — from the extracted HelaTalk directory:

```sh
cd local-engine
bash start-mac.sh
```

For manual setup, run these commands instead:

```sh
cd local-engine
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python server.py
```

**Windows PowerShell**: Run `cd local-engine` then `powershell -ExecutionPolicy Bypass -File .\start-windows.ps1` in a terminal after reviewing the script. Alternatively, manually:
```powershell
cd local-engine
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe server.py
```

When the terminal says "HelaTalk local engine ready", copy the displayed token. Open HelaTalk settings, choose **Local M2M100**, paste the token and authorize localhost. Click **Check local connection**. Keep the terminal open while using it. The token regenerates at each startup unless you set a strong unique `HELATALK_TOKEN` environment variable. Avoid sharing that token. To operate offline after a successful model download, start the server with `python server.py --offline`. Stop with Ctrl+C.

The local server binds only to 127.0.0.1:8787, rejects unexpected hosts and requires the token. It does not log or persist messages. It uses the official Meta repository with PyTorch 2.6+ weights-only loading, and has no custom remote-code execution. Model inference has not been executed in this restricted build environment; test it on your machine before relying on it.

Model: https://huggingface.co/facebook/m2m100_418M  
Singlish is approximated with curated phrase matches and word-to-Sinhala preprocessing, not a trained Singlish model.

## Implemented feature scope

- Independent original HelaTalk icon and Arctic Intelligence interface, light/dark/system themes.
- Standalone popup translation; source detection or explicit source selection; English and Sinhala target selection.
- Inline manual translation on supported WhatsApp Web text messages, source language overrides, copy and hide. Select message text and click Translate selection near the composer when an inline button is missing.
- Opt-in automatic incoming text translation (visible, recently rendered messages).
- Reply editor, editable translation preview, copy or insert draft with confirmation before replacing nonempty text.
- Session-only pause per chat and global pause.
- Optional MyMemory and local model integrations. Offline phrasebook available immediately.
- No automatic sending, account login, telemetry, conversation export, or conversation history storage.
- Browser permissions limited to WhatsApp Web + storage, with optional fixed provider/localhost permissions.

## Known limits / next release
- WhatsApp Web's private DOM structure changes; these best-effort selectors are not an official WhatsApp integration. The popup can still translate copied text if inline controls do not appear. Live account testing is required. Some quoted/replied, image, media, link preview, voice, sticker and multi-part messages may be skipped. Only plain supported text is translated; no voice/OCR.
- Auto-detection is heuristic and can misclassify short or code-mixed text. For ambiguity, select a language explicitly.
- Automatic translation is deliberately bounded; not an unlimited background chat translator. Per-chat pause is held in memory and may merge chats with identical display names or reset on reload.
- Machine translation may be inaccurate. Review before sending, especially formal, financial, legal or immigration messages.
- General AI tone rewriting, context-aware replies, OCR and voice translation are later roadmap items, not included.
- This is a manually installable developer preview, not a store-reviewed or published production extension. Current live WhatsApp Web behavior, online provider response quality, and local model inference are unverified. Store submission and trademark/name verification are not performed by this build.

## Project structure

```
extension/        Installable Manifest V3 package
  lib/           Core language detection, phrasebook, validation
  background.js  Translation service worker
  content.js      WhatsApp integration
  content.css     Scoped styles
  popup.*        Translator and settings UI
  icons/         Original HelaTalk logo
local-engine/    Optional local M2M100 translator
tests/           Unit tests, mocked service worker and Chromium fixture
docs/            Test report, privacy policy, architecture
```

## Test and develop
No build step or dependency installation is needed for the browser extension. From HelaTalk:
```sh
node --test tests/*.test.mjs
python -m py_compile local-engine/server.py
```
For a browser integration test, install Playwright and its managed Chromium separately (network needed) and run:
```sh
npm install
npx playwright install chromium
npm run test:browser
```
Set `CHROMIUM` to a Chromium executable path to use an alternative binary. The browser tests use an original simulated chat fixture at an intercepted WhatsApp Web URL; they do not access any real chat or require login. The test runner needs a Chromium version allowing unpacked extensions and the browser test may require a headed desktop depending on Chromium build.

See the test report and privacy policy in the ZIP (HelaTalk/docs/).
