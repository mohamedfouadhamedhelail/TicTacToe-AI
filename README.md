# Tic Tac Toe AI
## Project Documentation

### 1. Project Overview

Tic Tac Toe AI is an interactive game developed using Python. It allows a human player to compete against an Artificial Intelligence (AI) opponent.

The project implements three different AI algorithms to make decisions and choose the best possible moves:

- Minimax Algorithm
- Alpha-Beta Pruning
- Heuristic-Based Algorithm

The main purpose of this project is to understand how different AI algorithms work, compare their performance, and demonstrate how Artificial Intelligence can be applied to a simple game.

### 2. Project Objectives

The main objectives are:

- Implement an interactive Tic Tac Toe game using Python.
- Develop an AI opponent that can make intelligent decisions.
- Implement and compare three AI algorithms.
- Understand how Minimax and Alpha-Beta Pruning work.
- Measure algorithm performance using execution time and explored nodes.
- Provide a simple and user-friendly graphical interface.

### 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development and execution environment |
| IPyWidgets | Creating the interactive game interface |
| Random | Selecting random moves in the Heuristic algorithm |
| Time | Measuring algorithm execution time |

### 4. Game Rules and Logic

The game is played on a 3×3 board.

- The human player uses **X**.
- The AI player uses **O**.
- Players take turns selecting empty cells.
- The first player to complete three symbols in a row, column, or diagonal wins.
- If all cells are filled and nobody wins, the game ends in a draw.

The game logic includes three main functions:

**available_moves()**

Returns all currently empty positions on the board.

**check_winner()**

Checks whether a player has completed a winning combination.

**is_draw()**

Checks whether the board is full and there is no winner.

### 5. AI Algorithms

#### 5.1 Minimax Algorithm

Minimax is a decision-making algorithm used in two-player games.

It explores possible future moves and chooses the move that provides the best outcome for the AI, assuming the human player also plays optimally.

The algorithm works using two roles:

- **Maximizing Player:** The AI tries to get the highest possible score.
- **Minimizing Player:** The human player tries to get the lowest possible score for the AI.

The scoring system is:

| Game Result | Score |
|---|---:|
| AI Wins | +10 |
| Human Wins | -10 |
| Draw | 0 |

The algorithm also considers the game depth to prefer faster wins and delay possible losses.

**Advantages:**
- Examines all possible game outcomes.
- Makes optimal decisions when implemented correctly.
- Cannot lose against a perfectly implemented opponent in Tic Tac Toe; it can win or draw.

#### 5.2 Alpha-Beta Pruning

Alpha-Beta Pruning is an optimization technique for the Minimax algorithm.

It reduces the number of game states that need to be explored by eliminating branches that cannot affect the final decision.

It uses two values:

- **Alpha:** The best value found so far for the maximizing player.
- **Beta:** The best value found so far for the minimizing player.

When Beta becomes less than or equal to Alpha, the algorithm stops exploring that branch.

**Advantages:**
- Produces the same optimal decision as Minimax.
- Explores fewer nodes in many situations.
- Improves search efficiency.

#### 5.3 Heuristic-Based Algorithm

The Heuristic algorithm uses predefined rules and priorities instead of exploring every possible future game state.

Its decision-making priorities are:

1. Win immediately if possible.
2. Block the human player if they can win on their next move.
3. Choose the center cell.
4. Choose an available corner.
5. Choose an available side.

**Advantages:**
- Simple and easy to understand.
- Requires less computation.
- Makes decisions quickly.

**Limitations:**
- Does not explore all possible future moves.
- May miss strategic opportunities such as creating or preventing forks.
- Can lose against a skilled human player.

### 6. Graphical User Interface

The project uses IPyWidgets to provide an interactive interface inside Google Colab.

The interface includes:

- A 3×3 game board.
- Red color for the human player's X.
- Blue color for the AI player's O.
- An algorithm selection menu.
- A game status message.
- Performance statistics.
- A Restart Game button.

The user can select an AI algorithm and start playing immediately.

### 7. Performance Evaluation

The project measures AI performance using two main metrics.

**Execution Time**

Measures how long the algorithm takes to select its next move, in seconds.

**Nodes Explored**

Represents the number of game states examined during the decision-making process.

These metrics help compare the algorithms in terms of computational efficiency.

| Algorithm | Decision Method | Expected Performance |
|---|---|---|
| Minimax | Explores all possible game states | Optimal but explores more nodes |
| Alpha-Beta | Uses pruning to reduce exploration | Optimal with fewer nodes in many cases |
| Heuristic | Uses predefined rules | Fast but not always optimal |

*Actual execution time and explored nodes depend on the current board state.*

### 8. Project Structure

The project is divided into four main sections (Cells) to make the code organized and easier to understand.

**Cell 1 – Imports & Setup**
- Imports required libraries.
- Initializes the game board.
- Defines player symbols and game variables.

**Cell 2 – Game Logic**
- Defines available moves.
- Checks winning conditions.
- Detects draw situations.

**Cell 3 – AI Algorithms**
- Implements Minimax.
- Implements Alpha-Beta Pruning.
- Implements the Heuristic algorithm.

**Cell 4 – Interface & Integration**
- Creates the graphical interface.
- Connects the game board with the AI algorithms.
- Handles player moves and AI responses.
- Displays results and performance statistics.
- Implements the restart functionality.

### 9. How to Run the Project

1. Open Google Colab.
2. Create a new Python notebook.
3. Copy the project code into four separate cells.
4. Execute the cells in order, starting with Cell 1.
5. Wait for the game interface to appear.
6. Select the desired AI algorithm.
7. Start playing against the AI.

### 10. Future Improvements

The project can be extended with additional features, such as:

- Adding a difficulty selection system.
- Improving the Heuristic algorithm using strategic rules.
- Adding score tracking across multiple games.
- Displaying a performance comparison between algorithms.
- Adding more advanced AI techniques.
- Improving the graphical interface.

### 11. Conclusion

The Tic Tac Toe AI project demonstrates how Artificial Intelligence algorithms can be used to solve decision-making problems in games.

By implementing Minimax, Alpha-Beta Pruning, and a Heuristic-Based approach, the project provides a practical comparison between optimal search algorithms and rule-based decision-making.

It also demonstrates the importance of evaluating AI algorithms not only by their decisions but also by their computational efficiency.

**The project provides a practical introduction to game-playing AI, search algorithms, and performance evaluation.**
