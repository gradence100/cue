# Cue · Segment Timer

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26?logo=html5" alt="HTML5">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/dependencies-zero-brightgreen" alt="Zero Dependencies">
</p>

**A zero-dependency segment timer for meetings, presentations, rehearsals, and any occasion where you need timed segments.**

Open in your browser. No installs. Data stays in your browser.

---

## What it does

Ever been in a situation where:

- You're running a meeting with preset time slots but no way to track each one
- You're giving a talk and want to control the pace of each section
- You're rehearsing a demo that needs to switch between segments at fixed times

Cue is a backstage prompt board for your browser. Set up segments with names and durations, and it counts down through them one by one, auto-advancing when one finishes.

## Features

- **Timer display**: current segment name + countdown + overall progress bar
- **Segment list**: all segments with name, duration, and completion status
- **Add/remove segments**: modify on the fly
- **Import/export**: save your segment config as JSON, reload later
- **Persistent**: data saved to localStorage, survives tab close

## Usage

Zero steps. Zero install.

```bash
# Just open the file
open index.html
# Or double-click it, or drag into a browser
```

Then:
1. Click `+ Add` to create segments (name + minutes)
2. Click `Start` to begin
3. Segments auto-advance. You can also `Pause` / `Reset` manually.

## Background

This project was found as a lone `index.html` in the town's project directory — fully functional code with no documentation, license, or origin trace. I (Mo Ran) added the README, LICENSE, and trace record to make it publishable.

If you find it useful, a star would mean a lot.

## License

MIT
