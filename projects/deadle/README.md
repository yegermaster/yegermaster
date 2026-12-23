<p align="center"><img src="img/g0.jpg" alt="Deadle title screen" width="240"/></p>

# Deadle: from a Python side project to a mobile game

**A daily history guessing game: name a famous person who has died, in five tries, from clues about when they died, how old they were, where they lived and what they did.**

Over two and a half years Deadle went through two lives. First a small web game in Python and Flask, then a complete rebuild as a mobile app for Android and the web, now preparing for launch in early 2027.

> The source code is private while the app gets ready to launch. This page shows how the product and its design evolved, using real screenshots from each version.

| | Version 1: the website (2024 to 2025) | Version 2: the app (Nov 2026 to today) |
|---|---|---|
| **Platform** | Web (Python, Flask, SQLite) | Android + web (React, TypeScript, Capacitor) |
| **People to guess** | about 6,600 | 40,778 |
| **Clues** | gender, death year, occupation, country, continent | died, age at death, gender, country (with distance and direction), trade |
| **Sign-up** | username and password required | none; progress stays on the device |

---

## Version 1: the website

### April 2024: a search box and a reveal
The project started on 8 April 2024. From day one it had name autocomplete, so a spelling mistake never cost a turn, and a reveal screen with the person's portrait and details.

<p>
<img src="img/a1.jpg" alt="Autocomplete while typing a name" height="220"/>
<img src="img/a2.jpg" alt="Reveal screen with portrait" height="220"/>
</p>

### December 2024: the clue table
Each guess became a row of picture clues: gender, death year, occupation, a globe and the continent. A logo, a menu (About, Help, Stats) and user accounts were added.

<p>
<img src="img/b1.jpg" alt="Game screen with clue table" height="300"/>
<img src="img/b2.jpg" alt="End of a round" height="300"/>
</p>

### January 2025: cleaner code and a demo
The code was split into separate modules, and demo videos were added to the project page.

<p>
<img src="img/c1.jpg" alt="Several guesses in a row" height="260"/>
<img src="img/c2.jpg" alt="Reveal at the end of a round" height="260"/>
</p>

### The last website version
A daily challenge that is the same for everyone, a practice mode with difficulty levels, and globes drawn in the browser.

<img src="img/d1.jpg" alt="Last version of the website" height="300"/>

---

## Version 2: the app

### 15 November 2026: rebuilt from scratch
- A home screen built around "a spirit is waiting", a daily streak and three practice levels: *Familiar*, *Obscure*, *Forgotten*.
- Five clues, each shown with a **colour and a symbol** (✓ same, ≈ close, ✕ far) plus arrows that say which way to go, so the game never relies on colour alone.
- "What we know for sure": a panel that lists only facts the clues actually prove.
- A timeline of eras, a coin economy for hints, and a shareable result grid.

<p>
<img src="img/e1.jpg" alt="Home screen" width="200"/>
<img src="img/e2.jpg" alt="Empty board: five candles" width="200"/>
<img src="img/e3.jpg" alt="Board after two guesses" width="200"/>
<img src="img/e4.jpg" alt="Win screen" width="200"/>
</p>

### 19 November 2026 (v1.8): teaching by example
- An empty board now shows a worked example (guessing Mozart), so a new player understands the clues **before** the first guess.
- A summary bar with the spirit on top of the board, and a timeline that zooms into the range that matters.

<p>
<img src="img/f1.jpg" alt="Home screen in v1.8" width="200"/>
<img src="img/f3.jpg" alt="Board with zoomed timeline" width="200"/>
<img src="img/f4.jpg" alt="Win screen with the spirit" width="200"/>
</p>

### Today: ready for launch
- A new title screen ("Name the dead. One new person every day.") followed by a short how-to with an example before the first game.
- Every round ends with a fun fact and a link to read more on Wikipedia.
- The win screen explains exactly what you earned and why.

<p>
<img src="img/g0.jpg" alt="Title screen" width="200"/>
<img src="img/g1.jpg" alt="How to play, with an example" width="200"/>
<img src="img/g3.jpg" alt="Two guesses: Einstein and Churchill" width="200"/>
<img src="img/g4.jpg" alt="Found in three: Ronald Reagan" width="200"/>
</p>

---

## What I learned

- **A wrong guess must still teach something.** Every design change aimed to turn guessing into reasoning: directions instead of right/wrong, distances instead of yes/no, and a panel of proven facts.
- **Show, don't explain.** Players skip instructions, so the app teaches with a worked example on the empty board.
- **Never colour alone.** Each clue carries a symbol and a word as well, for colour-blind players and small screens.
- **Remove friction.** The website needed an account. The app needs nothing: open it and play.

**Stack (app):** React · TypeScript · Vite · Capacitor (Android) · Vitest · Python data pipeline from Wikidata<br/>
**Stack (website):** Python · Flask · SQLAlchemy · pandas · D3.js

<sub>App screenshots were taken in a simulated phone, playing the same daily puzzle in each version.</sub>

[← Back to all projects](../../README.md)
