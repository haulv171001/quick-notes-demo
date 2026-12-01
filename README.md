<p align="center">
  <img src="images/icon.png" width="80" alt="Quick Notes icon" />
</p>

<h1 align="center">Quick Notes</h1>

<p align="center">
  A Chrome extension that keeps a rich-text notepad in the browser side panel, so your notes stay next to the page you are reading.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Chrome_Extension-MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome Extension MV3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Quill-rich_text-1D1D1D?style=flat-square" alt="Quill" />
</p>

> [!NOTE]
> This repository is a **showcase only**: screenshots and a description of the extension. The source code is private.

<p align="center">
  <img src="images/hero.jpg" alt="Quick Notes open in the Chrome side panel next to a web page" width="100%" />
</p>

## Features

- **Side panel notepad.** Click the toolbar icon and the notes open beside the current page.
- **Tabs.** Keep separate notes in tabs: add with **+**, double-click a name to rename it, drag tabs to reorder them, hide a tab's content with the eye icon, or close it.
- **Rich text.** Font sizes, headings, text and background colour, bold / italic / underline, lists, quotes, code blocks, links, images and alignment (powered by [Quill](https://quilljs.com)).
- **Auto-save.** Every change is saved to `chrome.storage.local`, compressed with [LZ-String](https://github.com/pieroxy/lz-string).
- **Export / import.** Back up all notes to a single JSON file and restore them later.
- **Dark mode.** Follows the system or a manual toggle, and automatically re-tints coloured text so it stays readable on a dark background.
- **Localisation.** UI strings go through `chrome.i18n`, with a language picker in the menu.

## Screenshots

<table>
  <tr>
    <td width="33%"><img src="images/panel-light.jpg" alt="Light theme" /><br/><sub>Light theme with rich text</sub></td>
    <td width="33%"><img src="images/panel-dark.jpg" alt="Dark theme" /><br/><sub>Dark theme</sub></td>
    <td width="33%"><img src="images/panel-menu.jpg" alt="Menu" /><br/><sub>Menu: export, import, theme, language</sub></td>
  </tr>
</table>

---

<p align="center"><sub>© haulv171001 · All rights reserved.</sub></p>
