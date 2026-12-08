# Notes tab V2

## Done
- [x] Notes stored as one `.md` file each (frontmatter for title/timestamps), v1 JSON migrated on first launch
- [x] M3 Expressive redesign
- [x] Lighter title weights (600), fixed the title rule growing forever
- [x] Bigger tab (940x630, list pane 300)
- [x] Search: filters titles and bodies, Ctrl+F to focus, Esc to clear, Enter opens the top match
- [x] Inline markdown only: Edit/Preview toggle removed, the live editor is the only view
- [x] Undo on delete: snackbar for 5s, file is only removed after that
- [x] Obsidian-style live preview: markers hidden except on the cursor's line; bullets, checkboxes, quote bars and rules drawn in
- [x] Clickable checkboxes
- [x] Pin notes to the top (`pinned: true` in frontmatter)
- [x] Note colours from M3 container roles (`colour:` in frontmatter), tinting the list item and editor
- [x] Search matches highlighted in the list (snippet jumps to the first match) and in the editor

## Next
- [ ] Quick capture: IPC call (`qs ipc call notes new`) bound to a Hyprland key that opens the dashboard on a new note.
      Needs to live outside NotesTab.qml (the tab is unloaded when you're not on it), so it's a patch to the
      dashboard/shell plus a flag the tab reads on load.
- [ ] Reminders with notifications. Same problem, the timer can't live in the tab. Needs an always-running
      service, missed-reminder catch-up on startup, and a date/time picker. Check what the notes/todos
      contributor is building first so this doesn't duplicate it.
- [ ] Move to Caelestia's plugin system when it lands (would make quick capture and reminders much cleaner)

## Skipped
- Google Keep sync, images/attachments, natural-language dates
