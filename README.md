# GymPulse — Personal Gym Attendance, Workout Chart & Membership Tracker

**GymPulse** is a mobile-first, offline-ready Progressive Web App (PWA) designed to help fitness enthusiasts track daily gym attendance, follow a structured 6-day anatomical workout plan, monitor body metrics, and measure membership value.

---

## Key Features

- **Smart Daily Check-In & Live Session Timer**
  - Log daily gym attendance (`Attended`, `Skipped`, `Holiday`, `Gym Closed`, or `Week Off`).
  - Built-in live workout timer, rest interval countdowns (`60s`, `90s`, `120s`), energy ratings, and daily hydration tracking.
- **6-Day Anatomical Workout Chart (Day 1 – Day 6)**
  - Pre-loaded with 33+ strength and cardio exercises grouped by muscle category (`Chest`, `Triceps`, `Back`, `Biceps`, `Legs & Hips`, `Shoulders`, `Forearms`, `Abs`, `Calves`, and `Cardio`).
  - Interactive exercise detail screens featuring dual-pose anatomical start/finish diagrams, step-by-step form instructions, Main/Synergist/Stabilizer muscle breakdowns, Front & Back muscle preview maps, and YouTube tutorial links.
  - Fully customizable—add, edit, reorder, or remove exercises for any day of the week.
- **Interactive Monthly Attendance Calendar**
  - Color-coded monthly view with automatic weekly recovery days, pre-loaded Indian public/festival holidays (2026–2027), and tap-to-edit historical logs.
- **Consistency & Financial Analytics**
  - Track active attendance rate, current and longest streaks, total workout hours, average session duration, **Cost Per Visit (₹)**, and **Money Wasted on Skips**.
  - Includes a downloadable/shareable PNG summary card.
- **Personal Body Metrics & Daily Nutrition Targets**
  - Automatic calculation of **BMI**, **BMR**, **TDEE**, daily calorie targets, protein goals, and hydration requirements based on personal profile details and fitness goals (`Muscle Gain`, `Fat Loss`, `Strength & Performance`, or `General Fitness`).
- **100% Offline-First & Private**
  - All user logs, weight history, workout routines, and membership plans are stored locally on the device via `localStorage`, with one-click JSON backup/restore and CSV export.

---

## Tech Stack

- **Frontend:** Semantic HTML5, Modern CSS3 (Custom Properties, Dark/Light Themes, Responsive Grid/Flexbox)
- **Logic & Visualization:** Vanilla JavaScript (ES6+), Custom Vector SVG Anatomical Illustrations, HTML5 Canvas Summary Generator
- **Storage:** Browser `localStorage` (Zero external backend or database required)

---

## Repository Structure

    GymPulse/
    ├── index.html      # Complete single-file application (UI, styles, logic & SVG anatomy engine)
    └── README.md       # Project documentation and setup instructions

---

## How to Run Locally

1. Clone or download this repository to your computer.
2. Open the `GymPulse` folder and double-click `index.html` to launch it in any modern web browser (Chrome, Edge, Safari, or Brave).
3. For the best mobile experience, open the deployed link on your smartphone and tap **Add to Home Screen** in your browser menu.

---

## License

This project is open-source and available for personal and educational use.
