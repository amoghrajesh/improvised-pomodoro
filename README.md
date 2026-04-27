# Improvised Pomodoro

A browser-based focus timer that decreases work block length across sessions, inspired by the idea that sustained focus is harder to maintain as the day goes on.

## How it works

Instead of fixed 25-minute blocks, this timer uses a descending schedule:

| Session | Work     | Break    |
|---------|----------|----------|
| 1       | 50 min   | 10 min   |
| 2       | 40 min   | 10 min   |
| 3       | 30 min   | 10 min   |
| 4       | 20 min   | 10 min   |
| 5       | 10 min   | 10 min   |

Total: ~2.5 hours of focused work with built-in breaks.

The idea: start with your longest deep work block while energy is high, then gradually shift to shorter bursts as mental fatigue builds — rather than fighting it.

## Features

- Audio cues at every work/break boundary (Web Audio API, no files needed)
- Progress bar per phase
- Session dots showing overall progress
- Pause / Resume / Reset controls
- Dark UI, no dependencies, single HTML file

## Usage

Just open `index.html` in any browser — no server or install required.

```
open index.html
```
