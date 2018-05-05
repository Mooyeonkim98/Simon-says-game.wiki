Tinkercad: https://imageshack.com/a/img923/716/3jOTJM.png

Schematic: https://imageshack.com/a/img924/6449/XnzjwT.png

Parts list: https://files.acrobat.com/a/preview/3d32acbd-9101-4a65-a570-cf09a83b86a4

The Simon says game is a game that challenges the user's memory. After this apparatus turn on some leds in random sequence with corresponding noise, user should remember this order and press button properly. In round 1, the circuit starts with one led. Each time a player wins a round, the number of lights to turn on increase by 1. If user press wrong button, it indicates failure by turning all the lights and make a long noise. If players win 20 rounds circuit congratulate them with blinking the lights, then the game restarts from the first round. 

3 light emitting diodes were connected to port number 2,3, and 4. Each connection was included a 330 Ohm resistor. Also, these elements attached to ground.  3 switches which corresponding to 3 diodes was joined to port number 8,9 and 10. 10k Ohm resistor was attached to each connection. These parts were also connected to 5 V port. The cathode of piezo element was connected to the ground, another part was attached to the port number 11. Since three pairs of LED and switch were connected in parallel, they should not affect each other whether they are turned on or off. That is, only the LED paired with the pressed button should be lit. 

Looking at the code, at first, random number between 2 and 4 was generated with function rand(). Then a for loop was used to store the order of the randomly generated numbers in rounds in the array sequence[]. Then, another for loop was used to store the user's input to array input[]. Next, in the while loop, elements of the array sequence and input were compared one by one to check whether the user press right order of buttons.   

The result was a simple, easy circuit, but it was a task that required few hours or days to think. Also, it was helpful to follow the appropriate steps, such as climbing a gentle hill, rather than climbing high cliffs at once.