# Human vs Chess AI

An AI-powered Chess game built with Python and Tkinter, featuring three difficulty levels with different AI strategies. Developed as a semester project exploring artificial intelligence techniques in game playing.

## Features

- **Graphical User Interface** built with Tkinter featuring a responsive chess board with Unicode piece rendering, move logging, and real-time AI performance metrics
- **Three AI Difficulty Levels:**
  - **Easy:** Random move selection — picks a valid move at random
  - **Medium:** Genetic Algorithm — uses a population-based evolutionary approach with tournament selection and mutation to find strong moves
  - **Hard:** Minimax with Alpha-Beta Pruning — searches the game tree to depth 3 with alpha-beta pruning for optimal move selection
- **Full Chess Rules:**
  - All standard piece movements (King, Queen, Rook, Bishop, Knight, Pawn)
  - Castling (kingside and queenside)
  - En passant capture
  - Pawn promotion with interactive piece selection dialog
  - Check, checkmate, and stalemate detection
- **AI Performance Tracking:** displays average move time, average nodes evaluated, and total AI moves
- **Responsive Design:** window resizing adapts the board, pieces, and UI elements dynamically
- **Game Event Logging:** text panel logs all moves, captures, checks, and game events in algebraic notation

## Tech Stack

- **Language:** Python 3
- **GUI Framework:** Tkinter (standard library)
- **AI Algorithms:** Minimax with Alpha-Beta Pruning, Genetic Algorithm
- **Design Pattern:** Abstract Base Classes (ABC) for piece and player hierarchies

## Project Structure

```
AI-Semester-Project-main/
├── chess_game.ipynb          # Jupyter Notebook containing full game source
├── README.md                 # Project documentation
├── AI PROJECT REPORT.docx    # Comprehensive project report
└── 221414_221357_221390_ProjectProposal.docx  # Initial project proposal
```

## Installation

1. Ensure Python 3.13+ is installed
2. Clone the repository:
   ```bash
   git clone https://github.com/baymx04-ux/AI-Chess-Game.git
   cd AI-Chess-Game
   ```
3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook chess_game.ipynb
   ```
   Or extract the Python code and run directly:
   ```bash
   python chess_game.py
   ```

No external dependencies are required — the project uses only Python's standard library (`tkinter`, `abc`, `copy`, `random`, `math`, `re`, `time`).

## How to Play

1. Launch the game — the main menu appears with **Play Game** and **Quit** buttons
2. Select a difficulty level: **Easy**, **Medium**, or **Hard**
3. Play as White against the AI (Black)
4. Click a piece to select it (valid moves are highlighted with green dots)
5. Click a highlighted square to make your move
6. The AI automatically responds after a short delay
7. Game ends on checkmate or stalemate

## AI Implementation Details

### Easy Mode (Random)
Simply picks a random legal move from all available moves. Fast but weak — good for beginners learning chess.

### Medium Mode (Genetic Algorithm)
- Population of 20 random moves per generation
- 5 generations of evolution
- Tournament selection (picks best from groups of 4)
- 10% mutation rate per generation
- Fitness evaluated using an enhanced board evaluation function

### Hard Mode (Minimax + Alpha-Beta Pruning)
- Search depth: 3 plies
- Alpha-beta pruning for efficiency (prunes irrelevant branches)
- Enhanced evaluation function considering:
  - Material score (piece values)
  - King safety (center penalty, castling rights, shelter)
  - Center control
  - Mobility (number of legal moves per piece)
  - Pawn structure (doubled pawns, isolated pawns)

## Group Members

| Name | Roll No. |
|------|----------|
| Kanwwar Junaid Islam | 221414 |
| Muhammad Haris Akhtar | 221357 |
| Muhammad Jasim Ibrahim Malik | 221390 |
