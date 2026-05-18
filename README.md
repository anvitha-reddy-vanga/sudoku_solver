# sudoku_solver
this is a platform which solves 9*9 sudoku puzzles within fraction of seconds
"""
9x9 Sudoku Solver using Backtracking Algorithm
================================================
The solver works by:
1. Finding an empty cell
2. Trying digits 1-9 in that cell
3. Checking if the digit is valid (no conflicts in row, column, or 3x3 box)
4. If valid, placing the digit and recursing to the next empty cell
5. If no digit works, backtracking to the previous cell and trying the next digit
"""


def print_board(board):
    """
    Prints the Sudoku board in a readable 9x9 grid format,
    with dividers separating the 3x3 boxes.
    """
    for row in range(9):
        if row % 3 == 0 and row != 0:
            print("- - - - - - - - - - -")  # Horizontal divider between 3x3 boxes

        for col in range(9):
            if col % 3 == 0 and col != 0:
                print("| ", end="")  # Vertical divider between 3x3 boxes

            if col == 8:
                print(board[row][col])       # End of row: print value + newline
            else:
                print(str(board[row][col]) + " ", end="")  # Print value + space


def find_empty(board):
    """
    Scans the board left-to-right, top-to-bottom for the first empty cell.
    Empty cells are represented by 0.

    Returns:
        (row, col) tuple of the empty cell, or None if the board is complete.
    """
    for row in range(9):
        for col in range(9):
            if board[row][col] == 0:
                return (row, col)
    return None  # No empty cell found — board is solved!


def is_valid(board, num, pos):
    """
    Checks whether placing `num` at position `pos` (row, col) is valid
    according to Sudoku rules:
      1. The number must not already exist in the same row.
      2. The number must not already exist in the same column.
      3. The number must not already exist in the same 3x3 box.

    Args:
        board: The current 9x9 board state (list of lists)
        num:   The digit (1-9) we want to place
        pos:   (row, col) tuple of the target cell

    Returns:
        True if placement is valid, False otherwise.
    """
    row, col = pos

    # --- Rule 1: Check the entire row ---
    if num in board[row]:
        return False

    # --- Rule 2: Check the entire column ---
    if num in [board[r][col] for r in range(9)]:
        return False

    # --- Rule 3: Check the 3x3 box ---
    # Find the top-left corner of the box this cell belongs to
    box_row = (row // 3) * 3  # e.g., row 5 → box starts at row 3
    box_col = (col // 3) * 3  # e.g., col 7 → box starts at col 6

    for r in range(box_row, box_row + 3):
        for c in range(box_col, box_col + 3):
            if board[r][c] == num:
                return False

    return True  # All three rules passed — placement is valid


def solve(board):
    """
    Solves the Sudoku board in-place using recursive backtracking.

    Algorithm:
        1. Find the next empty cell. If none, the board is solved → return True.
        2. Try placing digits 1 through 9 in that cell.
        3. For each digit, check if it's valid using is_valid().
        4. If valid, place the digit and recurse.
        5. If the recursion returns True, propagate success upward.
        6. If the recursion returns False (dead end), reset the cell to 0
           (backtrack) and try the next digit.
        7. If no digit works, return False to trigger backtracking in the caller.

    Args:
        board: The 9x9 board (list of lists), modified in-place.

    Returns:
        True if the board is solved, False if unsolvable from current state.
    """
    empty = find_empty(board)

    # Base case: no empty cells left → puzzle is solved
    if not empty:
        return True

    row, col = empty

    for num in range(1, 10):  # Try digits 1 to 9
        if is_valid(board, num, (row, col)):
            board[row][col] = num  # Tentatively place the digit

            if solve(board):       # Recurse to fill the next empty cell
                return True

            # If recursion failed, undo the placement (backtrack)
            board[row][col] = 0

    # No digit worked for this cell → signal failure to the caller
    return False


# ──────────────────────────────────────────────
# Example Sudoku puzzle (0 represents empty cells)
# ──────────────────────────────────────────────
board = [
    [7, 8, 0, 4, 0, 0, 1, 2, 0],
    [6, 0, 0, 0, 7, 5, 0, 0, 9],
    [0, 0, 0, 6, 0, 1, 0, 7, 8],
    [0, 0, 7, 0, 4, 0, 2, 6, 0],
    [0, 0, 1, 0, 5, 0, 9, 3, 0],
    [9, 0, 4, 0, 6, 0, 0, 0, 5],
    [0, 7, 0, 3, 0, 0, 0, 1, 2],
    [1, 2, 0, 0, 0, 7, 4, 0, 0],
    [0, 4, 9, 2, 0, 6, 0, 0, 7],
]

print("Puzzle:")
print_board(board)
print()

if solve(board):
    print("Solved:")
    print_board(board)
else:
    print("No solution exists for this puzzle.")
