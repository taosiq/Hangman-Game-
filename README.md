# Hangman with Friends (C++)

A console Hangman game written in C++ as the end-of-semester project for Fundamentals of Computer Programming (FOCP) at NUST.

## Features

- **Player vs Player:** one player enters a secret word and a hint, and the other guesses.
- **Player vs Computer:** the computer picks a random word for you to guess.
- **Player accounts:** register with a unique username or log in to an existing one. Wins and losses are saved to a file between games.
- **Hangman drawing:** ASCII art that updates as you lose your 6 lives, and the word is revealed at the end.

## Concepts used

File I/O with `fstream`, dynamic memory allocation, character arrays and strings, functions and input validation.

## Build and run

```bash
g++ HangmanGame.cpp -o hangman
./hangman
```

On Windows, run `hangman.exe`. Any C++ compiler works (g++, clang, MSVC).
