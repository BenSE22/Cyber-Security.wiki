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
# Online Repository Advantages
## Access Control and Code Sharing/Distribution
Having the online repository allowed me to have a centralized location to store code. It allowed me to have control measures such as roles which can limit what an individual does with my code. Git allows for changes in my code to be tracked and reviewed before being changed into my code. This prevents any malicious intent from happening.
## Network Security
I am able to have access to my project from any device. I can feel secure when downloading it as there is little chance of malicious malware. My code is stored in a strong encrypted cloud where it is completely safe.  Unauthorized users are not allowed to get access to my code.

## Accounting Issues
There is a clear trail to who has accessed or modified the code.