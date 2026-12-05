# Jot

Time-blocked day planner and quick notes (projects, notes, subtasks) in one offline app. Jot saves locally as you work and can automatically back up to your Supabase account.

## Install
1. Create a GitHub repo (e.g. `jot`) and upload every file in this folder to the root.
2. Settings → Pages → Deploy from branch → `main`, `/ (root)` → Save.
3. After a minute, open `https://<your-username>.github.io/jot/` in Chrome on your phone → ⋮ → **Install app** (or Add to Home screen).

Open Jot online once on each device so it can cache the app. Then you can reopen it offline, use the home-screen shortcuts, edit your lists and logs, and import or export JSON backups.

## Enable cloud backup
1. Create a [Supabase project](https://supabase.com/dashboard). In its **SQL Editor**, paste and run `setup-supabase.sql`.
2. In **Authentication → Users**, create an email and password user for Jot and confirm the email. Keep the password private.
3. Open the project’s **Connect** dialog and copy its HTTPS project URL and publishable key (`sb_publishable_…`).
4. In Jot, open **More → Cloud backup**, enter those project details, and sign in with the user you created. Existing data on that device will be backed up automatically. On another device, sign in with the same account to restore the cloud copy.

Jot saves on the device immediately and syncs shortly after edits while it’s open. If you close Jot while offline, open it again when you have a connection. If two devices have independent edits, **More → Cloud backup** asks you which copy to keep. Export your local copy before choosing if you want a separate copy of those edits. Use one Jot tab at a time in each browser profile.

To update an existing installation, publish at the same web address to keep the existing device data. If you move to a different address, export the data from the old address and import it on the new one.

## Enable notifications
Jot can remind you when a time block is about to start, send your plan for the day in the morning (or a nudge to make one), and check in in the evening if some blocks aren't checked off. The reminders are sent by a small function on your Supabase project, so cloud backup needs to be on first.

1. In Jot, open **More → Notifications** and tap **Copy setup SQL**. In Supabase, open **SQL Editor**, paste it into a new query and press **Run**. (The file is `supabase/push-setup.sql`; Jot fills in your project address.)
2. Tap **Copy function code**. In Supabase, open **Edge Functions → Deploy a new function → Via Editor**, name it `jot-push`, replace the sample code with it and deploy. (The file is `supabase/functions/jot-push/index.ts`.)
3. In that function's settings, turn off JWT verification and save. The every-minute check proves itself with its own secret instead.
4. Back in Jot, tap **Turn on for this device**, allow notifications and tap **Send a test**. The test also tells you whether the every-minute check is running. Repeat this step on each device you want reminders on.

Choose what you're reminded about and when on the same screen. Reminders are worked out from your cloud backup, so changes reach them once Jot syncs, and they can arrive a minute or two late. On iPhone, add Jot to the Home Screen and open it from there first (iOS 16.4 or later). If you change `jot-push/index.ts`, deploy the new code to the function again. **The time-blocks update changed this file:** copy the function code again from More → Notifications and redeploy `jot-push`, or the morning and evening reminders will keep looking for the old Daily 3.

## Moving your data over
Data doesn't follow between the Claude artifact and this installed version (or the old Daily Three app).
In the artifact: ⋯ → Export backup. In the installed app: ⋯ → Import backup and pick that file.

## Tips
- `#projectname` in a quick note files it under that project (a prefix works: `#rap` → Raptor).
- **Daily** is a time-blocked day. A week strip at the top switches days (‹ › step a day at a time). Below it: **Today's goal** (one line for the day), **Your day** and **Anytime**.
- **Your day**: tap an hour or half hour to block it out. Pick what goes in it: your notes come first (Priorities, then each notes project), then Focus, tasks you've typed before and project or business steps. Typing in the picker searches all of them, or press Use to make a new task from what you typed. Then choose how long: 30 minutes, 1 hour, 1½ hours, 2 or 3 hours. Overlapping blocks sit side by side, and today shows a red line for now.
- **Drag blocks** to move them (15-minute steps) or drag a block's bottom edge to change its length (30-minute steps). On a phone, press and hold a block before dragging, so a swipe still scrolls. Tap a block to rename it, move it to another day or delete it. Check it off when it's done.
- **Anytime**: things for the day without a set time. Leave the start empty when adding a block, or use **+ Add for anytime**.
- **Templates** (Daily ⋯ → Templates and week plan): save the days you plan often, like a workday or a day off. An empty day shows your templates at the top, so one tap fills it in; Daily ⋯ also has **Use a template on this day**, **Save this day as a template** and **Clear template blocks from this day**. **Start with an example week** sets up a workday, a workday with a workout and a day off.
- **Week plan**: give each day of the week a template. **Fill this week now** or **Fill next week** adds them; with **Fill in my days automatically** on, Jot keeps the coming seven days filled in. Each day is filled once, so your changes stay, and days off (paused all-day events) are left empty. Template blocks are ordinary blocks once they're on a day.
- **Repeating blocks**: set Repeat to every day, weekdays, weekends or weekly. Deleting one asks whether to skip just that day or stop it from there on. Daily ⋯ → Repeating blocks lists them.
- The calendar button on a note or subtask (**Plan into a day**) blocks out time for it. Checking off the block checks off the note or step; a **Work on …** block for a project or business logs an update with the time spent.
- **Calendar** (folded under the day): the month view (‹ › change month, tap a day to open it) and a *Coming up* list of all-day events and blocks planned ahead. **Focus**, also folded, holds the bigger things you're working on; tap one to block out time for it.
- **Week in review** (Daily ⋯, or the prompt that shows on Sundays and Mondays): blocks done and hours blocked per day, where the time went, notes checked off, project and business updates, workouts, goal progress, money and reading, plus three short prompts to look back. **Plan … onward** jumps to the next week.
- **All-day events** (Daily → Calendar → + Event, or ⋯): hunting trips, holidays, travel. "Pause daily tasks" marks it a day off, with no morning or evening nudges if nothing is planned. "Repeats every year" for holidays.
- **Goals**: each goal has a date countdown and any mix of trackers (Edit → + Add a tracker): Checklist (topics/milestones), Count (problems, chapters), Score (practice exams vs. a passing mark), Consistency (days a week, tap the day dots) and Time (hours). The first tracker with progress also shows on the Daily tab.
- **Standards**: workouts, recipes, grocery lists. Switch a doc to Checklist for things like groceries, then "Uncheck all" to reuse it.
- Notes → ⋯ → Reorder projects changes the order of the project chips.
- Open a note to set its priority: **High** moves it to the top of its list, **Low** sends it to the bottom.
- Make a notes project called **Priorities**: everything in it, plus any high-priority note, shows near the top of the block picker.
- **Send to business**: open a note → **Send to business**, pick the business, then add it as a roadmap step (open subtasks become steps too, and its notes text is kept as a business note) or as a business note. Blocks already planned for it follow along.
- Each active project or business has a **Work on …** option in the block picker. Checking off that block logs an update on the project.
- Long typed notes and voice notes get a short title (about five key words, filler dropped), and the full text is kept as the note.
- Every group in the block picker, the Projects and Businesses sections, and each project stage can be collapsed. Jot remembers what you collapsed on each device.
- **More → Books**: a list of books to read. **Start** moves one to Reading now and **Finish** files it under Finished with the date.
- **Reading notes**: tap the mic on a book to dictate a note while you read. Add the page if you like. **Save, next note** saves it and keeps listening, so you can capture several thoughts in a row. Tap a book to see its notes, type one instead, or delete one.
- **Projects** tab: tracked projects (steps, target date, updates log, costs) and, in the Businesses section, one workspace per business with the sections you pick at setup (roadmap, products or services, orders or jobs, money, equipment, notes). Open a note → **Start as project** moves it out of the backlog; the calendar button on a step blocks out time for it.
- **More → Car**: add a vehicle, update the odometer now and then, tap **Done** when you do a service. Jot estimates mileage between readings and predicts each due date (whichever of miles or months comes first). Anything due within 30 days shows on the Daily tab. **+ Fill-up** logs gas (gallons, cost, odometer) for mpg, days between fills and monthly fuel cost; **+ Expense** covers insurance, parking, repairs and the rest, and Spending totals it all by category.
- **Voice notes**: the mic next to the note box. Short dictation becomes the title; longer dictation gets a title from its first clause and keeps the full text in the note. For offline dictation, open Voice Notes while online and tap **Download offline dictation** if your browser offers it. If the browser or language lacks on-device speech recognition, you can still type and save a voice note offline.
- Workouts and Standards now live under **More**.
- `?tab=work`, `?tab=goals`, `?tab=docs`, `?tab=build`, `?tab=books` or `?tab=car` opens straight to that tab.
- Export a backup now and then.

## Updating
After changing any app file, bump the version suffix in `CACHE` in `sw.js` (for example, from `v8` to `v9`). Give Jot a moment online to fetch the update, then reopen it.

To tell yourself what changed, add an entry at the top of `WHATS_NEW` in `index.html` with the next `v` number, a date, a title and a few short lines. Each device shows the entries it hasn't seen once, the next time Jot opens; More → What's new shows them again.
