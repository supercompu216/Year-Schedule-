# Year Schedule

A static neumorphic yearly schedule: month and day calendar, events with times, alarms, light/dark mode, five accent colours, and a voice assistant that speaks the time, date and today's events.

Created by Sheikh Inam Ul Haq.

## Publish on GitHub Pages
1. Create a new public repository on GitHub (for example `year-schedule`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository root.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/year-schedule/`.

## Notes
- No build step and no external dependencies.
- Events are saved in each visitor's own browser (localStorage); they are private to that device and not shared.
- Alarms only ring while the page is open in a browser tab.
- Voice input needs HTTPS (GitHub Pages provides it) and microphone permission. Best in Chrome, Edge or Safari.
