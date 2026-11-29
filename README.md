# The Locker Heist

A console detective mystery game in C++, built for **CL1004 Object Oriented Programming (Fall 2026)**.

The player is a private detective who visits 7 rooms of a cottage and interviews 8 people. Each one gives a letter and its position on a Scrabble-style board. The two words that appear on the board point to the culprit's role, and the detective has to accuse the right suspect before running out of credibility or turns.

## Team

| Name | Roll Number | Work |
|---|---|---|
| Student 1 | 25F-XXXX | Modules ... |
| Student 2 | 25F-XXXX | Modules ... |
| Student 3 | 25F-XXXX | Modules ... |

## Files

| File | Purpose |
|---|---|
| `heist.h` | Declarations of all enums, structs and classes, plus the `DynamicArray<T>` template |
| `heist.cpp` | Implementation of every class |
| `main.cpp` | Driver: runs the singleton `GameEngine` and catches all exceptions |
| `characters.txt`, `locations.txt`, `clue.txt` | Game data |
| `rules.txt` | Turns, credibility and penalties |
| `about.txt` | Team and game details |
| `leaderboard.txt` | Saved results (new games are appended) |

## How to build and run

**Visual Studio**
1. Create an Empty C++ Project.
2. Add `heist.h` under Header Files, and add `heist.cpp` and `main.cpp` under Source Files.
3. Copy all `.txt` files into the project folder (the same folder as the `.cpp` files).
4. Press **Ctrl + F5**.

**g++ (command line)**
```
g++ -std=c++14 heist.cpp main.cpp -o heist
./heist
```
Run it from the folder that contains the `.txt` files.

## Changes from the manual (with reasons)

- **Leaderboard file name:** the manual says `leader/scoreBoard.txt`, but `/` cannot appear in a file name, so the file is called `leaderboard.txt`.
- **characters.txt has 8 data lines, not 7:** the victim also gives a Word 2 letter, so the victim gets a line too (as in the sample file in Appendix B). The culprit is still picked only from the 7 suspects.
- **Wrong accusation:** this counts as a "wrong turn" (-5 credibility, 1 turn) and the game continues, because the manual lists only credibility and turns as lose conditions.
- **Quit:** choosing Quit in a game asks for confirmation and is saved as a LOSE.
- **Wrong word:** -10 credibility and 1 turn, and the player has to type that word again on the next turn (Module 14: "re-enter the word till it is correct").
- **int instead of bool:** yes/no values (`filled`, `locsearchflag`, `isculprit`, ...) are stored as `int` with 1 = yes and 0 = no, to keep the code simple to read.
- **No STL or library helpers:** number/text conversions and upper-casing are written by hand (`textToNumber`, `numberToText`, `toUpperCase`).

## Known limitations

1. The letter positions are fixed for every location and character (the W1Pos/W2Pos columns), so an observant player can guess the word before collecting every letter.
2. A player can accuse suspects one by one and lose only 5 credibility per wrong guess.
3. Character names are read from `characters.txt`; there is no in-game screen to add or edit characters.
4. The console UI uses plain ASCII boxes; there are no colours or sound.
5. Only one game can be played at a time, and an unfinished game cannot be saved and resumed.
