# Swim Portal Stopwatch: Support

Swim Portal Stopwatch is a stopwatch built for swim coaches. Time laps, and count and time strokes at the same time, with big buttons that forgive a bad thumb aim. You sign in with your Swim Portal coach account, and while a race runs you can bring up a swimmer's best times, splits and time standards for quick reference. It works on iPhone and iPad (iOS 18 or later).

[Privacy Policy](privacy)

## Contact

Questions, bug reports or ideas: email the developer at [wavmaker11@gmail.com](mailto:wavmaker11@gmail.com).

Please include your device model, iOS version and the app version (so I can help quickly).

## Signing in

The app is for coaches and administrators of a team that uses Swim Portal. Sign in with the same email and password you use on the Swim Portal website. Family accounts can't sign in to the app. Your password is used only to sign in; the app does not keep it, and keeps a sign-in token on your phone instead. If you can't sign in, check that you can sign in on the website first, or ask your team's administrator to approve your account. Use **Sign out** in Settings when you finish on a shared phone.

## Swimmer and event reference

Tap the reference button in the middle of the bottom row to open the reference sheet over the stopwatch. Choose a swimmer and an event to see their best time, best splits, goal time and time standards, and how close they are. The stopwatch keeps running while the sheet is open.

Right under the best time, **Show on the stopwatch** chooses which splits appear in the strip under the lap list:

- **Best swim splits** (chosen automatically). If the best swim has no recorded splits, or only some, the splits are estimated from the swimmer's last 3 swims (or the team's Top 10 when those aren't available), and the strip says "est. splits".
- **Goal time splits**: the swimmer's nearest goal for that event whose target date hasn't passed (or, if every date has passed, the most recent). A goal they have already met, meaning their best time is as fast or faster, is never shown.
- **Custom time splits**: type any time (like 10499 for 1:04.99) to see its splits, then tap **Show on the stopwatch**. Nothing changes on the stopwatch until you do.

Further down, **Championship cuts**, **USA motivational times** and **Team records** (the JETS record for the swimmer's age group and the Open record, with who holds it and how far their best time is from it) show how close the swimmer is. Team records are kept for yards and long course meters.

After you stop the stopwatch, any **new** championship cut, USA motivational time or team record the swimmer doesn't have yet, and whose time the final time equals or beats, appears as a badge column after Final. Each shows the standard's name and its exact qualifying time, so you can check it against the official time on the scoreboard. Swipe the strip sideways to see them all.

When the strip is showing anything other than the best time, its title line says so in orange capitals (GOAL or CUSTOM).

### Following a meet: Next and Previous

When you open an event from "At a meet", a bar above the splits strip shows the event and swimmer with Previous and Next buttons. They step through the meet in running order (by event, slowest entry time first, swimmers with no time first); the order follows the seed times, so it is only an approximation of the real heats. They work when the clock is reset, or after the race is saved. In Settings, "Swimmers I Time" lets you choose the sites and practice groups you follow, and the At a meet list can also be narrowed to one day.

### Practice pack

On the **Find a swimmer** tab, tap **Download** to save the swimmers at the sites and in the groups you chose in Settings (Swimmers I Time; everyone if none are chosen). Every swimmer's best times, splits, goals, standards and team records for the events they have swum in the last three years are then on your phone, so looking a swimmer up at practice is instant and works with no signal. Searching by name shows the practice pack's swimmers immediately. An event a swimmer has never swum, or a swimmer outside your sites, is looked up on the portal as before.

The pack keeps itself current: when the app opens it checks (at most about once an hour) whether results, goals, standards or team records have changed and, with "Update the practice pack automatically" on in Settings, downloads only the swimmers who changed. If it can't reach the portal, the pack row shows when the data is from. You can also tap the menu on the pack row and choose **Update now**, or remove the pack. Changing your sites or groups in Settings shows an **Update** button so the pack follows them.

### Pool day packs

On the At a meet list, tap Download to save the meet on your phone. After that the swimmer lists, references and Next and Previous work with no signal. Tap the menu next to "Saved on this phone" to update or remove the pack. Packs are also listed in Settings under Offline packs, and are removed when you sign out. Download again before the meet if entries changed.

## Getting started

In the app, tap the gear icon in the lower right corner to open **Settings**, then tap **View Instructions** for a full guide. The basics:

- **Start, Lap, Stop:** time a race and record each lap. Tap **Save** after Stop to keep it, or **Reset** to clear it.
- **Count:** tap for each stroke cycle. The count for each lap shows in the lap list. It works with or without the clock running.
- **Rate:** tap at the start of a cycle and again after counting 1, 2 or 3 cycles (set **Cycles to Count** in Settings). The app works out the stroke rate, and the lap list shows the median rate for each lap. Tap a lap row to see every rate taken in that lap. With Cycles to Count set to 1, Count and Rate combine into one button.
- **Add :05:** missed the start? When the clock is at zero, tap Add :05 a few times, then press Start on the matching second of the race clock to sync up.
- **Alt Lap:** adds the last two splits for you, so 50 splits give you 100 splits.
- **Saved races:** tap the folder icon to open, search, edit, share and delete saved races.

## Advanced Stats Mode

Turn on **Advanced Stats Mode** at the top of Settings to time what happens at each wall. The Lap button becomes **Next Mark** and records, in order, the **Breakout**, **Turn Start** and **Turn End** of each lap. Each lap then shows its three parts along with the stroke count and median rate. If you miss a mark, hold the Next Mark button for half a second to skip it, or fix it afterwards with **Edit > Edit Marks** in the saved race. You can only switch the mode on or off while the stopwatch is reset.

## Saving, searching and sharing races

- **Edit** a saved race to add a name, swimmer, event and course (SCY, SCM or LCM). You can then search by swimmer, event, course or name; several words work together, like "jane 100 free".
- **Change stroke counts** in any lap in half-stroke steps, before or after saving.
- **Share** a single race as a PDF or a spreadsheet (CSV).
- **Export several races at once:** tap **Select**, tick the races, tap **Export**, and choose a PDF for each race, a CSV for each race, or one spreadsheet of every lap of every race.
- **Delete several races at once:** tap **Select**, tick the races, tap **Delete**.

## If the app closes, and starting quickly

- **Resume:** a race in progress is kept on your phone after every tap. If the app closes or the phone restarts before you Save, the app offers to **Resume** or **Discard** it the next time you open it. A running clock keeps counting, so no time is lost.
- **Lock Screen and Dynamic Island:** while a race runs, its time also shows on the lock screen and in the Dynamic Island. The first time, iOS asks whether to allow Live Activities (you can change this in the iPhone Settings app).
- **Start without opening the app:** add the **Start Stopwatch** control to Control Center or the Lock Screen (touch and hold, tap Add a Control, choose Swim Portal Stopwatch), assign it to the Action Button (iPhone 15 Pro and later), or tell Siri "Start the stopwatch in Swim Portal Stopwatch". The clock counts from the moment you pressed. Opening an app takes a moment, so for the most exact start, press Start in the app.

## Frequently asked questions

**What does Auto Half Stroke Mode do?**
In freestyle and backstroke a swimmer may finish a lap with half a stroke cycle. With the setting on, if your taps suddenly come more than 30% faster than the tap before (for example, when you switch to tapping every hand entry as the swimmer nears the wall), the Count button counts in halves until you press Lap or Reset. It needs a steady rhythm first, at least three taps in the lap.

**Can I change the units of the stroke rate?**
Yes. In Settings choose **Seconds Per Cycle** (the default) or **Cycles Per Minute**.

**Can I turn the haptics off, or choose which buttons buzz?**
Yes. In Settings you can choose which buttons give haptic feedback. You can also flip the buttons horizontally.

**Will the screen stay on?**
Yes, while the stopwatch is showing. It is allowed to lock after 30 minutes with no taps, and a running clock stays correct while the phone is locked.

**Are my saved races backed up?**
Races are saved on your device. When you are signed in to iCloud, they are also backed up to your private iCloud account and can appear on your other devices. See the [Privacy Policy](privacy).

**I deleted a race by mistake.**
Deleted races cannot be brought back, which is why the app asks you to confirm when you delete several at once.

**Does the app collect my data?**
Only what it needs to sign you in. See the [Privacy Policy](privacy).
