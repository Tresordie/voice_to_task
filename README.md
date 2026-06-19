> 🇨🇳 中文说明请见 [README.zh-CN.md](./README.zh-CN.md)

# 📚 English Learning Assistant

> An intelligent, browser-based English learning assistant for elementary school students. Powered by any OpenAI-compatible LLM API, with native pronunciation, study history, and one-click export to Markdown / HTML notes.

**Version:** `v4.0`

---

## ✨ Overview

**English Learning Assistant** is a single-file, zero-dependency web app designed to make English vocabulary learning fun, efficient, and self-paced for young learners. Type any word, phrase, or even a Chinese term, and the app calls an LLM to generate a rich, structured study card — phonetics (UK/US), part of speech, bilingual definitions, usage notes, example sentences, synonyms, antonyms, and memory tips.

Everything runs **100% in the browser**. No backend, no database, no build step — just open the HTML file and start learning. All data (API config, study history, current session) is persisted in `localStorage`, and daily notes can be exported as standalone `.md` / `.html` files with **UTC+8 timestamps**.

---

## 🎯 Key Features

| Category | Features |
|----------|----------|
| 🤖 **LLM-Powered Learning** | Works with any OpenAI-compatible API (OpenAI, Ollama, SiliconFlow, or custom). Returns a structured JSON study card for every query. |
| 🔊 **Text-to-Speech** | Browser-native `SpeechSynthesis` pronunciation. Adjustable rate, selectable English voice, and a one-click "🐢 Slow" mode for beginners. |
| 📝 **Study History** | Last 50 entries auto-saved locally. Click any entry to reload it instantly. |
| 💾 **Daily Export** | One-click export of *today's* learnings as both **Markdown** and a **standalone styled HTML** page. Files are named with `UTC+8` timestamps. |
| 🌐 **Auto-save Session** | Your input and last result are restored on page reload — never lose work. |
| 📱 **Responsive Design** | A polished, animated, mobile-friendly UI built with pure CSS. |

---

## 📂 Project Structure

```
English/
├── english_learning.html   # 🚀 Main app (single-file, open in browser)
├── README.md                # 📖 English documentation (this file)
└── README.zh-CN.md          # 📖 Chinese documentation
```

> The entire application lives in a single HTML file — no installation, build step, or dependencies required.

---

## 🚀 Quick Start

### 1. Get an API Key
The app supports any **OpenAI-compatible** chat-completions endpoint. Built-in presets:

| Preset | Endpoint | Default Model |
|--------|----------|---------------|
| 🤖 OpenAI | `https://api.openai.com/v1` | `gpt-3.5-turbo` |
| 🏠 Ollama (local) | `http://localhost:11434/v1` | `llama2` |
| 🇨🇳 SiliconFlow | `https://api.siliconflow.cn/v1` | `Pro/deepseek-ai/DeepSeek-V3` |
| ⚡ Custom | *your own* | *your own* |

### 2. Launch the App
Double-click **`english_learning.html`** to open it in any modern browser (Chrome / Edge / Firefox recommended). No installation or server required.

### 3. Configure
1. Click a **preset card** (or pick *Custom*).
2. Enter your **API Key** and confirm the **Model Name**.
3. Click **🔌 Test Connection** → on success, click **💾 Save Config**.

### 4. Learn
- Type a word/phrase (e.g. `apple`, `hello world`) or a Chinese term (e.g. `苹果`) into the text area.
- Click **🔍 Learn Word** → a structured study card appears.
- Use the **🔊 Pronunciation** panel to hear the word at normal or slow speed.
- Each lookup is automatically saved to **Study History**.

### 5. Export Today's Notes
Click **💾 Save Today's Content**. The browser downloads two files named with a **UTC+8** timestamp:

```
2026-06-19_14-30-45-英语学习笔记.md
2026-06-19_14-30-45-英语学习笔记.html
```

- The **Markdown** file includes a table of contents, info tables, examples, synonyms/antonyms, and memory tips — perfect for Obsidian / GitHub / VS Code.
- The **HTML** file is a self-contained, styled page you can open anywhere or print to PDF.

> ⚠️ If the browser blocks the second download, allow pop-ups for this page (the 500 ms gap between downloads avoids some browsers' "multiple download" interception).

---

## 🧠 How It Works

1. The app sends the learner's input to your configured LLM with a system prompt that requests a **strict JSON schema**:
   ```json
   {
     "word": "", "phonetic_uk": "", "phonetic_us": "", "part_of_speech": "",
     "chinese_meaning": "", "english_definition": "", "usage": "",
     "examples": [{"en": "", "zh": ""}],
     "synonyms": [], "antonyms": [], "memory_tip": ""
   }
   ```
2. The JSON is parsed and rendered into animated **result cards**.
3. Each result is stored in `localStorage` (`learningHistory`, up to 50 items).
4. On export, the saved HTML cards are parsed back into clean Markdown / standalone HTML using dedicated extraction helpers (`extractText`, `extractSection`, `extractExamples`).

---

## ⚙️ Technical Details

- **Stack:** Vanilla HTML + CSS + JavaScript. No frameworks, no build tools, no dependencies.
- **Persistence:** Browser `localStorage` (API config, session, history).
- **TTS:** Web Speech API (`SpeechSynthesis`).
- **Export:** `Blob` + `<a download>` triggers a native browser download.
- **Timestamps:** All exported filenames and "today" filtering use **UTC+8 (Beijing Time)**, computed independently of the host machine's timezone.

---

## 🔒 Privacy

- Your **API Key** is stored **only** in your browser's `localStorage` and is sent **only** to the API endpoint you configure.
- There is **no third-party tracking, no analytics, no telemetry**.
- All learning history lives locally on your device. Clearing your browser data removes everything.

---

## 🛣️ Roadmap

Ideas for future versions:

- [ ] Spaced-repetition (SRS) review mode
- [ ] Import / merge previously exported `.md` notes
- [ ] Dark mode
- [ ] Offline dictionary fallback
- [ ] Multi-language UI

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes
4. Open a Pull Request

Please keep the single-file, zero-dependency philosophy where possible.

---

## 📄 License

This project is released under the **MIT License** — see the `LICENSE` file for details. You are free to use, modify, and distribute it.

---

## 🙏 Acknowledgements

- Built for young learners 🧒📚
- Inspired by the OpenAI Chat Completions API spec
- Thanks to all the open LLM providers (OpenAI, Ollama, SiliconFlow, DeepSeek) that make this possible

---

<div align="center">

**✨ Generated with care · Keep learning, keep growing! ✨**

`v4.0`

</div>
