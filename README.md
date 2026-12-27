<div align="center">

# Codeslice

**Turn long code into clean, evenly split images.**

![HTML](https://img.shields.io/badge/single_file-HTML-8f4c2c?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-none-8f4c2c?style=flat-square)
![Offline](https://img.shields.io/badge/works-offline-8f4c2c?style=flat-square)

</div>

---

A long function rarely fits in one readable screenshot. Codeslice splits your code across as many images as it needs, ready to drop into slides, posts or notes.

## Features

| | |
|---|---|
| **Smart splitting** | Breaks after a blank line where it can, so blocks stay together |
| **Editable header** | Set the file name and the file type label (`python`, `dotenv`, `html`, anything) |
| **Line highlighting** | Click a line number, or a line in the preview, to mark it |
| **Three themes** | Light, Dark and Print |
| **Your sizing** | Lines per image, width, height and padding |
| **Sharp export** | PNG at 2x or 4x, downloaded or copied to the clipboard |
| **Autosave** | Your code and settings stay in your browser |

## Getting started

No install and no build step.

```bash
git clone https://github.com/gr4nth1k/codeslice.git
cd codeslice
```

Then open `index.html` in your browser.

## Usage

1. Paste your code into the editor.
2. Click the file name or file type in the header to change it.
3. Adjust the theme, text weight and lines per image.
4. Switch to **Preview** to check each image.
5. Click **Export images** to download them all.

> **Tip:** Use **Split into 2 halves** when you want exactly two balanced parts. Very short snippets may still fit in one.

## Settings

| Setting | Options | Default |
|---|---|---|
| Theme | Light, Dark, Print | Light |
| Text weight | Regular, Medium, Bold | Medium |
| Lines per image | 3 to 200 | 24 |
| Width | 320 to 2400 px | Auto |
| Height | 200 to 3000 px | Auto |
| Line numbers | On, Off | On |
| Padding | None, 16, 32, 64 | 16 |
| Export quality | Standard (2x), High (4x) | Standard |
| Keep blocks together | On, Off | On |

Setting a height overrides **Lines per image**.

## Good to know

- Syntax colouring is built for **Python**. Other languages will display, but may be coloured oddly.
- The file type is a label only and does not change the colouring.
- Copying images depends on browser support. If it fails, use **Download**.

## Contributing

Issues and pull requests are welcome.
