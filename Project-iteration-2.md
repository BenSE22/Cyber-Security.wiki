# Documenting Planning Issues
For this project there was a lack of documentation for the events that occurred. Changes made where never documented and nothing was ever kept on record. This project was done on the fly and commenting was minimal. The project was never planned it was just executed. This created tons of issues that are now clearly visible. If I was to to it again I would care fully plan and record every change that is made. This would limit the amount of security threats and give a better flowing project.
# Report of Fixed code
## Header File Changes
[pong_defs.h](https://github.com/BenSE22/Cyber-Security/blob/main/pong_defs.h)

In the header file I changed the include statements to be outside the header guard. For defining constants I changed the  #define to const. Related constants were grouped into enums. The structure class for paddle was changed. More comments were added which improved readability.
## Main file changes 
[Cyberpong.cpp](https://github.com/BenSE22/Cyber-Security/blob/main/Cyberpong.cpp)
 The duplicate declarations of Ball and Borders was removed .The Walls variable declaration was was removed .I renamed processInput() function to getInputDirection() for clarity. I moved the sf::Clock declaration and initializations to the beginning of the while loop .This insured that the timing would be correct I removed the game Over variable declaration since it's redundant. I changed the way that the update() function is. With he the walls, paddles, and ball I refractured a lot of the code since it was repeated. Allot of the function parameters were also replaces with const
I initialized the update and game over function to false. Prior it was inside the if if statement. It makes it simpler and ensures that it will run 100 percent. There are functions that were not being used such as the render function, paddle and &userspecs parameter. These could be removed.