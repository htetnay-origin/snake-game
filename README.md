# Snake Game

A classic Snake game written in Python with the built-in `turtle` graphics module.

Steer the snake around a black 600 × 600 window and eat the blue food. Each piece of food makes the snake one segment longer and adds 1 to your score. The game ends when the snake hits a wall or runs into its own body.

## How to run

You need Python 3 with `tkinter`, which `turtle` uses to draw the window. The installers from [python.org](https://www.python.org/downloads/) include it. There are no other packages to install.

From the project folder:

```bash
python3 main.py
```

Or, using the project's virtual environment:

```bash
.venv/bin/python main.py
```

In PyCharm, open `main.py` and click **Run**. Make sure you run `main.py`; the other files only define classes and open nothing.

### Controls

| Key | Action |
|---|---|
| ↑ Up | Move up |
| ↓ Down | Move down |
| ← Left | Move left |
| → Right | Move right |

The snake can't turn straight back on itself (for example, from right to left). When the game is over, click the window to close it.

## Project structure

```
snake-game/
├── main.py         # Sets up the window and runs the game loop
├── snake.py        # Snake class: body segments, movement, turning, growing
├── food.py         # Food class: the blue dot that jumps to a random spot
└── scoreboard.py   # Scoreboard class: shows the score and "Game Over"
```

## How the code works

### `main.py`: the game loop

1. **Window setup.** `Screen()` creates the window, `setup()` makes it 600 × 600, and `tracer(0)` turns off automatic drawing. The game then redraws once per frame with `screen.update()`, which keeps the movement smooth.
2. **Game objects.** It creates one `Snake`, one `Food` and one `Scoreboard`.
3. **Keyboard.** `screen.listen()` starts listening for key presses, and `screen.onkey(...)` links each arrow key to a turning method on the snake.
4. **The loop.** While `game_is_on` is `True`, every 0.1 seconds it:
   - redraws the screen and moves the snake one step;
   - checks for **food**: if the head is within 15 pixels of the food, the food moves somewhere new, the snake grows and the score goes up;
   - checks for a **wall**: if the head goes past ±280 on either axis, the game ends;
   - checks the **body**: if the head is within 10 pixels of any other segment, the game ends.
5. `screen.exitonclick()` keeps the window open until you click it.

### `snake.py`: the `Snake` class

- The snake is a list of square `Turtle` objects called `segments`. The first one, `segments[0]`, is the **head**.
- `create_sneak()` builds the starting 3-segment snake at `(0, 0)`, `(-20, 0)` and `(-40, 0)`.
- `move()` works from the tail forwards. Each segment jumps to the position of the segment in front of it, then the head moves forward 20 pixels (`MOVE_DISTANCE`). This makes the body follow the head's path.
- `up()`, `down()`, `left()` and `right()` change the head's direction (headings 90, 270, 180 and 0 degrees). Each one ignores a turn that would reverse the snake into itself.
- `add_segment(position)` creates one new white square at `position` and adds it to the end of the list.
- `extend()` adds a segment at the current tail position. It separates from the old tail on the next move.

### `food.py`: the `Food` class

- `Food` is a small blue circle (half the normal turtle size) that inherits from `Turtle`.
- `refresh()` moves it to a random spot between -180 and 180 on both axes, so it always appears well inside the walls.

### `scoreboard.py`: the `Scoreboard` class

- `Scoreboard` is a hidden `Turtle` that only writes text, in white at the top of the window.
- `update_scoreboard()` writes `Score: <number>`.
- `increase_score()` adds 1, then calls `clear()` to erase the old text before writing the new score. Without `clear()`, the numbers would pile on top of each other.
- `game_over()` writes **Game Over** in the centre of the screen.

## Ideas to extend it

- Save a high score to a file so it survives between games.
- Speed the snake up as the score grows (shorten the `time.sleep(0.1)` delay).
- Restart with a key press instead of closing the window.
