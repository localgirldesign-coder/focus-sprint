# 🍅 Focus Sprint

A single-file Pomodoro-style focus timer that runs entirely in the browser. Work in focused bursts, take breaks, and track your daily streaks — no build step, no dependencies, no account required.

## Features

- 25-minute focus sessions, with 5-minute short breaks and 15-minute long breaks
- Circular progress ring with a live countdown
- Optional task label for each sprint
- Sprint history with per-day and per-week counts
- Current and longest day-streak tracking
- All data stored locally in your browser (`localStorage`) — nothing leaves your machine

## Running it

Just open `index.html` in a browser:

```bash
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8420 --directory .
```

Then visit `http://localhost:8420`.
