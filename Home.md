Welcome to the Intro-to-Python-Mod-07 wiki!

Introduction

	This assignment was open-ended, in that we were allowed to create whatever program we wanted so long as it demonstrates two new concepts: pickling and error handling. I decided to make a tic-tac-toe program with an optional size of 3x3, 4x4, and 5x5. It also demonstrates pickling with the option to save and load a game from a data file. 

	Pickling is a process by which you can save an object to a data file, as opposed to just a string to a text file. It requires importing of the “pickle” module. Error handling is the concept of performing defined actions when an error is thrown, instead of just allowing the built-in errors to throw and end the program. Custom errors can also be created to deal with situations that make the program work in unintended ways. 

Coding Steps

	The program is built up with three sections: an IO class for dealing with the user, a GameHandling class to handle the backend, and a main body of script that defines the structure of the game. The program works by first asking if you want to start a new game or load an old one. It creates the game and displays it, then asks if the user wants to play using X or O. The AI opponent will take the opposite of what the user picks, and then will play a random tile after the user makes their move. The program checks if there is a winner or if the board is full after each move, and will end the game if either are true. 

Figure 1: Sample output in PyCharm
	
	Error handling was used throughout the program to narrow the possible inputs from the user. Custom errors were created to deal with specific situations:

Figure 2: Custom Errors

Figure 3: Errors dealing with user input

	It was also discovered while writing this program that a good method of error handling is to call the method that raised the error in the first place, so as to go back to the user input that produced the error. This creates a loop that continues to ask the user for input until they give the input desired, instead of closing the program every time an error is detected. 
	
	Pickling was used for the loading and saving of data in this program. The game itself was stored in a list of rows, which were also lists. When the game is saved, the rows are pickled one by one into a data file. The rows are unpickled when a game is loaded, and a while loop is used to unpickle the objects one by one. This while loop method was found from research on the internet, there is no way to use a for loop to unpickle data since the data pickled into a file is not a sequence.
https://stackoverflow.com/questions/20716812/saving-and-loading-multiple-objects-in-pickle-file

Figure 4: While Loop to Unpickle Game Rows

Figure 5: Load/save Game Using Pickling



Conclusion

	This program was an exercise in the functions of writing to a file, lists, pickling, functions, classes, and error handling. It combines different tools that have been learned on previous assignments into one program and ties them together to show how they can be used in conjunction with one another. There are multiple levels of structured error handling, dealing with user input errors, type errors, and value errors.
