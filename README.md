# Snake--Game
SnakeMania is a browser-based Snake game featuring smooth grid movement, sound effects, and keyboard controls. Built as a vanilla JS project to understand game loops, DOM manipulation, and collision detection from scratch.
# SnakeMania

> A classic Snake game built with pure HTML, CSS, and JavaScript — no libraries, no frameworks, no build tools.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

Demo

Use the arrow keys to control the snake. Eat the yellow food to grow. Don't hit the walls or yourself!

---

Features

- Smooth snake movement using `requestAnimationFrame` game loop
- Collision detection — walls and self-collision
- Food spawns randomly on the board
- Sound effects: eating food, moving, game over, background music
- Responsive board using CSS Grid (18×18)
- Custom background image

---

Project Structure

```
snakemania/
├── index.html          # Game markup
├── bg.jpg              # Background image
├── css/
│   └── style.css       # Board layout and snake styles
├── js/
│   └── index.js        # Game engine, logic, and input handling
└── sounds/
    ├── food.wav         # Sound when food is eaten
    ├── move.wav         # Sound on each move
    ├── gameover.wav     # Sound on game over
    └── music.wav        # Background music
```

---

Getting Started

No setup required. Just clone and open in a browser.

```bash
git clone https://github.com/yourusername/snakemania.git
cd snakemania
```

Then open `index.html` in your browser:

```bash
# On Mac
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

---

Controls

| Key | Action |
|-----|--------|
| Any key | Start the game |
| `↑` Arrow Up | Move up |
| `↓` Arrow Down | Move down |
| `←` Arrow Left | Move left |
| `→` Arrow Right | Move right |

---

Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Game structure and DOM |
| CSS Grid | 18×18 game board layout |
| Vanilla JavaScript | Game loop, snake logic, input handling |
| Web Audio API | Sound effects via `new Audio()` |



How It Works

The game loop runs using `window.requestAnimationFrame`. Speed is controlled by checking the elapsed time between frames — the snake only moves when `1/speed` seconds have passed.

The board is an 18×18 CSS Grid. The snake and food are rendered as `<div>` elements positioned using `grid-row-start` and `grid-column-start`.

On each frame:
1. Collision is checked (wall + self)
2. Food collision is checked — if eaten, snake grows
3. Snake array is updated based on direction
4. Board is re-rendered



Known Bugs / Improvements Needed

Wall collision logic has a precedence bug — needs parentheses fix
Score is not displayed on screen
Snake reset on game over uses incorrect syntax (`snakeArr[{...}]` instead of `snakeArr = [{...}]`)
No reverse-direction prevention (snake can go back into itself)
Mobile / touch support not yet implemented

---

Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m "Add your feature"`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request



## 👤 Author

Made with ❤️ by **[Your Name](https://github.com/yourusername)**
