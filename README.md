# Box Game (Jwèt Bwat)

A simple dots-and-boxes game that runs in your web browser. Two people can play on the same computer, or one person can play against the robot. You can play in Haitian Creole, English or French.

## How to start

1. Open `index.html` in a web browser (double-click the file).
2. Pick a language at the top: **Kreyòl**, **English** or **Français**. The game remembers your choice.
3. Choose a mode:
   - **2 players**: two people take turns on the same computer.
   - **Vs. robot**: you play against the computer.
4. Enter each player's name and pick a color for each one.
5. Click **Start game**.

You don't need to install anything or connect to the internet.

## The board

The board is a grid of **8 × 8 dots**, which makes **7 × 7 = 49 boxes**.

## Rules

1. Players take turns. Player 1 always goes first.
2. On your turn, click between two dots that are next to each other, horizontally or vertically, to draw a line. You can't draw on a line that is already there.
3. Each line takes the color of the player who drew it.
4. If your line closes the fourth side of a box:
   - the box fills with your color,
   - the **first letter of your name** appears in it,
   - you get **1 point**,
   - and you **play again**.

   A single line can close two boxes at once, which gives you 2 points.
5. If your line doesn't close a box, it's the other player's turn.
6. The **first player to make 20 boxes wins**.

## Playing against the robot

The robot plays after a short pause. Its line blinks for a moment so you can see where it played. Its strategy is:

1. If it can close a box, it closes it and plays again.
2. If not, it draws a line that doesn't leave a box with 3 sides for you to close.
3. If no safe line is left, it picks the line that gives you the fewest boxes.

## Buttons

| Button | What it does |
|---|---|
| **Restart** | Starts a new game with the same players. |
| **Change players** | Goes back to the start screen to change names, colors or mode. |
| **Quit game** | Asks you to confirm, then shows the final score. The game tries to close the page. Most browsers don't allow that, so you may need to close the tab yourself. |

## Changing the settings

Near the top of the script in `index.html`:

- `N`: the number of boxes per side (default `7`).
- `WIN`: the number of boxes needed to win (default `20`). Keep it at no more than half of `N × N`, rounded up, so one player is always sure to reach it. With `N = 7` (49 boxes), any value up to 25 works.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file).
- `README.md`: this file.
