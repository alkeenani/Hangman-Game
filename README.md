# Hangman Game

A browser Hangman game: a random word or phrase is picked from one of 16 categories, and you guess it letter by letter from an A–Z keyboard before the drawing is completed in 8 wrong guesses.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Live demo:** https://alkeenani.github.io/Hnagman-Game/

![Hangman game screen](docs/screenshot.svg)

## Features

- **207 words and phrases in 16 categories** — programming, animals, countries, sports, food, movies, technology, names, famous people, places, characters, jobs, vehicles, nature, games, and space; the category of the current word is shown as a hint
- **Multi-word phrases included** — entries like "POLAR BEAR" and "ARTIFICIAL INTELLIGENCE" render with a visible gap for the space
- **8 wrong guesses** — each miss adds a stage to the CSS-drawn hangman (stand, gallows, rope, head, body, animated arms, animated legs); the eighth miss ends the game and reveals the word
- **A–Z letter keyboard** — generated in JavaScript; a guessed letter is marked and cannot be picked again, and every matching position in the word is revealed at once
- **Sound effects** — separate clips for a correct letter, a wrong letter, game over, and victory (`src/`)
- **Win/lose record** — total wins and losses are kept in `localStorage` and shown next to the profile avatar across visits
- **Custom profile picture** — click the avatar to upload your own image; it is stored in `localStorage` and restored on reload
- **Win rating** — finishing with 0 wrong guesses earns "Legendary", scaling down through Master, Expert, and Pro to Beginner, shown in an animated end-game popup with a New Game button
- **Responsive layout** — breakpoints at 1024px, 767px, and 480px

## Tech stack

- **HTML5** — game layout and audio elements (`index.html`)
- **CSS3** — the hangman drawing and its stages, letter keyboard, popup, and responsive rules (`main.css`); Fira Code from Google Fonts and Font Awesome 6.5.2 from CDN
- **Vanilla JavaScript** — word bank, game state, win/lose handling, sounds, and `localStorage` persistence (`main.js`)

## Getting started

No dependencies or build step — open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/alkeenani/Hnagman-Game.git
cd Hnagman-Game
python -m http.server 8000
# then open http://localhost:8000
```

A word is ready as soon as the page loads; click letters to guess.

## Project structure

```text
Hnagman-Game/
├── index.html          # Layout: profile, category hint, drawing, keyboard, word slots
├── main.css            # Styles, hangman drawing stages, popup, responsive rules
├── main.js             # Word bank (16 categories), game logic, sounds, persistence
├── img/
│   └── avatar-05.webp  # Default profile avatar
└── src/
    ├── success.mp3     # Correct-letter sound
    ├── fail.mp3        # Wrong-letter sound
    ├── Game_Over.mp3   # Game-over sound
    └── Victory_Sound.mp4
```

## What I learned

- Building a complete game state machine in vanilla JavaScript — guess, reveal, miss, win, lose, restart
- Drawing and animating a character with pure CSS, driven by stage classes from JavaScript
- Persisting player data (win/lose record and an uploaded avatar as a data URL) in `localStorage`

## Author

**Mohamed Ebrahim** — MERN Stack / Front-End Developer

- Portfolio: https://my-portfolio-alkenani.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mohamed-alkenani/
- GitHub: [@alkeenani](https://github.com/alkeenani)
