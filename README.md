<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Runner Duck</title>
<style>
  body {
    background: linear-gradient(to bottom, #87ceeb, #1e90ff);
    color: #222;
    font-family: 'Courier New', Courier, monospace;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
  }
  header {
    background-color: #004080;
    width: 100%;
    padding: 15px 0;
    color: white;
    text-align: center;
    font-size: 2em;
    font-weight: bold;
    box-shadow: 0 2px 5px rgba(0,0,0,0.3);
  }
  main {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 30px 0;
  }
  canvas {
    background-color: #222;
    border: 3px solid #004080;
    border-radius: 8px;
    image-rendering: pixelated;
  }
  #instructions {
    color: #004080;
    margin-top: 10px;
    font-size: 1.1em;
  }
  #message {
    margin-top: 15px;
    font-size: 1.3em;
    color: #b22222;
    font-weight: bold;
  }
  footer {
    background-color: #004080;
    width: 100%;
    padding: 10px 0;
    color: white;
    text-align: center;
    font-size: 0.9em;
  }
</style>
</head>
<body>
<header>Runner Duck</header>
<main>
  <canvas id="gameCanvas" width="500" height="100"></canvas>
  <div id="instructions">
    Press <strong>Space</strong> to jump, Mother Duck follows automatically.<br />
    Avoid the obstacles (#). Press <strong>Q</strong> to quit the game.
  </div>
  <div id="message"></div>
</main>
<footer>© 2025 Runner Duck Game</footer>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

const WIDTH = 50;
const HEIGHT = 10;
const CELL_SIZE = 10;

const DUCK = 'D';
const MOTHER_DUCK = 'M';
const OBSTACLE = '#';
const EMPTY_SPACE = ' ';

let screen = [];
let gameOver = false;

const duck = { x: 5, y: HEIGHT - 2, is_jumping: false, jump_height: 0 };
const mother_duck = { x: 3, y: HEIGHT - 2, is_jumping: false, jump_height: 0 };

function initGame() {
  screen = [];
  for (let i = 0; i < HEIGHT; i++) {
    screen[i] = [];
    for (let j = 0; j < WIDTH; j++) {
      screen[i][j] = EMPTY_SPACE;
    }
  }
  duck.x = 5;
  duck.y = HEIGHT - 2;
  duck.is_jumping = false;
  duck.jump_height = 0;
  mother_duck.x = 3;
  mother_duck.y = HEIGHT - 2;
  mother_duck.is_jumping = false;
  mother_duck.jump_height = 0;
  gameOver = false;
  document.getElementById('message').textContent = '';
}

function drawScreen() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  for (let i = 0; i < HEIGHT; i++) {
    for (let j = 0; j < WIDTH; j++) {
      let char = screen[i][j];
      if (char !== EMPTY_SPACE) {
        let color;
        switch(char) {
          case DUCK: color = 'yellow'; break;
          case MOTHER_DUCK: color = 'orange'; break;
          case OBSTACLE: color = 'red'; break;
          default: color = 'white';
        }
        ctx.fillStyle = color;
        ctx.fillText(char, j * CELL_SIZE, (i + 1) * CELL_SIZE);
      }
    }
  }
}

function updatePositions() {
  // Clear screen except obstacles
  for (let i = 0; i < HEIGHT; i++) {
    for (let j = 0; j < WIDTH; j++) {
      if (screen[i][j] !== OBSTACLE) screen[i][j] = EMPTY_SPACE;
    }
  }

  // Update ducks jump state
  if (duck.is_jumping) {
    duck.y = HEIGHT - 2 - duck.jump_height;
    duck.jump_height++;
    if (duck.jump_height > 3) {
      duck.is_jumping = false;
      duck.jump_height = 0;
      duck.y = HEIGHT - 2;
    }
  }
  if (mother_duck.is_jumping) {
    mother_duck.y = HEIGHT - 2 - mother_duck.jump_height;
    mother_duck.jump_height++;
    if (mother_duck.jump_height > 3) {
      mother_duck.is_jumping = false;
      mother_duck.jump_height = 0;
      mother_duck.y = HEIGHT - 2;
    }
  }

  // Draw ducks
  screen[duck.y][duck.x] = DUCK;
  screen[mother_duck.y][mother_duck.x] = MOTHER_DUCK;

  // Move obstacles left by 1 unit and add new ones randomly
  for (let i = 0; i < HEIGHT; i++) {
    for (let j = 1; j < WIDTH; j++) {
      if (screen[i][j] === OBSTACLE) {
        screen[i][j] = EMPTY_SPACE;
        if(j - 1 >= 0) screen[i][j - 1] = OBSTACLE;
      }
    }
  }

  // Add new obstacle randomly on the rightmost column at ground level
  if (Math.random() < 0.3) {
    screen[HEIGHT - 2][WIDTH - 1] = OBSTACLE;
  }
}

function checkCollision() {
  return screen[duck.y][duck.x] === OBSTACLE;
}

function motherDuckFollow() {
  if (duck.is_jumping && !mother_duck.is_jumping) {
    mother_duck.is_jumping = true;
    mother_duck.jump_height = 0;
  }
}

document.addEventListener('keydown', (event) => {
  if (gameOver) return;
  if (event.code === 'Space') {
    if (!duck.is_jumping) {
      duck.is_jumping = true;
      duck.jump_height = 0;
    }
    motherDuckFollow();
  }
  if (event.key.toLowerCase() === 'q') {
    gameOver = true;
    document.getElementById('message').textContent = 'Game quit.';
  }
});

function gameLoop() {
  if (gameOver) return;
  updatePositions();
  if (checkCollision()) {
    document.getElementById('message').textContent = 'Game Over! Duck hit an obstacle.';
    gameOver = true;
  }
  drawScreen();
}

initGame();
ctx.font = '10px monospace';

setInterval(gameLoop, 150);
</script>
</body>
</html>
