The exercises for the course are divided into three levels of increasing complexity: "beginner", "intermediate" and "advanced". Also, there will be a small section of exercises named "expert". This contains some extra challenging tasks which go beyond the scope of this boot camp. 

Most exercises can be found in [CodeJudge](https://dtu.codejudge.net/bootcamp-2023-python/exercises/view). However, a piece of code does not always have a single correct answer, therefore, some additional exercises can be found below. Here you decide when you have completed the exercise and you can design the code in many different ways. If you get stuck trying to implement an idea don't hesitate to ask for help.

## Beginner to advanced

The following contains some additional exercises of varying difficulty. If you think an exercise sounds too difficult move on to a new one as the order is insignificant.

### Guess the number

Create a game where the computer generates a random number between 1 and 100, and the user has to guess it. Provide hints like "too high" or "too low" until the user guesses the correct number.

### Rock, Scissor, Paper
Write a small program which allows you to play Rock, Scissor, Paper against your computer. You should use a while loop, a few conditional statements and a random number generator for this to work. The user should select an option from a list of three and the computer selects randomly. Extend the program to do the following
1. Make sure the program asks the user again if he chooses an option that is not available
2. The program should end by showing what each player chose and who won
3. Ask the user to play best out of x games, the game ends when a player has won x/2+½ games
4. Define a keyword that ends the game. The game should continue until this keyword is entered by the user and the final score should be shown (i.e. how many wins for the user, computer and the number of ties) 


### Hangman
Write a Python program that can play Hangman. This can be broken up into several parts.
1. Randomly choose a string from a predefined list of strings. This will be the string that the player guesses.
2. Have the user enter single characters and check if these are present in the randomly selected string.
3. If the character is present in the string, remove all instances of the character from the string (Hint: Look up Python string methods)
4. If not, have a counter go up that counts toward some threshold where the player will lose the game.
5. The player wins if the string ends up being empty, i.e. they have guessed all the characters in the string
6. The player loses if the counter counting incorrect guesses goes beyond a certain threshold, i.e. number of body parts drawn on the Hangman.

### Shopping List
Build a shopping list program where the user can add, remove, and display items. Use a list to store the items and provide a simple menu interface using the print function.

### Tic, tac, toe

Create a simple game of tic, tac, toe:
- Prompt the two players for their name
- At each turn write whose turn it is and whether they are "x" or "o"
- Prompt the user for which cell they want to place their next symbol in
- Show the board after each turn
- After each turn, you must check if someone has won
- End game if someone wins or it is a draw

### Snake

Create a simple text-based game of snake

- Use emoji package to insert a snake
- Prompt user for the board size at the beginning (e.g. 10x10)
- At each turn you must prompt the user for a move using "a", "d", "w" and "s" for left, right, up and down.

Ideas for extra features:
- Make the game end for an invalid move, i.e. moving outside the board
- Add a random element, such that the direction will be random a percentage of the time.
- Calculate the time it takes to complete the game, e.g. collect 10 apples
- Keep a local file with the high score and check if the user got a new highscore.
- (**advanced**) Write the game as a class with at least the methods:
    - `is_highscore(self, time)` which returns True if the time is a new high score
    - `new_game(self)` which plays a new game
    - `load_prev_games(self, path)` which takes the path to a file with saved scores and loads them into the class
    - `get_cell_from_action(self, action)` which takes in an action (a, w, s or d) and returns the cell that the player is moved to
    - other methods can be added to further modularize the code and add new features 

## Expert

These exercises are more challenging and you may not be introduced to the methods necessary for solving the task. To complete the exercises you can therefore be forced to use the internet. This is very common in programming.


