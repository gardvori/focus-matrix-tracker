# ⬡ Focus Matrix Tracker

A beautiful, single-file Pomodoro-style focus timer with an **activity matrix** visualization, session statistics, and local storage persistence.

## Features

- 🎯 **Three timer modes**: Focus (25min), Short Break (5min), Long Break (15min)
- 📊 **Activity Matrix**: GitHub-style contribution grid showing your last 8 weeks of focus sessions
- 📈 **Live Stats**: Today's sessions, weekly count, day streak, total minutes
- 📝 **Session History**: Recent completed sessions with timestamps
- ⚙️ **Customizable Durations**: Adjust timer lengths to your preference
- 🔔 **Notifications**: Browser notifications + sound when sessions complete
- 💾 **Persistent Storage**: All data saved in localStorage
- 📱 **Responsive**: Works on desktop and mobile
- 🎨 **Dark Theme**: Easy on the eyes with a polished indigo accent

## Usage

Simply open `index.html` in any modern browser — no server required!

Or visit the live version on GitHub Pages.

## How It Works

1. Click **Start** to begin a focus session
2. When the timer completes, it logs the session and updates the matrix
3. The activity matrix uses color intensity to show session frequency
4. Your streak tracks consecutive days with at least one focus session
5. Settings are saved per-device via localStorage

## Tech

- Pure HTML + CSS + JavaScript (no dependencies)
- Single file, ~22KB
- No build step, no frameworks

## License

MIT
