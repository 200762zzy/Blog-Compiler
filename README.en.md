<div align="center">

# Blog Compiler

English | [简体中文](README.md)

📝 Typora notes → AI rewrite → Image upload → One-click publishing to CSDN, Juejin (掘金) and Cnblogs (博客园)

[![GitHub release](https://img.shields.io/github/v/release/200762zzy/Blog-Compiler?style=flat-square)](https://github.com/200762zzy/Blog-Compiler/releases)
[![GitHub stars](https://img.shields.io/github/stars/200762zzy/Blog-Compiler?style=flat-square)](https://github.com/200762zzy/Blog-Compiler/stargazers)
[![GitHub license](https://img.shields.io/github/license/200762zzy/Blog-Compiler?style=flat-square)](https://github.com/200762zzy/Blog-Compiler/blob/main/LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/200762zzy/Blog-Compiler/releases)
[![Platforms](https://img.shields.io/badge/Platform-CSDN%20|%20掘金%20|%20博客园-6A5ACD?style=flat-square)](https://github.com/200762zzy/Blog-Compiler/releases)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://makeapullrequest.com)

</div>

---

## Overview

Ever tried turning your Typora notes into a post on CSDN?

> - CSDN can't display images that point to files on your computer.
> - Your notes sound a little too casual for a blog post.
> - Formatting the post, uploading images and adding tags by hand can take half an hour.

**Blog Compiler reads your notes, rewrites them, uploads the images and publishes your post in one go.**

---

## Workflow

```
📄 Typora .md file
    │
    ▼
┌───────────────────────┐
│  Parse Markdown       │  ← Count paragraphs, code blocks, tables and images
├───────────────────────┤
│  🤖 AI rewrite        │  ← Turn notes into a blog post (optional)
├───────────────────────┤
│  🖼️ Process images    │  ← Image hosting, base64 or Juejin's own CDN
├───────────────────────┤
│  📤 Publish           │  ← Post to CSDN, Juejin and Cnblogs at once
└───────────────────────┘
```

---

## Features

### 📄 Markdown parsing

Blog Compiler recognizes headings, paragraphs, code blocks, tables and images, and shows live counts as you work.

### 🤖 AI rewriting

Enter your API key in ⚙ Settings (设置). Click “Refresh model list” (刷新模型列表) to see which models each provider currently offers.

| Provider | Example models |
|----------|----------------|
| OpenAI | `gpt-5.5` / `gpt-5.4-mini` |
| DeepSeek | `deepseek-v4-pro` / `deepseek-flash` |
| Moonshot AI (Kimi) | `kimi-k3` / `kimi-k2.6` |
| Alibaba Qwen | `qwen3.8-max` / `qwen3.8-flash` |
| Zhipu AI (GLM) | `glm-5.3` / `glm-4.7` |
| SiliconFlow / Volcengine Ark / OpenRouter / Ollama | Any OpenAI-compatible model (fetched dynamically) |
| Custom | Any OpenAI-compatible model |

### 🖼️ Image processing

| Mode | What it does | When to use it |
|------|--------------|----------------|
| **Upload to scdn.io** | Automatically uploads images to scdn.io, an image hosting service with a CDN in China | CSDN and Cnblogs |
| **Upload to Juejin's CDN** | Uploads images to `byteimg.com` via ByteDance ImageX | Runs automatically when you publish to Juejin |
| **Generate alt text** | Uses AI to describe each image and removes its file path | When you plan to drag images into the editor yourself |
| **Keep original paths** | Leaves image paths untouched | Local previews |
| **Embed as base64** | Embeds images directly in the post at publish time | A fallback that works even if every upload fails |

### 📤 One-click publishing across platforms

| Platform | Sign-in method | Publishing method | Image hosting |
|----------|----------------|-------------------|---------------|
| **CSDN** | Scan a QR code with WeChat in the system WebView2 window | x-ca-signature API | scdn.io |
| **Juejin** | Scan a QR code in the system WebView2 window | Cookie-based API | ByteDance ImageX CDN (automatic) |
| **Cnblogs** | Enter your cookie in Settings | XML-RPC | scdn.io |

> Sign-in uses the system WebView2 runtime, which comes preinstalled on most Windows 10 and 11 systems. This keeps the download around 77 MB by leaving out QtWebEngine. If WebView2 isn't available, you can paste your cookie manually.

- **Stay signed in** — Blog Compiler saves cookies after sign-in so you can pick up where you left off next time.
- **Automatic titles** — The first `# ` heading becomes the post title. You can edit it before publishing.
- **Tags and categories** — Set these separately for each platform before you publish.
- **Parallel or sequential publishing** — Publish to all selected platforms at once or one at a time.
- **Live log** — Follow each step in the log panel.
- **Embedded base64 images** — This fallback keeps images in the post even if hosting fails, at the cost of a larger document.

### 📤 Export

- Save a `.md` file with a confirmation prompt before overwriting an existing file.
- Copy the post to the clipboard and paste it straight into an editor.
- Automatically adapt Markdown to each platform, including tables and code blocks on CSDN and image dimensions on Juejin.

### 🚀 What's new in v3.1.1

- **Juejin images** — Images with titles such as `![](path "标题")` now display correctly. Previously, the upload succeeded but the post still pointed to the local file.
- **Juejin summaries** — Juejin rejects summaries shorter than 50 characters. The old code padded short summaries to just 12 characters. Blog Compiler now draws on the first paragraph, strips Markdown formatting and fills out the summary to the required length.
- **AI settings** — The selected default model now matches the saved configuration. Previously, Settings could show OpenAI while requests went to DeepSeek. Selecting a preset now sends the model ID instead of its Chinese display name.
- **New model support** — If a GPT-5 model rejects `max_tokens`, Blog Compiler automatically retries with the new parameter name.
- **Clearer CSDN errors** — HTML conversion failures now go through the standard error handler, and the log shows what went wrong.
- **Encrypted Cnblogs API keys** — Blog Compiler now encrypts API keys that older versions stored in plain text. Existing configurations migrate automatically.
- **Fewer disk writes** — Saving settings now takes one write, down from 12. Switching accounts takes one write, down from four.

### 🚀 What's new in v3.1.0

- **System WebView2 for sign-in** — Switching from bundled QtWebEngine to WebView2 cut the download **from 236 MB to about 77 MB** while keeping QR code sign-in.
- **Multiple accounts** — Save several accounts for each platform and switch with one click.
- **More reliable sign-in** — Blog Compiler now checks for authentication cookies at regular intervals. This fixes an issue where scanning a Juejin QR code opened the default browser and left the sign-in window open.

### 🚀 What's new in v3.0.1

- **Updated model presets** — New presets include DeepSeek-V4-Pro, Kimi K3, Alibaba Qwen3.8, Zhipu GLM-5.3 and OpenAI GPT-5.5.
- **Live model lists** — Use “Refresh model list” in Settings to fetch the models a provider currently offers, even when the built-in presets are outdated.
- **More providers** — Added SiliconFlow, Volcengine Ark, OpenRouter and local Ollama support.

### 🚀 What's new in v3.0.0

- **Redesigned workspace** — An indigo gradient theme, a left-hand navigation bar with icons, collapsible file and inspector panels, breadcrumbs and file search.
- **Streaming AI output** — Watch the rewrite appear as it's generated, even for long articles.
- **Stability fixes** — Code blocks stay intact, failed CSDN image uploads no longer block publishing, and images are automatically compressed to WebP before upload.
- **Proxy settings** — Configure an HTTP proxy if you have trouble reaching image hosts or CDNs from China.
- **Publishing improvements** — See a result card for each platform, retry just the ones that failed, reuse platform-specific tags and categories, generate titles and tags with AI, and update existing CSDN posts.
- **Everyday tools** — Open the command palette with Ctrl+K, follow the first-run guide, back up and restore settings, and browse your publishing history.

### 🚀 What's new in v2.1.1

- **CSDN image uploads** — Uploading images directly to CSDN's own CDN (Huawei OBS, `i-blog.csdnimg.cn`) before publishing fixes the “image transfer failed” error.
- **CDN failover for scdn.io** — Uploads automatically try other CDN domains if one is unavailable.

### 🚀 What's new in v2.1.0

- **Juejin image uploads** — Blog Compiler automatically uploads images to the ByteDance ImageX CDN (`byteimg.com`) when you publish.
- **Multi-platform publishing** — Publish to CSDN, Juejin and Cnblogs in one click, either in sequence or in parallel.
- **Responsive AI rewrites** — Image uploads now run on a background thread (`ImageUploadWorker`) so the interface stays responsive during rewrites.
- **Better sign-in detection** — A manual confirmation button lets you finish signing in to Juejin even when its single-page app keeps the same URL.
- **Rewrite a selection** — Rewrite only the selected text and leave the surrounding content intact.
- **Custom system prompts** — Write your own AI prompt in Settings to control the style of the rewrite.
- **Draft history** — Each rewrite automatically saves a draft so you can return to earlier versions.

### 🎨 Interface

- Dark mode
- Drag and drop files to add them
- Compare the original and rewritten text side by side
- Edit the rewritten text
- Track image uploads in real time
<img width="2555" height="1523" alt="image" src="https://github.com/user-attachments/assets/4bc50c79-1717-4d18-a1ae-48f341f61f24" />

---

## Quick start

### Download and run

[![Download](https://img.shields.io/badge/Download-v3.1.1-2ea44f?style=for-the-badge)](https://github.com/200762zzy/Blog-Compiler/releases/latest/download/BlogCompiler.exe)

1. Download `BlogCompiler.exe`.
2. Double-click it to run. No installation is required.
3. Open ⚙ Settings (设置), enter your API key and choose a model.
4. Drag in a `.md` file and click “AI rewrite” (AI 改写).
5. Choose a platform, scan the QR code for CSDN or Juejin (or enter your Cnblogs cookie in Settings), then publish.

### Run from source

```bash
git clone https://github.com/200762zzy/Blog-Compiler.git
cd Blog-Compiler
pip install -r requirements.txt
python main.py
```

---

## Project structure

```
Blog-Compiler/
├── main.py               # Entry point and crash handling
├── app.py                # Main application window
├── parser.py             # Markdown parser
├── ai_rewriter.py        # AI rewriting with dynamic prompts
├── image_handler.py      # Shared regular expressions for matching images
├── image_uploader.py     # Uploads to scdn.io
├── exporter.py           # Export and platform-specific formatting
├── login_window.py       # QR code sign-in window for CSDN and Juejin
├── settings.py           # Settings and encrypted storage
├── build.py              # PyInstaller build script
├── publishers/           # Platform-specific publishers
│   ├── __init__.py
│   ├── base.py           # Base publisher class
│   ├── csdn.py           # CSDN publishing (x-ca-signature)
│   ├── juejin.py         # Juejin publishing and ByteDance ImageX uploads
│   └── cnblogs.py        # Cnblogs publishing (XML-RPC)
├── requirements.txt
└── .github/
    ├── workflows/build.yml
    └── ISSUE_TEMPLATE/
```

---

## Build the Windows executable

```bash
py build.py
# Writes dist/BlogCompiler.exe (about 77 MB, uses the system WebView2 runtime for sign-in)
```

> On Windows, use `py` to avoid launching the Microsoft Store placeholder for `python`.

---

## 🤝 Contributing

We welcome bug fixes, new features, documentation improvements and suggestions!

- Ready to contribute code? Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup instructions, a tour of the project and the pull request process.
- New to open source? Try a task labeled [`good first issue`](https://github.com/200762zzy/Blog-Compiler/labels/good%20first%20issue).
- Found a bug or have an idea? [Open an issue](https://github.com/200762zzy/Blog-Compiler/issues/new/choose).

If Blog Compiler helps you, give it a ⭐ on GitHub and share it with others.

---

## License

[MIT](LICENSE)

---

<div align="center">

**If you find Blog Compiler useful, please give it a ⭐ on GitHub!**

[![GitHub stars](https://img.shields.io/github/stars/200762zzy/Blog-Compiler?style=social)](https://github.com/200762zzy/Blog-Compiler/stargazers)

</div>
