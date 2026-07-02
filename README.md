# Rock Paper Scissors Game in C

A simple **Rock Paper Scissors** game written in the C programming language. The player competes against the computer, which randomly chooses its move. The game continues until the player decides to quit.

## Features

- Play against the computer.
- Random computer moves using `rand()`.
- Keeps track of:
  - Player's score
  - Computer's score
  - Number of ties
- Input validation to prevent invalid choices.
- Displays the final scoreboard when the game ends.

## How the Game Works

1. Choose one of the following options:
   - `0` → Stone
   - `1` → Scissor
   - `2` → Paper
   - `-1` → Quit the game
2. The computer randomly selects its move.
3. The winner of the round is decided using the standard Rock Paper Scissors rules:
   - Stone beats Scissor
   - Scissor beats Paper
   - Paper beats Stone
4. Scores are updated after each round.
5. When you enter `-1`, the game ends and the final scoreboard is displayed.

## Example Output

```text
Input 0 for Stone
Input 1 for Scissor
Input 2 for Paper
Input -1 to Quit
Choose: 0

Player chose: Stone
Computer chose: Scissor
Player Won!

Input 0 for Stone
Input 1 for Scissor
Input 2 for Paper
Input -1 to Quit
Choose: -1

Game Over!

Final Scorecard
Player score: 1
Computer score: 0
Tie: 0
```

## Concepts Used

- Variables
- Arrays of strings
- `while` loop
- `if-else` statements
- Random number generation (`rand()` and `srand()`)
- User input using `scanf()`
- Basic game logic

## How to Compile and Run

### Using GCC

Compile the program:

```bash
gcc rock_paper_scissors.c -o game
```

Run the executable:

```bash
./game
```

**On Windows:**

```bash
game.exe
```

## Requirements

- GCC or any C compiler
- Standard C libraries:
  - `stdio.h`
  - `stdlib.h`
  - `time.h`

## Future Improvements

- Play multiple rounds (Best of 3, 5, or 7)
- Add colored terminal output
- Display the winner after every round
- Save high scores to a file
- Add ASCII art for Stone, Paper, and Scissor
- Improve the user interface

## Author

Made by **Ayush Ojha** as a beginner C programming project.
