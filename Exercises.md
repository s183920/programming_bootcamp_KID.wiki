The exercises for the course are divided into three levels of increasing complexity: "beginner", "intermediate" and "advanced". Also, there will be a small section of exercises named "expert". This contains some extra challenging tasks which go beyond the scope of this boot camp. 

Most exercises can be found in [CodeJudge](https://dtu.codejudge.net/bootcamp-2023-python/exercises/view) (additional ones can be found at https://www.codewars.com/kata). However, a piece of code does not always have a single correct answer, therefore, some additional exercises can be found below. Here you decide when you have completed the exercise and you can design the code in many different ways. If you get stuck trying to implement an idea don't hesitate to ask for help.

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

Extend your code judge solution. You can fx:
- Insert emoji symbols
- Modularize the code (create some functions and put them in a separate file called "tictactoe_tools.py"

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

### Game collection
- Implement at least 1 of the games above
- Create a function for each of your games that starts the game and returns a score
- Create a simple user interface where the user can choose one of the games to play
- Keep a dictionary of high scores and update it whenever someone beats the high score of the game

The user interface could look something like this:

```
1. View highscores
2. Play Guess the number
3. Play Hangman
4. Exit

Enter a number: 
```

## Data Science

### Packages
Ensure that you have installed matplotlib by typing “import matplotlib.pyplot as plt” as well as “import numpy as np”

### Line plots:
Make a line plot (plt.plot(x,y)) with the values from 0 to 99 on both the y and x axes 
Change y to have random values (hint: look up np.random.rand(n) or some other np.random function)
You can also try to create a sine curve, by changing the value of y to the sine of x
Add a title to your plot
Add axis titles to your plot
Change the color of your plot
Start by using a string such as “red”
Select your favorite color with https://image-color-picker.com/hex-code-picker and copy the hex code
Add a grid to your plot
Your plot could end up looking something like this, but try to be creative with the different parts of the plot
![](https://i.ibb.co/fNvBpbZ/image5.png)

### Scatter: 
create n=20 x-values equally separated in the interval [2,5]. (hint: check out np.linspace() )
create a line with intercept 2 and slope 2.5 (hint: y = x * 2.5 +2)
plot the line as a scatterplot using plt.scatter(x,y)
Now add some noise to the y values using np.random.normal() (hint: y + np.random.normal(mu, sigma, n) … You can adjust the variance by increasing/decreasing sigma, give it a try)
Plot the scatter plot again and play around with colors and axis as in exercise 2.
Now, create n=20 new x-values equally separated in the interval [4,8] and create a line with an intercept of -1 and slop 1.3. 
Plot both scatter plots in one plot.
Make the plot nice using grid, colors, titles etc. (hint: you can also adjust the size and shape of the dots https://matplotlib.org/stable/api/markers_api.html )
Try to adjust the ‘alpha’-value of the dots to make it even more nicer.
It could end up looking like this:
![](https://i.ibb.co/M1Y6fST/image6.png)

### Bar plots: 
Make a plot similar to this one (the height of the bars will differ):
![](https://i.ibb.co/r0nwFMg/image4.png)

Define x as a list of the numbers from 0 to 5
Define y as a list of 6 numbers between 1 and 10
Make a bar plot with y as the height of the bars
Change the names of the ticks on the x-axis to start with the value 1
Advanced: Make a python program that takes a sentence and counts the number of times each word occurs in the sentence
Make a bar plot of the number of occurences. The bar plot should have appropriate axis-labels, tick-labels, title
Think about whether the words “The” and “the” should be counted as the same word or two different words
the final plot could look something like this:
![](https://i.ibb.co/7QHBStn/image3.png)

### Advanced: Plot a Pride Rainbow (hint: use a sine function and appropriate colors):
![](https://i.ibb.co/ZJPzfyZ/image2.png)
	



## Expert

These exercises are more challenging and you may not be introduced to the methods necessary for solving the task. To complete the exercises you can therefore be forced to use the internet. This is very common in programming.


