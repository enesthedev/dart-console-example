<p align="center">
  <img src=".github/assets/logo.svg" alt="Dart Console Example logo" width="160">
</p>

<h1 align="center">Dart Console Example</h1>

<p align="center">
  A small terminal banking exercise, written as a first Dart assignment.
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#assignment-cases">Assignment cases</a>
</p>

This assignment is part of HadwareAndro's Dart course. It is a single script, `src/startup.dart`, that simulates a tiny "Dart Bank" in the terminal.

## What it does

1. Greets you with "Welcome to Dart Bank!" and asks for your name.
2. Asks for your balance and keeps asking until you enter a whole number.
3. Prints your balance in USD.
4. Adds a $5 bonus and prints the new balance.

## Requirements

- Dart SDK 3.2.2 or newer

## Getting started

Clone the repository and run the script with the Dart SDK:

```bash
git clone https://github.com/enesthedev/dart-console-example.git
cd dart-console-example
dart run src/startup.dart
```

## Assignment cases

- Create two variables for the customer name and the customer money.
- Read the customer money from console input.
- Write a function that builds a welcome message with the customer money.
- Add 5 extra bucks to the customer's wallet.
