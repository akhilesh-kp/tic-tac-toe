# 🎮 Tic Tac Toe Game – Python Project

## 📌 Project Overview

Tic Tac Toe is a classic two-player strategy game developed using Python. In this project, I created a game where a human player competes against the computer.

The human player is assigned **X**, while the computer automatically plays as **O**. Both players take turns selecting positions on a 3×3 game board. The main objective is to get three matching symbols in a horizontal, vertical, or diagonal direction.

The game automatically checks each move to identify the winner. If all nine positions are filled without any player achieving a winning combination, the game declares a draw.

This project was developed to improve my Python programming skills and understand how programming concepts can be used to create interactive games.

## ✨ Key Features

- **Human vs Computer:** Allows the user to play against an automatically controlled computer opponent.
- **Automatic Computer Moves:** The computer selects an available position automatically using Python logic.
- **Interactive Game Board:** Displays a 3×3 grid where players can select their positions.
- **Winner Detection:** Checks all possible winning combinations after each move.
- **Draw Detection:** Identifies when the board is full and neither player has won.
- **Turn-Based Gameplay:** The human and computer take turns until the game finishes.
- **Simple Interface:** Easy-to-understand gameplay suitable for beginners.

## 🛠️ Technologies and Concepts Used

This project was developed using Python and its basic programming features.

### 1. Python
Python is the main programming language used to develop the game and implement its functionality.

### 2. Lists
Lists are used to store the positions and symbols on the 3×3 game board.

### 3. Conditional Statements
`if`, `elif`, and `else` statements are used to check player moves, identify winning conditions, and determine the game result.

### 4. Loops
Loops are used to repeat the gameplay, display the board, and allow players to continue making moves.

### 5. Functions
Functions are used to organize the program into smaller sections, making the code easier to understand and maintain.

### 6. Random Module
Python's `random` module is used to allow the computer to select an available position automatically.

## 🎯 Game Rules and Instructions

1. The game is played on a 3×3 grid.
2. The human player always plays with the symbol **X**.
3. The computer plays with the symbol **O**.
4. The human player selects an available position.
5. After the human player's move, the computer automatically selects its position.
6. Players cannot select positions that are already occupied.
7. The first player to get three matching symbols in a row, column, or diagonal wins.
8. If all nine positions are occupied without a winner, the game ends in a draw.

## 🏆 Winning Conditions

There are eight possible winning combinations:

- Three horizontal combinations.
- Three vertical combinations.
- Two diagonal combinations.

The program checks these combinations after every move to determine whether the human player or computer has won.

## 💻 Installation and Execution

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

### Step 2: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 3: Open the Project Folder

```bash
cd tic-tac-toe
```

### Step 4: Run the Python Program

```bash
python tic_tac_toe.py
```

No additional Python libraries are required if the project uses only Python's built-in modules.

## 📂 Project Structure

```text
Tic-Tac-Toe/
│
├── tic_tac_toe.py
│
└── README.md
```

## 📖 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Python programming fundamentals.
- Working with lists and managing game data.
- Implementing conditional statements and loops.
- Creating and calling functions.
- Using Python's Random module.
- Developing computer-generated moves.
- Applying logical thinking and problem-solving skills.
- Understanding how to build
