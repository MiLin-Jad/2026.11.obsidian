# Note Journal Companion

Note Journal Companion manages pasted images, turns Markdown notes into editable mind maps, and keeps a journal for an optional AI assistant. The interface supports English and Chinese.

[中文说明](README.zh-CN.md)

## Installation

1. Open **Settings → Community plugins → Browse** in Obsidian.
2. Search for **Note Journal Companion**, select **Install**, then **Enable**.
3. Open the plugin settings to choose your language and image folder.

For manual installation, download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/MiLin-Jad/2026.11.obsidian/releases/latest). Place all three files in `.obsidian/plugins/note-companion/` inside your vault, restart Obsidian and enable the plugin.

## Usage

- **Images** — Paste an image into a note or Canvas. The plugin names it after the destination file. Moving or deleting a note keeps its attachments. When cleanup is enabled, removing the last reference during editing moves the image to the vault’s `.trash` folder after about three seconds.
- **Mind maps** — Open a Markdown note and click the branch icon. Double-click a node to edit it, then save to update the source note. Editing the root renames the note.
- **Optional AI assistant** — Click the robot icon and configure a compatible Chat Completions endpoint. Select the notes you want to share before asking a question. The default scope is the whole vault. Questions send context to your configured endpoint. The API key is stored in plain text in the assistant folder’s configuration note.

## Image settings

Use the plugin settings to choose where pasted images go. The plugin names each image after its note or canvas and adds a sequence number. For example, the first two images pasted into `Sketch.canvas` might be `Sketch-01.png` and `Sketch-02.jpg`.

You can turn off automatic cleanup or show image files in the file explorer. If you undo an edit after cleanup has run, restore the file from the vault’s `.trash` folder to make the link work again.

## Build and test

Use Node.js 18 or later. Run `npm ci` followed by `npm run build` to check syntax, run the tests and create the three plugin files in `dist/note-companion/`. The tests use a mock Obsidian API.

## License

[MIT](LICENSE)
