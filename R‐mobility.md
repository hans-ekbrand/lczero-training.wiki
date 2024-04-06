# Solving the draw problem: r-mobility as a training target for Leela

## Introduction
Computer chess long ago showed that chess is a draw. Modern chess engine tournaments handles this problem by playing pair of games with colors reversed from positions that are just on the brink of being lost for the defending side. A radically different approach is to redefined the scoring system so that drawing becomes much harder for the defending side. An simple example is to redfine the scoring of stalemate to 0.75 for dominant side and 0.25 for subordinate side. See [History of the stalemate rule](https://en.wikipedia.org/wiki/Stalemate#History_of_the_stalemate_rule) for background and some more elaborate schemes. R-mobility is a generalisation of this idea, see [R-Mobility for the full definition](https://wiki.chessdom.org/R-Mobility)

The aim of this page is to document what I did in order to make Leela play with r-mobility in mind and use r-mobility as a training target.