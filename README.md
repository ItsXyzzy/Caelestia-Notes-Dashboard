# Caelestia Notes Tab

A notes tab for the [Caelestia](https://github.com/caelestia-dots/shell) dashboard. Notes are plain markdown files, styled as you type like Obsidian's live preview, with search, pinning and colours that follow your wallpaper scheme.

![Notes tab in the Caelestia dashboard](screenshots/overview.png)

## Features

- **Live markdown.** Headings, bold, italic, code and strikethrough render as you type. The markers only show on the line you're editing, so the rest of the note stays clean. Bullets become dots, `- [ ]` becomes a checkbox you can click, quotes get a bar and `---` becomes a rule.
- **Plain markdown files.** Each note is its own `.md` file, so you can open, grep or sync your notes with anything else (Obsidian, git, Syncthing).
- **Search.** Filters by title and body, highlights the matches in the list and the editor, and shows the part of the note that matched.
- **Pins and colours.** Pinned notes stay at the top. Colours come from your scheme's primary, secondary, tertiary and error roles, so they change with your wallpaper.
- **Undo on delete.** Deleting a note gives you 5 seconds to bring it back.
- **Material 3 Expressive** styling that uses Caelestia's own colours, shapes and motion.

![Live markdown in the editor](screenshots/editor.png)

| Pins and colours | Search |
| --- | --- |
| ![Colour picker and pinned note](screenshots/colours-and-pins.png) | ![Search with highlighted matches](screenshots/search.png) |

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>F</kbd> | Search notes |
| <kbd>Enter</kbd> (in search) | Open the top match |
| <kbd>Esc</kbd> (in search) | Clear the search |
| <kbd>Enter</kbd> (in the title) | Jump to the note body |
| <kbd>Ctrl</kbd> + <kbd>B</kbd> | Bold |
| <kbd>Ctrl</kbd> + <kbd>I</kbd> | Italic |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> or <kbd>Ctrl</kbd> + <kbd>Y</kbd> | Redo |

The toolbar above the editor also has strikethrough, code, headings, bulleted, numbered and checkbox lists, quotes and links.

## Install

```bash
git clone https://github.com/ItsXyzzy/Caelestia-Notes-Dashboard
cd Caelestia-Notes-Dashboard
./install.sh
```

Then restart the shell:

```bash
caelestia shell -k
caelestia shell
```

It installs into `~/.config/quickshell/caelestia`, copying the system config there first if you don't have one.

## Uninstall

```bash
./uninstall.sh          # Keeps your notes
./uninstall.sh --purge  # Deletes them too
```

## Your notes

Notes live in `~/.local/state/caelestia/notes/`, one file per note, with a small frontmatter block at the top:

```markdown
---
title: "Shopping"
created: 2026-12-08T10:00:00.000Z
updated: 2026-12-08T10:05:00.000Z
pinned: true
colour: tertiary
---
- [ ] milk
- [x] eggs
```

- Files you add to the folder show up as notes. With no frontmatter, the first heading becomes the title, or the file name if there isn't one.
- Other frontmatter keys (tags from Obsidian, say) are kept as they are.
- Edits made outside the shell show up next time you open the tab.
- **Coming from v1:** your `notes_tab.json` is converted on first launch and kept as `notes_tab.json.bak`.

## Good to know

- Registering the tab modifies `Content.qml`. The original is saved as `.bak`, and the uninstaller puts it back.
- The install hooks into the stock **Weather** dashboard tab (Notes is added right after it). If your `Content.qml` doesn't have it, the installer won't run. Install caelestia-shell unmodified first.
- Typing in Notes needs the dashboard to accept keyboard focus, so the installer adds one condition to `ContentWindow.qml`. The whole dashboard grabs focus while it's open.
- Only tested on CachyOS with Hyprland.

## Manual install

1. Copy `qml/modules/dashboard/NotesTab.qml` into `~/.config/quickshell/caelestia/modules/dashboard/`.
2. In `modules/dashboard/Content.qml`, add a `Component { id: notesComponent; NotesTab {} }` next to the weather one, and this entry to the tab list:
   `{ component: notesComponent, iconName: "sticky_note_2", text: Tr.tr("Notes"), enabled: true }`
3. In `modules/drawers/ContentWindow.qml`, add `|| screenState.dashboard` to the `keyboardFocus` condition.

## License

GPL-3.0
