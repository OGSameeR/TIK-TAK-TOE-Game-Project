# 🎮 Tic Tac Toe - C++ Console Game

## 📖 Description
A console-based Tic Tac Toe mini-game built in C++. This project was developed to demonstrate a strong understanding of core programming concepts, including multidimensional arrays, control flow (loops), and conditional logic. 

## ✨ Features
* **Dynamic Board Rendering:** The game board updates and displays dynamically after every valid move.
* **Input Validation:** Prevents players from choosing already occupied spots or entering invalid numbers.
* **Win/Draw Detection:** Automatically detects horizontal, vertical, and diagonal win conditions, as well as tie games.
* **Replayability:** Includes a prompt to easily restart the game without exiting the console.

## 🧠 Core Concepts & Theory
This project implements several fundamental programming principles:

* **Multidimensional Arrays:** The game board is built using a 2D array (`char board[3][3]`). This structure maps perfectly to a 3x3 grid, allowing for easy updates and win-condition checks via row and column indexing.
* **Loops:**
  * **`do-while` loop:** Wraps the entire application to power the "Play Again" functionality.
  * **`while` loop:** Powers the active game state, continuously asking for moves until a `gameOver` flag is triggered.
  * **`for` loops:** Used extensively to initialize the board, draw the grid layout, and iterate through rows/columns to check for wins or draws.
* **Conditional Logic:** `if`, `else if`, and `else` statements are used to validate player input (ensuring the choice is between 1-9), prevent overwriting taken spots, and determine the end-game state.

## 🕹️ How to Play
1. The game is played on a 3x3 grid.
2. Player 1 is `X` and Player 2 is `O`.
3. Players take turns entering a number from `1` to `9` corresponding to the grid squares.
4. The first player to get 3 of their marks in a row (up, down, across, or diagonally) is the winner.
5. If all 9 squares are full and no player has 3 marks in a row, the game ends in a draw.

## 💻 How to Run Locally

**Prerequisites:**
You will need a C++ compiler (like GCC) installed on your system.

**Steps:**
1. Clone the repository or download the `main.cpp` file.
2. Open your terminal or command prompt.
3. Navigate to the directory where the file is saved.
4. Compile the code using the following command:
   ```bash
   g++ main.cpp -o tictactoe
