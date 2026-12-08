# Better Habits

**Attention Studio · Personal Productivity Collection**
Take control of your time. Protect your attention. Build better routines.

Better Habits helps you build routines that last, run time-limited challenges and see your progress. Missing a day is treated as normal: it never wipes out your work. The app is one file, `better-habits.html`, which you open in your web browser. It needs no installation, account or internet connection.

---

## Getting started

1. Save `better-habits.html` somewhere easy to find, for example your Documents folder.
2. Double-click it. It opens in your default browser.
3. The welcome guide offers seven starter habits to choose from. You can also load **sample data**, which adds ten weeks of made-up habits and check-ins so you can see the calendar and insights. Sample entries are labelled “Sample” and can be removed in one click.
4. Bookmark the page so you open the same file each time. Your data belongs to this file in this browser (see “Your data and backups” below).

Supported browsers: recent versions of Chrome, Edge, Firefox and Safari on desktop, tablet or phone.

---

## User guide

### Dashboard (Today)
- **Today’s habits**, grouped by morning, afternoon, evening and any time.
- **Today’s progress**: the share of today’s habits done, where partial check-ins count in part.
- **This week**: one bar per day.
- **Current streaks**.
- **Active challenges** and **recent milestones**.
- **Upcoming reminders** for today and tomorrow.

### Checking in
- **Select the circle** next to a habit to mark it done. Select it again to undo.
- For habits with a target, such as 8 glasses or 20 minutes, use **− / +** to record partial progress. The circle fills as you go.
- The **options button (⋯)** lets you choose **Done**, **Partly done**, **Rest day** or **Not done**, enter an amount and add a note.
- To correct an earlier day, use the Calendar, or open a habit and choose **Edit that day**. The habit page lists every previous check-in, each with an Edit button.

### Missed days don’t count against you
- **Rest days** and **paused** days are left out of streaks and completion rates.
- **Forgiving streaks**: one missed day in a row doesn’t reset a streak. A second missed day in a row does. You can switch this off in Settings.
- Today never counts as missed until the day is over.

### My Habits
Each habit has:
- A name, description and category.
- A **schedule**: every day, specific weekdays, a number of times per week, or every few days.
- A **start date** and **preferred time**: morning, afternoon, evening or any time.
- A **target**: just do it, a number of times, or a number of minutes.
- An optional **reminder time** and **personal target**, for example 50 completions.
- **Active** or **paused** status.

The list shows each habit’s current and best streak, its last 30 days and a 14-day strip. It can be filtered by status or category and searched. Open a habit to see its six-month history, weekly trend and every check-in.

### Challenges
- Build a **7, 14, 21 or 30-day** challenge, or choose any length from 2 to 365 days.
- Set how many days count as success, so a 30-day challenge can allow a few days off.
- Each challenge follows one of your habits, or creates a new daily habit, so one check-in counts for both.
- Six **starter challenges**: daily reading, consistent morning routine, daily movement, less unnecessary phone use, regular journaling, and learning something new.
- Run several at once, end one early, edit or delete. Deleting a challenge keeps its habit.

### Calendar
- **Month view**: each day shows how many scheduled habits you did, with a progress bar and a check mark when everything was done.
- **Week view**: a grid of habits by day. Select any cell to check in or undo.
- **All habits**, or one habit at a time with done, partly done, rest day and not done marks.
- Select a date to see that day’s habits on the right and correct them.

### Milestones
Worked out from your check-ins each time, so they can’t go out of date:
- **First habit completed**.
- **First seven-day streak**, then 30 and 100 days. Weekly habits count 4, 12 and 26 weeks.
- **Challenge completed**.
- **Personal target reached**.
- **Consistency**: 10, 50, 100 and more check-ins, a first perfect week, and four consistent weeks in a row.

A new milestone shows one short message. There are no badges, points or animations. **Coming up** shows your closest next milestones.

### Insights
For the last 30 days, 90 days or 12 months:
- Overall completion rate compared with the previous period.
- Check-ins done, perfect days, longest current streak, challenge completion rate, and active habits.
- **Weekly consistency** (12 weeks) and **monthly consistency** (12 months).
- A **table of every habit**: completion rate, an 8-week trend line, current streak, longest streak and completions.
- Completion rate by **day of the week**, **longest streaks**, and how each **challenge** went.

### Reminders
Reminders appear inside the app at the time you set, with a **Mark done** button. You can also turn on desktop notifications in Settings. They work while Better Habits is open in a browser tab, including a background tab. A single HTML file can’t send reminders while it’s closed.

### Settings
- **Categories**: add, rename, change the icon, or delete. You choose where the habits move.
- **Streaks**: allow one missed day in a row, or not.
- **Reminders**: desktop notifications.
- Theme (light, dark or match your device), five colour palettes (white, light pink, light purple, light sage and light teal), page tips and the welcome guide.
- Backup and restore, sample data, and reset.

---

## Feature summary

- Daily, specific-weekday, times-per-week and every-few-days schedules
- Simple, count and minutes targets, with partial completion
- One-tap check-ins, rest days, notes, and correcting any past day
- Forgiving streaks; rest and paused days never count against you
- Pause and resume habits without losing history
- 7, 14, 21, 30-day and custom challenges, six starter challenges, several at once
- Month and week calendars with completion marks; check in from the calendar
- Restrained milestones worked out from your records
- Insights: completion rates, weekly and monthly consistency, per-habit trends, challenge completion, longest streaks, weekday pattern
- In-app reminders, with optional desktop notifications
- Custom categories with icons
- Light and dark themes, responsive from phone to desktop, full keyboard support, screen-reader labels
- Optional, clearly labelled sample data; JSON backup and restore (replace or merge); reset with typed confirmation; undo after deleting
- Works offline from a single file. No accounts, tracking, analytics or network requests.

---

## Your data and backups

**Where it’s stored.** Everything you enter is saved inside your browser on this device, in the browser’s built-in database (IndexedDB). If that isn’t available, the app uses the browser’s local storage instead. Settings → Your data shows which one is in use. Nothing is ever sent over the internet.

**When data can be lost.**
- Clearing your browser’s history or site data can delete it.
- Private or incognito windows delete it when closed.
- Another browser, another device or another user profile won’t see it.
- Moving or renaming the HTML file may make some browsers treat it as a new app with no data.
- If the browser blocks storage entirely, a warning appears at the top of every page. Your changes then last only until you close the tab.

**Back up regularly.** Go to Settings → **Export backup**. A file named like `attention-studio-better-habits-backup-2026-12-07.json` is saved to your downloads folder. Keep it somewhere safe. The app reminds you if your last backup was more than two weeks ago.

**Restoring or moving to another device.** Open Better Habits on the new browser or device, go to Settings → **Import backup** and choose your file. You’ll see what the file contains before anything changes. Then pick:
- **Replace**: your current data is replaced with the backup.
- **Merge**: the backup is added to what’s there. Where the same habit has a check-in for the same day in both, the most recently edited one is kept.

Files from other apps, including other Attention Studio apps, and damaged files are rejected without changing anything.

**Starting over.** Settings → **Reset all data** deletes everything after you type “Better Habits” to confirm.

## Installing the app

This repository includes a Progressive Web App build. Deploy it from an HTTPS host such as GitHub Pages, open `index.html`, then choose **Install app** in the browser menu or address bar. After the first visit, the app shell is cached for offline use. `file://` opening still works for the HTML app, but browser installation requires HTTPS.
