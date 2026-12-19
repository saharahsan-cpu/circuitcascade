# circuitcascade
# 🎮 Circuit Cascade

**Circuit Cascade** is a C++-based puzzle game in which players connect electrical circuits by rotating and swapping wire tiles. The objective is to create a connected path from the power source (S) to a battery (B), complete circuits, earn points, and reach the target score before running out of moves.

## 📌 Project Overview

This project was developed as part of our C++ programming course. It demonstrates the use of fundamental and intermediate programming concepts through an interactive console-based game.

The game features an 8 × 8 grid containing different types of wire tiles. Players must use logical thinking and strategic moves to connect the source to the battery and complete each level.

## ✨ Features

- Interactive 8 × 8 game board.
- Three playable levels with increasing difficulty.
- Different wire types: Straight, Corner, T-junction, and Cross.
- Rotate tiles clockwise to change their connections.
- Swap neighbouring tiles to create circuit paths.
- Scoring system with stage multipliers and bonus points.
- Limited hints to assist players.
- Cascade system for consecutive circuit completions.
- High-score system with file handling in Phase 3.
- Player name validation and interactive menus.

## 🎯 Game Levels

| Level | Name | Moves | Target Score |
|---|---|---:|---:|
| 1 | First Spark | 25 | 400 |
| 2 | Twin Cells | 22 | 1000 |
| 3 | Power Grid | 20 | 1800 |

## 🎮 How to Play

The objective is to connect the **Source (S)** to a **Battery (B)** by arranging the wire tiles correctly.

### Tile Types

| Symbol | Description |
|---|---|
| I | Straight wire |
| L | Corner wire |
| T | T-junction |
| X | Cross wire |
| S | Source |
| B | Battery |

### Available Commands

| Command | Function |
|---|---|
| `R row col` | Rotate a tile clockwise |
| `S row col dir` | Swap a tile with its neighbour |
| `H` | Use a hint |
| `HELP` | Display game instructions |
| `Q` | Quit the current level |

**Swap directions:** U (Up), R (Right), D (Down), L (Left).

## 🛠️ Technologies and Concepts Used

- C++
- 2D Arrays
- Strings and Character Arrays
- Loops and Conditional Statements
- Functions and Modular Programming
- Random Number Generation
- File Handling (Phase 3)
- Input Validation

## ▶️ How to Run

1. Download or clone this repository.
2. Open the required `.cpp` file in Visual Studio.
3. Build the project.
4. Run the program.
5. Enter your player name and select a level from the main menu.

**Note:** Phase 2 and Phase 3 are separate programs and should be compiled and run independently.

## 💾 High Scores

Phase 3 includes a file-handling system that stores player scores in `highscores.txt`. This allows scores to remain available even after the game is closed and restarted.

## 👩‍💻 Developed By

- **Sahar Fatima**
- **Ayesha Moazzam**

## 📚 Project Purpose

Circuit Cascade was created to strengthen our understanding of C++ programming, problem-solving, logical thinking, and modular code development through the creation of an interactive puzzle game.

---

*Thank you for checking out Circuit Cascade!* ⚡
