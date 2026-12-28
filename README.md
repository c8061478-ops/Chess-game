# Chess

A two player chess game in Python that runs in the terminal. I made it to practice with matrices in a much more complex domain.

## How to run

    py Chess.py

No libraries to install.

## How to play

White starts. Type the starting square, a space, then the destination (don't forget the space in between):

    E2 E4

Type `quit` to stop.

## What works (V.1)

- Movement for all the pieces
- Captures
- Turns
- Check, checkmate and stalemate
- Pawn promotion (always to a queen)

## How it works

The board is an 8x8 list. An empty square is `None`, otherwise it holds the piece symbol. Row 0 is White's side, so E2 is `board[1][4]`.

Each piece has its own function to check if it can move somewhere. To know if a move is allowed, the game plays it, looks if the king is attacked, then puts the pieces back. The same idea is used to detect checkmate: if no move gets the king out of check, the game is over.

I first used a dictionary with every square written by hand, and switched to a matrix because it's much easier to calculate moves with it.

On a dark terminal the white and black pieces can look swapped.
