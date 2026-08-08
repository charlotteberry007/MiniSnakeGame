# MiniSnake

MiniSnake is a retro-style Snake game inspired by classic arcade and platform games. It combines traditional Snake gameplay with colorful pixel-inspired graphics, collectible mushrooms, clouds, hills, and an arcade-style interface.

## Features

* Classic Snake gameplay
* Mushroom-style collectibles
* Score and high-score tracking
* Increasing game speed
* Keyboard controls
* On-screen controls
* Pause and resume functionality
* Play Again / restart functionality
* High score saved using browser localStorage
* Retro-inspired graphics
* Responsive layout

## Controls

| Action         | Control           |
| -------------- | ----------------- |
| Move Up        | Arrow Up / W      |
| Move Down      | Arrow Down / S    |
| Move Left      | Arrow Left / A    |
| Move Right     | Arrow Right / D   |
| Pause / Resume | Space             |
| Restart        | Play Again button |

## How to Play

1. Start the game.
2. Control the snake using the arrow keys, WASD, or the on-screen buttons.
3. Collect the mushroom items to increase your score.
4. Each collected item increases the length of the snake.
5. The game gradually becomes faster as the score increases.
6. Avoid hitting the boundaries of the game board.
7. Avoid colliding with the snake's own body.
8. Try to achieve the highest possible score.

## Technologies Used

* HTML5
* CSS3
* JavaScript
* HTML Canvas API
* Browser localStorage

## Project Structure

```text
MiniSnake/
│
├── minisnake_mario.html
└── README.md
```

The game is contained in a single HTML file, so no backend or database is required.

## How to Run

### Directly in a Browser

1. Download or clone the project.
2. Open `minisnake_mario.html`.
3. The game will automatically start in your browser.

### Using VS Code

1. Open the project folder in VS Code.
2. Open `minisnake_mario.html`.
3. Run the file using Live Server, or open it directly in a browser.

No additional dependencies or installations are required.

## Game Logic

The game uses a grid-based movement system.

```text
Game Board
--------------------------------
|                              |
|          Mushroom            |
|                              |
|       Snake Snake Snake      |
|                              |
|                              |
--------------------------------
```

When the snake collects a mushroom:

```text
Snake reaches collectible
          |
          v
      Score + 1
          |
          v
     Snake grows
          |
          v
     Speed increases
```

The game ends when the snake:

* Hits the game-board boundary
* Collides with its own body

## High Score System

The highest score is stored using the browser's `localStorage`.

This allows the player's best score to remain saved even after refreshing or reopening the game in the same browser.

## Design

MiniSnake uses a retro arcade visual style inspired by classic platform games.

The visual design includes:

* Blue sky background
* Clouds
* Green hills
* Mushroom collectibles
* Pixel-inspired snake graphics
* Bright arcade-style colors
* Score and high-score indicators
* Retro game buttons

The design takes inspiration from classic platform-game aesthetics while using original graphics.

## Future Improvements

Possible future additions include:

* Coins and bonus points
* Power-ups
* Multiple lives
* Multiple levels
* Obstacles
* Enemy characters
* Sound effects
* Background music
* Global leaderboard
* Unlockable snake skins
* Additional visual themes
* Improved mobile controls
* Animated start screen
* Level progression
* Difficulty selection

## License

This project is created for educational and personal use.

The game is inspired by classic platform-game aesthetics and does not use official Nintendo or Mario assets.
