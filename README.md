# TaskForge for Obsidian

Today, Inbox, Upcoming and a Kanban board for the tasks already in your vault, in Tasks or TaskNotes format, with nothing to convert and no setup.

Check tasks off, change their dates and see what's next from the sidebar, a full tab or a block inside any note. A task note shows its status box before its title, with its status, date and subtasks on a line under it. Every change is written back to your notes in the format they already use, with Undo. If you also use the TaskForge app, the spaces you make there show here too.

![Today in the sidebar beside a note, a task checked off in both, a card dragged across a board and opened, then the TaskForge app on a Mac and an iPhone](docs/hero.webp)

Works on desktop and mobile, with Obsidian 1.8.7 or newer.

## Install

1. In Obsidian, open **Settings**, then **Community plugins**, and choose **Browse**.
2. Search for **TaskForge**, then choose **Install** and **Enable**.
3. Choose the TaskForge icon in the ribbon to open the sidebar.

To install a release by hand, download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/azhard/taskforge-obsidian/releases) into `<your vault>/.obsidian/plugins/taskforge/`, then enable TaskForge under Community plugins.

## Quick start

1. **Open the sidebar** from the ribbon. Today shows what's due today and what's overdue, grouped by day. Inbox, Upcoming, Completed Today, Cancelled and Kanban are a tab away, the same six spaces the TaskForge app starts with.
2. **Check a task off** with its box, or click it to open its card and change the dates, priority, tags or notes. Each change shows a notice with Undo.
3. **Go further.** Run **Open spaces in a tab** from the command palette for a full tab, or put a list in any note:

   ````md
   ```taskforge
   space: Today
   ```
   ````

The first time it opens, a welcome tab says how many tasks it found, shows your Today ready to check off, and offers a starter note with a few tasks to try.

| The task card | A space in a note | On a phone |
| --- | --- | --- |
| ![The task card, with chips for status, priority, dates and tags](docs/screenshots/card-light.webp) | ![A space grouped by priority, embedded in a note](docs/screenshots/embed-light.webp) | ![Today on a phone](docs/screenshots/mobile-light.webp) |

## Already use Tasks or TaskNotes?

Keep them. TaskForge reads the tasks they already manage, picks up their settings, and leaves their files and views alone. There's nothing to import or convert.

| | Tasks | TaskNotes | TaskForge for Obsidian |
| --- | --- | --- | --- |
| A task is | A checkbox line in a note | A note of its own | Either one: it reads both |
| Today and Upcoming | Query blocks you write | Views built on Bases | Ready in the sidebar on install |
| Boards | Not built in | Kanban view | A board by status on install |

- **From Tasks:** checkbox lines with emoji or Dataview fields, your global filter and your daily note format.
- **From TaskNotes:** task notes by your task tag or property, folder, renamed fields, statuses and priorities.
- **Side by side:** while the Tasks plugin is on, it keeps handling checkboxes in notes and its own suggestions, unless you choose otherwise in settings.

## Features

### See what's next

- **Sidebar:** Today, Inbox, Upcoming, Completed Today, Cancelled and Kanban, with tabs to switch between them and a count of open tasks.
- **Full tab:** Open spaces in a tab shows your spaces down the side and the chosen one beside it, with folding groups and full keyboard control.
- **In a note:** a `taskforge` code block shows a space inside any note and stays current as the vault changes.
- **This note:** the open tasks of the note you're reading, above the space.
- **Task notes:** a task note's title gets its status box, with its status, date and subtasks on a quiet line under it. Click the box to check it off, the date to postpone it, or Open card for the rest. Turn it off with the "Mark task notes" setting.
- **Board:** the Kanban space shows every task in columns by status. Drag a card to another column, or use Move to in its menu, and the task's status changes in its note.
- **Find and filter:** Find a task searches every open task, and the filter box narrows a space by words, `#tags`, `@contexts` and `+projects`.
- **Hover preview:** rest the pointer on a task to see its details, following Obsidian's Page preview settings.

### Change tasks

- **Check off anywhere:** from the sidebar, the card, a note or a command. Repeating tasks move to their next date.
- **Task card:** status, dates, priority, repeat, tags, notes, subtasks and custom properties, each edited in place. Open it from any list, or from the small button at the end of a task line in a note.
- **New task and Edit:** type a task the way you'd say it, like `Call Sam fri 3pm every week #work !!`, and New task reads it with the TaskForge app's own quick add: dates, times, time ranges, repeats, priority, tags, contexts, projects, reminders, status and properties, each coloured in the line and listed under it, filling in the fields below. Press a part to keep its words as plain text. A date with no word before it lands where the app puts it (due unless you changed that), and a + beside each space or group starts a task there.
- **Status and Postpone:** right-click a checkbox for every status, or move a task to tomorrow, next week or a date you pick.
- **Send to TaskForge:** turn the selected lines of a note into tasks, each read by the app's quick add. It's in the editor menu, and in the command palette as Turn selection into tasks.
- **Typing a task:** on a task line, type `due fri`, `every week` or `priority high` and pick from the list; `//` shows them all.
- **Undo:** in every notice and as a command, and only while the files are as the plugin left them.

### Fits your vault

- **Your format:** changes are written the way the note already writes tasks, as Tasks emoji, Dataview fields or task notes.
- **Task links as cards:** a link to a task shows as a small card you can check off.
- **Your theme:** colours come from the theme, so light, dark and community themes all work.
- **Keyboard and screen readers:** every action is a command, arrow keys move through rows, and each row reads out its status, dates and tags.
- **Phones:** the card opens as a sheet, the full tab puts spaces in a row across the top, and nothing needs a desktop.
- **Long lists:** spaces with tens of thousands of tasks open quickly and scroll smoothly, because only the rows on screen are drawn.

### With the TaskForge app

- **Your spaces:** spaces made in the app show here exactly as set up, with their filters, grouping, boards, agendas and custom properties.
- **More boards:** a board in one of your spaces can also group by priority, a date, a tag or a property, and moving a card changes that instead.
- **Open in TaskForge:** jump from any task, note or space to the app.

![A board in the TaskForge tab](docs/screenshots/layouts-board-light.webp)

## The `taskforge` code block

| Key | What it takes |
| --- | --- |
| `space` | A space's name, slug or id. A bare first line works too. Left out, the sidebar's space. |
| `limit` | How many tasks, notes or events show: 10 unless set, `all` for every one in a box that scrolls on its own. The rest are counted under the list, or a section offers to show them all. |
| `layout` | How a board shows: `board` for columns, `list` for a grouped list. Left out, it picks by the note's width. |

A misspelled option or a space that doesn't exist gets a short note in the block saying what to write instead.

## The TaskForge app

![The TaskForge app on a Mac and an iPhone, showing Today and a task with its subtasks](docs/app/taskforge-app.webp)

This plugin comes from TaskForge, a tasks, notes and calendar app that reads the same Markdown files as your vault, with no account. If you want your tasks away from Obsidian too, the app adds:

- **Reminders:** a notification at the time you choose, and a daily reminder for what's due.
- **Home screen widgets:** Today or any space on your iPhone, iPad, Mac or Android home screen, with tasks you can tick off right there.
- **Apps for every device:** iPhone, iPad, Mac, Windows and Android.
- **Spaces of your own:** make and edit spaces with their filters, sections and boards. This plugin shows them too.
- **A calendar beside your tasks:** day, week and month views with your device, Google and Outlook calendars, and a note for every meeting.

The plugin is free and complete on its own, and none of its features waits on the app. The app is a separate download that's free to use. Some of what it adds, like reminders, widgets for your spaces and custom spaces, is part of TaskForge Premium, a one-time purchase or a monthly or yearly plan with a 7-day free trial.

The plugin's own screens (the welcome page, the sidebar footer and settings) mention the TaskForge app; [About the TaskForge mentions](#about-the-taskforge-mentions) lists each one.

[Download TaskForge](https://taskforge.md/download/?utm_source=obsidian&utm_medium=readme&utm_campaign=app-section)

## Privacy and network

- **No network use.** The plugin makes no network requests. Links to the TaskForge site open in your browser, and Open in TaskForge opens the app, only when you click them.
- **No telemetry, no account, nothing to pay.** Nothing is tracked or sent, and every feature of the plugin works without the TaskForge app or a purchase.
- **Reading your notes:** on desktop the plugin reads this vault's notes straight from disk when it loads, which loads a large vault noticeably faster than going through Obsidian. It reads only the notes Obsidian lists in this vault, never other files, and phones read through Obsidian.
- **Remembering notes between starts:** to start quickly, the plugin remembers which notes it has read and keeps the text of notes with tasks. It keeps them in Obsidian's own app storage on this device, never in your vault, and never syncs or sends them. Turning off "Remember notes between starts" in the plugin's settings deletes them, and so does turning the plugin off or removing it.
- **Clipboard:** the plugin only writes to it, when you choose Copy TaskForge link. It never reads it.
- **Your notes change only when you change a task:** checking it off, editing it, adding one or moving a card, or when you ask for the starter note.
- **Links to the TaskForge site carry tags that say where the link is** (`utm_source=obsidian`, `utm_medium=plugin`, and a placement such as `utm_campaign=sidebar`; `utm_medium=readme` for the link above), so the site can count visits from the plugin. The tags name the link, never you or your vault, and the plugin itself sends nothing.

## About the TaskForge mentions

The plugin has no paid features. It mentions [the TaskForge app](#the-taskforge-app), a separate app with optional paid features, only inside its own views, and says less once the app is set up in the vault:

- **Sidebar footer:** "Reminders on every device · Get the app", or "Open {space} in TaskForge" once the app is set up. Hide it with its x or the "Show the TaskForge app line" setting.
- **Empty space:** a line with "Learn more" under a space with no tasks, only while the footer is on.
- **About window:** four reasons, more folded underneath, and a Get TaskForge button. It opens only from the footer, "Learn more" or the "About the app" command, which is hidden once the app is set up.
- **Open in TaskForge:** a button on the task card (task lines have a small button that opens the card, turned off with the "Card buttons on task lines" setting), items in task, file and editor menus, and commands. The first time one is used in a vault the app hasn't opened, a short window explains the app and offers a link to it.
- **Settings:** an About the app section at the end.
- **Welcome tab:** beside your own Today, the same tasks drawn on a phone as the app shows them, two lines on the app, a Get TaskForge button and a line on where it runs. It opens the first time the plugin opens in a vault, and again only from "Show the welcome again". Once the app is set up, the phone stays with one line and no button.

Nothing about the app is written into your notes, the starter note included, and no feature waits on the app or a purchase. This follows Obsidian's developer policies, which allow static mentions inside a plugin's own interface when the README says so.

## Not in this version

- Calendar events. An events section lists the meeting notes TaskForge makes (notes with `event_series`), each as an all-day event; your device calendars stay in the app.
- Making or editing spaces. That stays in the app.
- A week or month calendar view.
- The app's custom sort by drag, and moving a finished task to another completion date on a board.
- When a moved card has subtasks, the app asks whether they should move too; the plugin moves the card alone.
- In the task card: setting a duration (it can be removed).
- A filter box in spaces embedded in notes.
- Spaces with more than 400 tasks show the first 400, with a line saying so.

A few rare completion cases aren't ported yet, and the plugin says so rather than guess: giving a task note a new task id when the vault stamps ids, reopening a task note from an archive folder, a space with its own archive folder, and dated archive paths. For these, it points you to the TaskForge app.

## Closed source

This plugin is closed source. This repository holds its releases, README and license; the source code is kept in a private repository. `main.js` includes the TaskForge app's own engine, compiled to WebAssembly from the app's code, which reads, sorts, checks off and writes tasks exactly as the app does, off Obsidian's main thread. Obsidian's directory builds each release from the private source to check that it matches the `main.js` published here.

## Help

- Found a bug or have an idea? [Open an issue](https://github.com/azhard/taskforge-obsidian/issues/new).
- What changed in each release: [CHANGELOG.md](CHANGELOG.md).

## License

Free to install and use. All rights reserved. See [LICENSE](LICENSE).
