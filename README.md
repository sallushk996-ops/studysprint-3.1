# StudySprint 3.0 — Starter build

A responsive, local-first study planner built with plain HTML, CSS and JavaScript.

## Run it
1. Extract the ZIP.
2. Open the `StudySprint` folder in Acode (or VS Code).
3. Open `index.html` in a browser to use the app.
4. For the best experience on a laptop, use Chrome or Edge.

No build step, account, API key, server, or paid service is required. After the files have been opened once, the app itself does not need an internet connection. The optional Google Fonts import in `style.css` falls back to system fonts offline.

## Included in StudySprint 3.0
- Responsive dashboard for tablet and laptop.
- Study-session form with date, subject, minutes, confidence rating and notes.
- Saved study history with edit, delete, search and subject filtering.
- Weekly study total, weekly goal progress, subject time chart and weakest-confidence subject.
- Dynamic alerts for subject inactivity, goal progress and overdue tasks.
- Custom subjects, branches, chapters and topics.
- Topic completion and important-topic marking.
- Planner tasks with date, time, duration, priority, status, search and filters.
- Revision centre. Completing a syllabus topic automatically schedules three starter revisions (5, 9 and 18 days later); these can be edited or deleted.
- Exam list and countdown.
- Focus Studio with Pomodoro and stopwatch modes.
- Link focus sessions to an existing syllabus subject or a custom subject, with optional chapter/topic and confidence rating.
- Completed focus sessions are saved to Study history and included in weekly totals and subject charts.
- Active timer state is stored locally; elapsed time is calculated from timestamps so switching tabs or briefly leaving the browser does not make the timer drift.
- JSON export/import and reset controls.

## Storage and limitations
Data is saved in the browser's `localStorage` on the current device and browser profile. It does not automatically sync between your tablet and laptop. Use Settings & data → Export backup to move data between devices, then Import backup on the other device. Clearing browser data may erase the app data, so export backups periodically.

The app does not currently send reliable notifications while the browser is closed. Alerts are shown inside the dashboard when you open the app.

## Files
- `index.html` — app structure
- `style.css` — responsive styling
- `script.js` — app logic and local storage

## Focus Studio notes
- Pomodoro focus duration can be adjusted from 1 to 180 minutes; break duration is configurable from 1 to 60 minutes.
- Stopwatch counts elapsed focus time.
- Use Finish & save to add a session to your study history. Reset discards the active timer without saving.
- The browser must remain open for the timer display to update; the saved timestamp lets it catch up when you return.

## Next development stage
Test the core flows on the tablet first. Then we can add a stronger timetable generator, calendar view, more flexible spaced-revision intervals, and optional cloud sync if the competition requirements allow it.

## StudySprint 3.0 3.0 — Insights update

The Insights page keeps detailed analytics separate from the main dashboard. It includes:
- Study time by subject over the last 7 days.
- Study time by chapter when a chapter is linked or entered in a study session.
- Weakest subject based on the lowest average confidence rating recorded during the last 7 days.
- Weekly study-goal progress and remaining hours.

When adding or editing a manual study session, users can link an existing subject, chapter and topic from their syllabus, or enter custom names. Session analytics use the saved subject and chapter names. Existing browser data uses the same local storage key and is preserved.
