---
title: Local TeX Web Editor
description: 軽量な TeX のエディタを作成し，Microsoft Store にも公開．
pubDate: 2026-11-19
draft: false
---
Local TeX Web Editor is a free editor for documents and code on your computer. It opens in your usual browser and uses your local TeX installation, so you can compile long papers without a time limit and proofread the PDF beside the source.

# Download, Installation & Details

- https://kodai-utsunomiya-mdl.github.io/Local-TeX-Web-Editor/

- https://github.com/kodai-utsunomiya-mdl/Local-TeX-Web-Editor

- https://apps.microsoft.com/detail/9P6QF32N19HG

<br>

![Notes Admin UI](/uploads/2026-12-08T07-22-52-927Z-editor-tex-dark.png)

![Notes Admin UI](/uploads/2026-12-08T07-22-01-946Z-editor-markdown-dark.png)

# Main features

Compilation runs on your computer. The app sets no time limit, so papers with many figures or bibliography passes can finish using your own TeX installation.

- If TeX is not installed, set up TinyTeX from the app and start with an English or Japanese document template. If you already use TeX Live or MacTeX, select that installation and use the manuscript’s `latexmkrc`.
- Use command and citation completion while writing, then move between corresponding passages in the source and PDF while proofreading. Hover over a citation or equation number to inspect the reference in place. Compilation messages provide a suggested fix and a link to the affected source line when available.
- Edit two files side by side and search across chapters, including unsaved text. Preview replacements before choosing which matches to change. Use revision history to restore individual passages.
- Edit Markdown with headings, tables and equations in view. Paste cells from a spreadsheet, switch to the markup or save the formatted document as a PDF.
- Work with ordinary files in local folders. Register source files and images as a template, import an Overleaf ZIP, or package a main manuscript with its inputs and test the extracted copy.

# Libraries

- [Sparkle](https://sparkle-project.org/): macOS app updates (MIT)
- [CodeMirror](https://codemirror.net/): editor (MIT)
- [PDF.js](https://mozilla.github.io/pdf.js/): PDF display (Apache-2.0)
- [markdown-it](https://github.com/markdown-it/markdown-it): Markdown rendering (MIT)
- [KaTeX](https://katex.org/): mathematics in Markdown (MIT)
- [DOMPurify](https://github.com/cure53/DOMPurify): preview HTML processing (Apache-2.0 or MPL-2.0)
- [Go](https://go.dev/): HTTP server and TeX execution
