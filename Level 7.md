# Level 7
Username: leviathan7

Password: 3zrlkaPTfH

ssh -p 2223 leviathan7@leviathan.labs.overthewire.org

# Concept - Brute Force
Run the binary file ./leviathan6 and you'll notice that a 4-digit code is needed. I tried several random combinations but nothing worked so I dug deeper to see how this program works by running strace. I found that it uses a random combination of numbers each time so there is no fixed number to compare against. The only solution left is to brute force it🎯👊

# Solution
Create a shell script in the temporary directory, since there is where we usually have access to execute files.

<img width="397" height="34" alt="image" src="https://github.com/user-attachments/assets/aeb22298-9e15-4706-8078-51392cae69b5" />

Write this code in it:


#!/bin/bash


for a in {0000..9999}


do


~/leviathan6 $a


done


<img width="414" height="34" alt="image" src="https://github.com/user-attachments/assets/ce27cbcc-77cd-4a00-b6bf-ed86bbd4b6fe" />

By these commands, we would have made it executable and run it. You'll get the $ sign, meaning you can execute commands now with elevated privileges (we hope so). Try it using:

<img width="323" height="143" alt="image" src="https://github.com/user-attachments/assets/47e62b55-b83c-40b0-94c6-7cbc15c02eee" />

Let's try to login into leviathan7 just to see if there is anything more:

<img width="747" height="185" alt="image" src="https://github.com/user-attachments/assets/d8c00ad5-b491-445e-88d2-45a16956a971" />


# CONGRATULATIONS!😍😊💕😋🎀🎉✌
