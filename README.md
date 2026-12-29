# Quiz Application

A responsive multiple-choice quiz built with HTML, CSS and vanilla JavaScript. It needs no frameworks, backend or build step.

**Live demo:** https://<username>.github.io/quiz-application/

## Features

- Six categories: General Knowledge, Science, Technology, Programming, Mathematics and History
- 24 questions (4 per category), shuffled on each attempt
- 10-minute countdown with a low-time warning and automatic submission
- Previous and Next buttons, plus a question palette for jumping to any question
- Mark questions for review
- Progress bar with answered and unanswered counts
- Confirmation before submitting
- Results with score, percentage, time taken and answer explanations
- Retake option and history of the last 20 attempts
- Light and dark themes

## Tech stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox)
- JavaScript (ES6+)
- LocalStorage for quiz history and theme preference

## Project structure

    quiz-application/
    ├── index.html
    ├── style.css
    ├── script.js
    ├── assets/
    └── README.md

## Getting started

1. Clone the repository: `git clone https://github.com/<username>/quiz-application.git`
2. Open `index.html` in a modern browser.

## Configuration

Edit `CONFIG` in `script.js` to change the duration, marks, negative marking or question shuffling.

To add a question:

    q(category, question, 'A|B|C|D', correctIndex, explanation)

The correct index starts at 0.

## Design decisions

- The timer compares `Date.now()` with a fixed end time, so inactive tabs don't cause drift.
- Answers are stored by question ID, so shuffling doesn't affect scoring.
- Refreshing the page ends the active quiz.

## Screenshots

_Coming soon._

## Deploying to GitHub Pages

1. Push the project files to the `main` branch.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, then select `main` and `/ (root)`.
