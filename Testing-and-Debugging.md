# Testing & Debugging

Between the 25/02/2025 - 28/04/2025, I was learning how to do some core stuff inside Python. Trying and mostly failing.
On the 29th of April 2025, I figured out lists and "for i in range" functions.

Debug I remember 1 (29/04/2025):
* I set the "i" variable to +1 before the person answered. Therefore, it was always pulling the wrong answer.

Debug 2 (29/04/2025):
* All points set to the number it's supposed to add/remove.
* * I had the "+" and "=" the wrong way around.

Debug 3 (01/05/2025):
* I am failing to set the "tryagain" to actually loop back to the game.
* * The "tryagain" string was already set to something other than yes or no so it looped the "else" until it just came to an error.

![image](https://github.com/user-attachments/assets/caff793a-faac-4d98-91b7-599c5c3b3a5c)

Debug 4 (01/05/2025):
* I added a function to help loop the code if the user wants to go again
* * I forgot to add in the function to run the actual question asking to begin with.

Debug 5 (01/05/2025):
* The points failed to change with the error "UnboundLocalError".
* After trying a fix given to me on [discuss.python.org](https://discuss.python.org/t/unexpected-unboundlocalerror/7060/2) and it seems to have failed.
* * I fixed it by adding "global {varName}" at the top of the function.

Debug 6 (01/05/2025):
* At the end, if the user inputs yes or no, it skips to the "else" option. 