# Jubei-tasks — Pierre's Task List

A lightweight personal task list that runs entirely in the browser. It keeps
**Private** and **Business** tasks in two separate spaces, supports notes and
optional colour-coded due dates, and needs no login, no install, and no server.

**Live:** https://jubei-tasks.netlify.app
**Repository:** https://github.com/JoubertP710610/-jubei-tasks (branch `main`)
**Status:** Live and in use.

---

## What it does

The app is a single page. At the top a dark header shows the app name, the
active space (Private or Business), today's date, and a progress bar. Below it
you add tasks and work through them.

**Two separate spaces — Private and Business.** A segmented toggle sits next to
the "Hide Done" button. Tapping *Private* or *Business* switches the whole list
to that space: its own tasks, its own progress bar, its own counts. The two
spaces never mix, so personal tasks stay out of the way when you're working, and
vice versa. The header label updates so you always know which space you're in,
and the app remembers the last space you were using when you reopen it.

**Adding and progressing tasks.** Type a task and press Enter or the **+**
button; it's added to whichever space you're currently viewing. Each task has a
status circle you click to cycle it through three states: **Open** (red ○) →
**In progress** (amber ◑) → **Done** (green ●). The progress bar and the three
counters at the top update automatically for the current space.

**Notes.** The 📝 button on a task opens a note box. Tasks with a note show it
underneath and the icon turns amber so you can spot them.

**Moving tasks between spaces.** The ⇄ button sends a task to the other space —
a Business task moves to Private and vice versa. A brief confirmation slides up
so you know where it went. A task keeps its status, note, and due date when it
moves.

**Reordering within a space (drag and drop).** To change the order of your
tasks — for example to push an important one to the top — drag it into place.
On a phone or tablet, **press and hold** a task for a moment (you'll feel a
small buzz on supported devices), then drag it up or down and let go. On a
computer, **click and hold** a task, then drag. A normal quick swipe still
scrolls the page as usual, so dragging never gets in the way of scrolling. Each
space keeps its own order.

**Optional due dates.** The 📅 button lets you set a due date on a task — it's
never required. When set, a colour-coded badge appears under the task:

- **Grey** — upcoming (shows the date, or a friendly "Due tomorrow").
- **Amber** — due today.
- **Red** — overdue.
- **Green** — the task is done.

Open the same 📅 button and choose **Clear** to remove a due date.

**Housekeeping.** "Hide Done" collapses completed tasks in the current space
(and flips to "Show Done"). "Clear Done" permanently removes the completed tasks
in the current space. The 🗑️ button deletes a single task after a confirmation.

---

## How it's built

A single self-contained file, `index.html`, holding the structure, styling, and
logic together. There are no frameworks, no dependencies, and no build step —
the browser just opens the file. That makes it trivial to host and to edit.

Tasks are saved in the browser's **local storage** under these keys:

- `pierre-jubei-tasks` — the full list of tasks (label, status, note, due date,
  and which space each belongs to).
- `pierre-jubei-workspace` — the space you last had open.

Each task carries a `category` of `private` or `business`. Any older task saved
before the two-space feature existed is automatically assigned to **Business**
the first time it loads, so nothing is ever lost in an upgrade.

---

## Hosting and how to make changes

The site is hosted on **Netlify** and deploys automatically from the `main`
branch of the GitHub repo. The flow to change anything is:

1. Edit `index.html`.
2. Commit the change to `main` on GitHub.
3. Netlify detects the push and republishes `jubei-tasks.netlify.app` within a
   minute or so.

The copy of `index.html` in this folder is the working copy for editing. It is
only "live" once it has been committed to GitHub and redeployed — editing the
file here alone does not change the public site.

---

## Known limitations

These are worth understanding before relying on the app day to day:

- **Data lives only in the browser, per address.** Tasks are stored in local
  storage, which is tied to each specific browser and site address. The tasks on
  the live site, on a different browser, or on your phone are **separate** and do
  not sync with one another. Clearing your browser data will erase the tasks in
  that browser.
- **No reminders when the app is closed.** Because there is no backend, the app
  cannot notify you when it isn't open. The due-date badges (amber for today,
  red for overdue) are the reminder mechanism, and you see them when you open the
  app.

Both limitations have the same root cause and the same fix: moving the data to a
small online backend would give proper cross-device sync **and** make true
push/email reminders possible. That is a larger piece of work rather than an edit
to this file, and is the natural next step if the app becomes something you rely
on across devices.

---

## Feature summary

| Area              | What you can do                                                        |
|-------------------|------------------------------------------------------------------------|
| Spaces            | Switch between Private and Business; each fully independent             |
| Add / progress    | Add tasks; cycle Open → In progress → Done                             |
| Notes             | Add a note to any task                                                  |
| Move              | Send a task to the other space (⇄)                                     |
| Reorder           | Drag to reorder within a space (press-hold on touch, click-hold on desktop) |
| Due dates         | Optional per task; colour-coded badge (grey / amber / red / green)     |
| Housekeeping      | Hide/Show Done, Clear Done, delete a task                              |
| Persistence       | Saved in the browser; remembers your last space                        |

_Last updated: 14 August 2026._
