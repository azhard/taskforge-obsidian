# Changelog

What changed in each release of TaskForge for Obsidian. Versions match the tags on GitHub.

## 1.0.5

Faster:

- Tasks show much sooner when Obsidian opens, most of all on phones and in large vaults. The plugin now remembers on your device what it read, so it no longer goes through every note each time.
- The first start after this update, or after your settings change, is faster too. Notes that look like they hold tasks are read first and your tasks show, then the rest are checked quietly while you work. If that takes a moment, a line at the bottom says how far it is.
- Notes are read straight from disk on desktop again, which had stopped working in 1.0.3.
- A task shows as done the moment you tick it. If the change can't be made, the tick goes back and a notice says why.
- Views redraw only when something they show has changed, so working in a note with TaskForge open is smoother.
- Less memory used in large vaults: Obsidian no longer keeps a copy of every note's text because of the plugin.

Fixed:

- Ticking or editing a task within about two seconds of typing in the same note could mix up the lines around it, or lose the tick. What you typed is now saved first, and the change is made in the open note.
- With TaskForge's settings folder moved or renamed, the New task and edit windows didn't open, and the status menu could list the wrong statuses. Everything now uses the folder the plugin found, or the one you set.
- A task you typed a moment ago can be ticked right away, with no "No task with the id" message, and your cursor stays where it was.
- Tasks in notes that start with a byte order mark (some Windows apps add one) can be ticked.
- Going to another note right after typing no longer gives the first note the second one's tasks.
- A `taskforge` block that shows every task no longer goes blank after you scroll far away and back, and a board in a note stays scrolled where it was.
- Picking a suggested date right after typing its last letter no longer leaves that letter behind.
- Add in the New task window works again after the vault is read again.
- Ticking the last subtask no longer makes the plugin read the whole vault again.

New setting: Remember notes between starts. It's on. Turning it off deletes what was kept on the device. Nothing is added to your vault either way.

## 1.0.4

- Setting a cancelled task to Cancelled again adds today's cancelled date when it has none, as the TaskForge app does.
- Small code changes for Obsidian's community review.

## 1.0.3

- Suggestions while you type a task line always offer a weekly repeat on today's weekday and a monthly one on today's date. With Obsidian set to another language, these two could go missing.
- Changes for Obsidian's community review. Nothing else looks or works differently.

## 1.0.2

- No changes to how the plugin works.

## 1.0.1

- Settings show up in Obsidian's own settings search, on Obsidian 1.13 and newer.
- Commands no longer repeat "TaskForge" after the palette's "TaskForge:" prefix. Send selection to TaskForge is now Turn selection into tasks; hotkeys you set keep working.
- Popout windows: checkboxes, priority colours, focus and screen reader announcements now work there as in the main window.
- Quick add follows Obsidian's language setting through Obsidian's own API.
- Removed the optional command line tool setting. The plugin no longer runs any outside program.
- Tidier code and styles, following Obsidian's review guidelines.

## 1.0.0

The first public release.

- Runs the TaskForge app's own engine, built from its code and run off the main thread, so tasks are read, sorted, checked off and written exactly as the app does.
- Quick add in New task and Send to TaskForge: type a task the way you'd say it, and dates, times, repeats, priority, tags, contexts, projects, reminders, status and properties are read with the app's own parser.

- The six spaces the TaskForge app starts with, in the sidebar for tasks written in Tasks or TaskNotes format, reading those plugins' settings, with nothing to set up: Today, Inbox, Upcoming, Completed Today, Cancelled and a Kanban board by status.
- A full TaskForge tab, and spaces inside notes with the `taskforge` code block.
- Check off, add, edit, postpone and change the status of tasks, written in each note's own format, with Undo.
- The task card, hover preview, filter box, Find a task, This note, task links as cards, and suggestions while typing a task.
- Spaces made in the TaskForge app, with their boards, agendas and custom properties, and Open in TaskForge links.
- Works on desktop and mobile, with Obsidian 1.8.7 or newer.
