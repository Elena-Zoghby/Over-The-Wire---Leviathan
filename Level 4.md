# Level 4
Username: leviathan4

Password: XIyBbRwAPt

ssh -p 2223 leviathan4@leviathan.labs.overthewire.org

# Concept - String Comparison
The usual ls command to view what we have. Then, I did ./level3 and they asked to input a password so I tried something random.

To figure out how this file works, run ltrace ./level3. You'll notice that they are comparing strings using strcmp. Let's begin with the solution:

# Solution
<img width="761" height="165" alt="image" src="https://github.com/user-attachments/assets/88990595-e1e9-43f6-a32a-b1d9730200b7" />

So they are comparing the string with "snlprintf" then an enter key (new line). So I input snlprintf then pressed enter, and I got shell.I then tried to read password leviathan4 and got it:

<img width="464" height="124" alt="image" src="https://github.com/user-attachments/assets/8596af2e-4021-4ed7-acdc-ae4e624e2932" />


Tadaaaa!

# Voila! 🎉
