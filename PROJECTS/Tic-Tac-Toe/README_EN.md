# C Programming — S1 Project: Tic-Tac-Toe

## 1. Project objective

Your objective is to develop a **complete and playable Tic-Tac-Toe game for one or two players**, in C, running in a terminal.

The goal is not to create the most complex program possible, but to design a functional game, write code that you understand and be able to explain your choices.

> [!IMPORTANT]
> **No need to ask an AI to do everything for you!** 
> Make the most of this first project to put your knowledge into practice, experiment and learn how to solve problems on your own.

![Demonstration of a complete game ending in a win](assets/01-partie-victoire.webp)

*(any colors, animations and scores shown are optional)*

The project must be completed **in pairs** and will involve an oral presentation at the end of the semester (see section 5).

## 2. Mandatory features

### 2.1. Main menu

When the program starts, display a main menu allowing the user to choose between:

- A two-player game (player versus player).
- A one-player game (player versus computer).
- Exiting the program.

Example:

```text
=============================
         TIC-TAC-TOE
=============================
1. Player versus player
2. Player versus computer
3. Exit

Your choice:
```

An **invalid choice** must result in an error message being displayed and allow the user to try again. At the end of each game, the program must return to the main menu without needing to be restarted.

### 2.2. Player initialization

At the beginning of each new game:

- Ask for the names of both players in **two-player mode**, or only the name of the human player (in **one-player mode**) (the computer can have a predefined name).
- Store the names in character arrays. Single-word names are sufficient.
- Assign a symbol to each player: `X` to player 1 and `O` to player 2 (or to the computer).
- Initialize an empty game board.
- **Randomly choose which player starts** each new game, regardless of the game mode.

If needed, review [strings in C](https://www.w3schools.com/c/c_strings.php) and the course chapter on random numbers.

<br>

### 2.3. Board representation and display

The board contains exactly **3 rows and 3 columns**, for a total of 9 cells.

You are free to choose a suitable representation using the concepts covered in class. For <ins>example</ins>:

| Possible representation | Principle |
| --- | --- |
| `char board[3][3]` | A 2D array containing characters. |
| `int board[9]` | A 1D array of 9 integers representing the cells. |

Choose the representation you are most comfortable with and be able to explain how you access a cell.

Each cell must allow you to distinguish three states: **empty**, occupied by `X`, or occupied by `O`. The values stored in memory do not have to be the same as the symbols displayed on the screen.

At the beginning of each game, all nine cells must be empty. Display the board before the first turn and after every valid move, including the final move of the game.

![Example of an empty board with coordinates](assets/00-grille-vide.png)

You are free to customize the display, provided that the board is readable and the positions are clearly indicated.

<br>

### 2.4. Game turns and coordinates

Players take turns placing their symbols. Clearly indicate the name and symbol of the player whose turn it is.

For a human player, ask for two coordinates:

- **X**: the column, between 1 and 3.
- **Y**: the row, between 1 and 3.

As a reminder, array indices in C start at **0**, unlike the coordinates requested from the user.

Switch to the other player only after a valid move and only if the game is not over.

<br>

### 2.5. Input validation

![Demonstration of invalid coordinates and an occupied cell](assets/02-coups-invalides.webp)

Before making any changes to the board, your program must check that the move is allowed.

- The coordinates entered must be integers between 1 and 3 inclusive.
- An already occupied cell cannot be selected, regardless of the symbol it contains.
- Out-of-bounds coordinates (`0`, `-1`, `4`...), letters and incorrect values (`2.5`, `2abc`...) must be rejected.

In the event of invalid input, display an error message and ask the same player to try again, without modifying the board.


### 2.6. Winning conditions

A player wins the game when they line up three of their symbols horizontally, vertically or diagonally.

Your program must automatically check all **8 possible winning combinations** after every valid move: 3 rows, 3 columns and 2 diagonals. This rule applies to both `X` and `O`.

![Examples of winning alignment directions](assets/05-alignements.png)

When a player wins, display the final board, announce the winner's name and immediately end the game.

### 2.7. Draw and new game

If all nine cells are occupied and neither player has won, the game ends in a **draw**.

Announce the draw, then return to the main menu, just as after a win.

![Demonstration of a game ending in a draw](assets/03-match-nul.webp)

<br>

### 2.8. Single-player mode: playing against the computer

The human player plays against an opponent controlled by your program. Develop this mode progressively, in two versions.

#### V1 — Random opponent

When it is the computer's turn, the **program must choose an empty cell <ins>randomly</ins>**.
There is no intelligence or logic involved: it just picks a cell at random!

#### V2 — Strategic opponent

Once V1 is functional, improve it: your computer must be able to make decisions based on the state of the board.

You do **not need** to develop an unbeatable algorithm or use `machine learning`.

Example of possible reasoning for a V2 AI:\
[**Making the Computer Player Strategic** (Beauty and Joy of Computing, UC Berkeley)](https://bjc.berkeley.edu/bjc-r/cur/programming/5-algorithms/6-tic-tac-toe/4-making-computer-player-strategic.html)

<br>

## 3. Grading criteria — 20 points

| Assessment criterion | Points |
| --- | ---: |
| Board: representation, initialization and display | 2 |
| Moves: coordinates, turn-taking, validation and protection of occupied cells | 4 |
| Rules: win and draw detection, end of game | 4 |
| Menu, names, new game and random selection of the starting player | 2 |
| Single-player mode V1: random opponent | 1 |
| Single-player mode V2: strategic opponent | 4 |
| Code quality: functions, readability and organization | 3 |
| **Total** | **20** |

The oral presentation will receive a **separate grade out of 20** (see section 5.3).

Developing a functional Tic-Tac-Toe game is the essential part of the project.\
An attractive interface or additional features do not replace the mandatory game mechanics. 

<br>

## 4. Creative bonus — up to +2 points

Once your Tic-Tac-Toe game is functional, let your creativity run wild and go further with a feature of your choice!

A few ideas:

- A more polished terminal interface, with `colors` or `animations`.
- A third, more advanced difficulty level (**V3** AI?).
- A scoreboard (wins, losses, draws) kept across games (file handling).
- A replay system allowing you to review previous moves one by one.
- A system for undoing the last move, with rules adapted to the game modes.
- A larger board or an original variation of Tic-Tac-Toe.
- A graphical interface using a library such as [raylib](https://www.raylib.com/) (advanced level, entirely optional).

<br>

... and much more: it is up to you to experiment and develop your skills!


Up to 2 points may be added to the base grade.

<br>

## 5. Working in pairs, GitHub and oral presentation

### 5.1. Forming groups

The project must be completed **in groups of two students**. Check that you are registered in the Excel file listing the groups. If this is not the case, contact me during class or get in touch with your class representative.


### 5.2. GitHub

Using **GitHub is strongly recommended** to collaborate, keep a history of your work and discover good practices for team development. You can create a shared repository and regularly save your changes to it.

This is an opportunity to take your first steps with GitHub!


### 5.3. End-of-semester oral presentation and expected deliverables

An oral presentation will be organized at the end of the semester and will receive a **separate grade out of 20**.

**Expected deliverables:**

- All source files (`.c` and, where applicable, `.h`) required to compile and run the project.
- A PowerPoint presentation (`.pptx`) for the day of the oral presentation.

**Oral presentation structure:**

1. **Game demonstration**: launch your program and briefly present its main features by running it.


2. **Technical presentation**: give an overview of your project and explain how its main components work (board display, input handling, menu...).


3. **Feedback on your experience**: present the difficulties you encountered, the solutions you found and how you divided and organized the work within your pair.


> [!IMPORTANT]
> Before submitting your project, check that your program compiles and runs correctly!
