# Solving the draw problem: r-mobility as a training target for Leela

## Introduction
Computer chess long ago showed that chess is a draw. Modern chess engine tournaments handles this problem by playing pair of games with colors reversed from positions that are just on the brink of being lost for the defending side. A radically different approach is to redefined the scoring system so that drawing becomes much harder for the defending side. An simple example is to redfine the scoring of stalemate to 0.75 for dominant side and 0.25 for subordinate side. See [History of the stalemate rule](https://en.wikipedia.org/wiki/Stalemate#History_of_the_stalemate_rule) for background and some more elaborate schemes. R-mobility is a generalisation of this idea, see [R-Mobility for the full definition](https://wiki.chessdom.org/R-Mobility)

The aim of this page is to document what I did in order to make Leela play with r-mobility in mind and use r-mobility as a training target.

R-mobility makes a distinction about moves that ends the game and the score assign to each player (even in standard chess, the board is generally not enough information to assign score, the clock must also be taken into account). Moves that end the game is 

1. Check mate
2. Stale mate
3. three-fold repetions (engines can use a short cut here and count two-fold repetitions as game ending moves to spare repeated calculations)
4. The 50th move since a pawn was moved or a piece was captured.

Check mate and stale mate also defines the score 1-0 and 0.75-0.25 respectively, but for the other two game ending moves, one has to reconstruct the game history between the end of the game and the last "zeroing" move, ie the last move prior to the game ending move that reset the 50 move rule. Once that reconstruction is done, there is just confusing to keep position that appeared *after* the position that determined the outcome, so discard those before saving training data to disk.