# Due Soon

A one-page deadline countdown for students who track several assignments at once.

**Live URL:** https://humairah9.github.io/due_soon/

**Repository:** https://github.com/Humairah9/due_soon

## Who it is for

A part-time or online learner who has several assignments due in the same week, each posted on a different page or in a different message, and who loses track of which one is closest.

## The problem

Deadlines sit in different places, so it is hard to see at a glance what is due first and how long is left. Due Soon puts every deadline in one list, sorted soonest first, with the time remaining shown as a large number.

## What it does

- Add an assignment name and a due date.
- Shows days left (or hours, when under a day) for each item.
- Items due within 48 hours are marked amber, overdue items red, the rest blue. Each also says "left" or "overdue" in words, so colour is never the only signal.
- Remove an item when it is done.
- Updates every minute while the page is open.

## Run locally

Open `index.html` in a browser. There is no build step and no dependencies.

## Deploy (GitHub Pages)

1. Create a public repository named `due_soon` and add `index.html` and `README.md` to the root.
2. In the repository, open Settings, then Pages.
3. Under "Build and deployment", set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. Wait a minute, then open https://humairah9.github.io/due_soon/.

## Three checks that prove it works

Run these on the live URL.

1. **Add and sort.** Add "Test A" due in 5 days and "Test B" due tomorrow. Expected: both appear, "Test B" is above "Test A", "Test B" is amber and shows a small number of days or hours, "Test A" is blue and shows about 5 days.
2. **Persistence.** Reload the page. Expected: both items are still there. Click Remove on one and reload again. Expected: only the other remains.
3. **Bad input and overdue.** Click Add deadline with an empty name, then with a name but no date. Expected: a message appears each time and nothing is added. Then add an item with a date in the past. Expected: it appears at the top in red and says "overdue".

## Main limitation

Deadlines are stored in the browser's local storage on one device. They do not sync between a phone and a laptop, and clearing the browser's site data deletes them. There is no account and no backup.

## Other known limits

- A deadline always counts down to 11:59 PM on the due date in the device's time zone; there is no time-of-day field.
- No editing: to change an item, remove it and add it again.
