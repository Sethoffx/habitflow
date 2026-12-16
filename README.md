
# habitflow

# HabitFlow

A lightweight, responsive habit tracker built with **HTML, CSS, and vanilla JavaScript**. HabitFlow helps you create daily routines, record completions, and keep an eye on your consistency.

## Features

- Create habits with a name and emoji.
- Mark a habit complete or incomplete for the current day.
- Delete habits you no longer need.
- Daily completion percentage and active habit count.
- Current streak for each habit and best active streak.
- Weekly completion overview.
- Automatically saves data in browser `localStorage`.
- Responsive layout for desktop, tablet, and mobile.
- No frameworks, build tools, or API keys required.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in your browser.
3. Add a habit and start tracking your progress.

For a local development server, you can use the **Live Server** extension in Visual Studio Code.

## Project structure

```text
habitflow/
├── index.html    # App structure and accessible controls
├── style.css     # Layout, colors, and responsive styles
├── script.js     # Habit logic, statistics, and local storage
├── README.md     # Project documentation
└── .gitignore    # Common files to exclude from Git
```

## How data is stored

Habits are saved in your browser using `localStorage` under the key `habitflow-habits-v1`. Your data stays on the device and browser where you use the app. Clearing browser storage or switching browsers/devices will not transfer your habits.

## Built with

- HTML5
- CSS3 (Grid, Flexbox, responsive media queries)
- JavaScript (ES6+)
- Browser Local Storage API

## Ideas for future improvements

- Edit an existing habit.
- Custom schedules (weekdays or selected days).
- Export and import habit data.
- Theme switcher.
- Calendar view and longer-term analytics.
- Optional cloud sync with user accounts.

## Screenshots

Add a screenshot of the running app here, for example:

```md
![HabitFlow dashboard](screenshots/dashboard.png)
```

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
