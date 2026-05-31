# Guess the Number Game

A simple number guessing game written in C++.

## About
The program generates a random number and the player has to guess it.
Hints are given after each guess (too high / too low).

## Requirements
- C++ compiler (g++ or clang++)
- Linux / macOS / Windows

## How to Build

```bash
g++ main.cpp -o guess_game
```

## How to Run

```bash
./guess_game
```

## How to Play
1. The program generates a random number
2. Enter your guess
3. You will get a hint: "Too high" or "Too low"
4. Keep guessing until you find the correct number!

## Example
```
Enter your guess: 50
Too high!
Enter your guess: 25
Too low!
Enter your guess: 37
Correct! You guessed it!
```
