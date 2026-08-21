# Level 3
Username: leviathan3

Password: PiEpxxknZH

ssh -p 2223 leviathan3@leviathan.labs.overthewire.org

# Concept - Command/Shell Injection
If we do ls, we'll see that we have a binary file. These files execute commands with the privilege of a user, which in our case is leviathan3. 

Command injection is when we retrieve important information by sending a command in the shell. Binary files usually take a command/input so we're going to figure out what this file needs. Input ./printfile and you'll see that it takes a file name. If we do ls -la, we'll discover that printfile runs with leviathan3. So we're going to exploit this.


# Solution
For the sake of trying, run ./printfile /etc/leviathan_pass/leviathan3

And as you can see we can't have that file! So our job now is to figure out how this program works when we input it a filename:

For that, create a temporary directory and a text file by running:

mkdir /tmp/elena && touch /tmp/elena/tet.txt


cd /tmp/elena


ltrace ~/printfile tet.txt

<img width="808" height="180" alt="image" src="https://github.com/user-attachments/assets/ed9ae3ac-60af-4d35-87bc-752327e04014" />

Okay so the program calls access with permission of leviathan3 but then calls cat which takes the input we give it.

The interesting thing is that access takes the whole filename but I'm not sure that cat works the same so I'll check:


<img width="714" height="212" alt="image" src="https://github.com/user-attachments/assets/5a6717fc-f915-4efc-bfc5-dbd663bfc819" />

As we can see, cat separates the input when there is a space so it takes two files not one. The reason we're thinking like this is because we need to input filename since this is what the printfile takes, but we also have to insert a command in it in some way.

Since we can't directly access the leviathan3, we're going to link it to pass. And we'll pass two files as such:

<img width="764" height="85" alt="image" src="https://github.com/user-attachments/assets/e8d16e81-2ab4-4966-abe5-ed0b9935b8d4" />


And bingo! We got the password.

# Voila! 🎉
