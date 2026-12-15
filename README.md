# CodeAlpha_FitnessTrackerApp

Live demo: https://manishrajkarn1.github.io/CodeAlpha_FitnessTrackerApp/

A simple fitness tracker for logging daily activity and seeing your progress. Built for the **CodeAlpha App Development Internship (Task 3)**.

## Features

- **Manual logging** of activity type, date, duration (minutes), calories burned and steps
- **Daily dashboard** with progress bars for steps, calories and active minutes against your goals
- **Editable daily goals** (defaults: 8,000 steps, 500 kcal, 30 minutes)
- **Weekly summary** with a 7-day bar chart you can switch between calories, minutes and steps, plus weekly totals and active days
- **History list** of recent activities, with delete and confirmation
- Data is saved in the browser with `localStorage`
- Responsive layout with automatic light and dark mode

## Tech Stack

- HTML5
- CSS3 (CSS variables, grid, `prefers-color-scheme`)
- Vanilla JavaScript
- Inline SVG for the chart (no chart library)

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/CodeAlpha_FitnessTrackerApp.git
   ```
2. Open `index.html` in any modern browser. No build step or server is needed.

## How It Works

- Each activity is stored as `{ id, type, date, mins, cals, steps }` inside one object together with the goals.
- That object is saved to `localStorage` under the key `fitness:v1` after every change.
- The dashboard adds up all entries for today and divides by each goal to get the progress bar percentage.
- The weekly chart groups entries by date for the last 7 days and draws the bars as SVG rectangles scaled to the highest value.

## Project Structure

```
CodeAlpha_FitnessTrackerApp/
├── index.html    # markup, styles and script in one file
└── README.md
```

## Possible Improvements

- Edit existing entries
- Weekly and monthly goals, streaks and badges
- Export data as CSV
- Firebase login and cloud sync
- Package as a mobile app with Flutter or React Native

## Author

**Manish**, B.Tech Artificial Intelligence student
LinkedIn: <add your profile link>

## Acknowledgements

Created as part of the CodeAlpha internship program. @CodeAlpha
