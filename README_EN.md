# RVX AI TR

A userscript for Tampermonkey and compatible userscript managers. It helps translate missing strings on the [RVX Translations](https://rvxtranslate.vercel.app/) website into Russian.

## Features

- Supports the YouTube and YouTube Music translation pages.
- Translation providers: Gemini, DeepL, LibreTranslate, and MyMemory.
- Batch translation, retries for temporary errors, and a local translation cache.
- Placeholder and tag validation before inserting translations.
- Configurable string limit, overwrite option, and stop control.

## Installation

1. Install Tampermonkey or a compatible userscript manager.
2. **Enable user script execution.** Open your browser's extensions management page, select Tampermonkey, and turn on **Allow User Scripts** if this option is available. Some browsers may also require Developer mode to be enabled.
3. Open [rvx-ai-tr.user.js](./rvx-ai-tr.user.js), click **Raw**, and install the script.
4. Open the Russian YouTube or YouTube Music page on RVX Translations.
5. Choose a translation provider and configure its settings in the script panel.
6. Click **Перевести** (Translate). Review the result and click **Save Changes** on the website.

The script works on `/youtube/ru-rRU` and `/music/ru-rRU`. Set the string limit to `0` to process all found strings.

## Translation providers

- **Gemini** — requires an API key; the model can be configured in the panel.
- **DeepL** — requires an API key.
- **LibreTranslate** — supports a custom server URL; the script has a default public endpoint.
- **MyMemory** — no API key required.

Settings and translation cache are stored by the userscript manager. Do not publish or share your API keys.

## Note

Translations are inserted into the website's fields, but you must review them and click **Save Changes** to submit them. Always check the translations before saving.
