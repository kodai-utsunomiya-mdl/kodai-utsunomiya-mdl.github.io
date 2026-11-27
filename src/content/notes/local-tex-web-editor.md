---
title: Local TeX Web Editor
description: 軽量な TeX のエディタを作成し，Microsoft Store にも公開．
pubDate: 2026-11-19
draft: false
---
Local TeX Web Editor edits TeX and Markdown projects on your PC in a browser. TeX compilation requires a TeX installation: choose Set up TeX… to install TinyTeX from the app, or select an existing TeX Live. No account or subscription is needed.

- https://kodai-utsunomiya-mdl.github.io/Local-TeX-Web-Editor/

- https://github.com/kodai-utsunomiya-mdl/Local-TeX-Web-Editor

- https://apps.microsoft.com/detail/9P6QF32N19HG

<br>

![Notes Admin UI](/uploads/2026-11-27T03-39-59-860Z-editor-tex-dark.png)

![Notes Admin UI](/uploads/2026-11-27T03-39-25-960Z-editor-markdown-light.png)

# Why this editor exists

- **Compile without an app time limit.** [Overleaf's free plan has a compilation timeout](https://docs.overleaf.com/getting-started/free-and-premium-plans/plan-limits). This app runs TeX on your computer and sets no time limit on compilation, so long documents can keep compiling with your local resources. You can stop a run from the editor at any time.

- **A small download and a lightweight setup for writing.** [VS Code's desktop app uses Electron](https://code.visualstudio.com/docs/editor/whyvscode). This editor runs a compiled Go server and uses a tab in your existing browser; its download includes no separate browser engine. TeX completion, compilation, and PDF preview are built in and work without installing editor extensions. See the [measured app sizes](#app-files-and-storage).

- **Set up TeX from the app.** Choose **Home → Set up TeX…** to download and install the TeX programs and packages. The app selects the new environment when setup finishes, so you can create a sample and compile it. You can also select an existing TeX installation.

- **Use it for Markdown and everyday text editing.** Write notes and documentation in Markdown, or edit `.txt` files, code, and configuration files before installing TeX. Markdown supports visual editing, source editing, and preview. Multiline search lets you paste a block of prose or code directly into the search field.

# Libraries

- [Sparkle](https://sparkle-project.org/): macOS app updates (MIT)
- [CodeMirror](https://codemirror.net/): editor (MIT)
- [PDF.js](https://mozilla.github.io/pdf.js/): PDF display (Apache-2.0)
- [markdown-it](https://github.com/markdown-it/markdown-it): Markdown rendering (MIT)
- [KaTeX](https://katex.org/): mathematics in Markdown (MIT)
- [DOMPurify](https://github.com/cure53/DOMPurify): preview HTML processing (Apache-2.0 or MPL-2.0)
- [Go](https://go.dev/): HTTP server and TeX execution
