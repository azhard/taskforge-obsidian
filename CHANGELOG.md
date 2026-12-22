# Changelog

What changed in each release of TaskForge for Obsidian. Versions match the tags on GitHub.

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
