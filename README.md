<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="C++ Mini Games: four small games that keep your score. A question mark, a mine, a die and a coin.">
</p>

<h1 align="center">C++ Mini Games</h1>

<p align="center">
  <strong>Four small games that share one score.</strong><br>
  Our object-oriented programming mini project, for the terminal and the browser.
</p>

<p align="center">
  <a href="https://santiwari07.github.io/OOPMiniProject/"><img src="https://img.shields.io/badge/Play_now-b03a72?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play now"></a>
</p>

You start with 1,000 points and choose how many to risk. Guess well and they grow. Guess badly and you find out why it is called a game of chance.

<p align="center">
  <img src="docs/images/web-version.webp" width="100%" alt="Game World web page with Number Guesser, Minesweeper, Play Point and Coin Flip, and 1,000 points">
</p>

## The games

| Game | What you do | What it pays |
|---|---|---|
| **Number Guesser** | Find a number from 0 to 100 in 8 tries | 10 times your points on the first try, less with each miss |
| **Minesweeper 4x4** | Open squares and avoid up to 5 mines | 1.75 points for each safe square, and 10 for leaving in time |
| **Play Point** | Guess the total of three dice | 5 times for exact, 2 times if you are one off. Three or more off loses double |
| **Coin Flip** | Call heads or tails | 2 times for a win |

## In the terminal

<p align="center">
  <img src="docs/images/output.webp" width="86%" alt="Terminal: Asha bets 100 points on a total of 10, the dice show 5, 2 and 5, and the score stays at 1,000">
</p>

Each game is a class that inherits from a shared `user` class, which holds the player's name and bet. The terminal version saves your score by name and offers to continue from it next time.

The five `OOP_Code_version` files show how it grew. [Version 4](OOP_Code_version_4.cpp) is the finished one.

## Good to know

- Use a single word as your name in the terminal version. A name with a space breaks the saved score file.
- The browser version does not save your points.

## Made by

Sanskar Tiwari, Saai Khamkar and Siddhant Patil.

This project is finished and archived. Thank you for stopping by.

## Licence

© 2026 Sanskar Tiwari, Saai Khamkar and Siddhant Patil. All rights reserved. You may view this project, but you need our written permission to use any part of it. See [LICENSE](LICENSE).

<p align="center"><sub><b>C++ Mini Games</b> · <a href="https://santiwari07.github.io">More projects by Sanskar Tiwari</a></sub></p>
