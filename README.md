# Multiple choice quiz

A one-page website that turns an exam file into a multiple choice quiz. Answers appear in a random order, and every question you don't get right on the first check is saved so you can be quizzed on just those.

**Live site:** https://mbtester321-boop.github.io/multiple-choice-quiz/

## Features

- Import one or more `.rtf` or `.txt` exam files with the file picker or by dropping them on the page
- Answer order is shuffled for every question, with an optional shuffled question order
- Quiz on 10, 25, 50, 100 or all questions
- **Click** an answer to choose it, **double-click** to check it, **triple-click** to check it and show the correct one
- Changing your choice before checking never counts against you
- Score popup with the percent right on the first try, and a button to start a new quiz with the questions you missed
- Missed questions and quizzes in progress are remembered between visits
- Keyboard controls: `1`–`4` choose, `Enter` checks, `R` shows the answer, `←` and `→` move between questions
- Liquid glass interface that refracts the background, with a simpler version where WebGL 2 is unavailable

## Exam file format

One question per line, with the parts separated by `;;`. The correct answer always comes first; the site shuffles them.

```
question;;correct answer;;wrong answer;;wrong answer;;wrong answer
```

For example:

```
Capital of France;;Paris;;Lyon;;Marseille;;Nice
```

Lines need a question, a correct answer and at least one wrong answer. Lines with missing parts are skipped and reported.

## Privacy

Files are read in your browser and never uploaded. Exams, progress and missed questions are stored in that browser only, so they don't carry over to other devices.

## Tech stack

Plain HTML, CSS and JavaScript in a single file, with WebGL 2 for the glass. No dependencies and no build step.

## Setup

Open the live site, or clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/mbtester321-boop/multiple-choice-quiz.git
open multiple-choice-quiz/index.html
```

## Project structure

- `index.html`: the whole site, including the background image
- `.gitignore`: keeps exam files and system files out of the repo
