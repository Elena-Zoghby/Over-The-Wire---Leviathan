# Level 2
Username: leviathan2

Password: ERJ9jTYWXE

ssh -p 2223 leviathan2@leviathan.labs.overthewire.org

# Concept - SetUID & ltrace
ltrace is a command used to intercept system calls to libraries and displays them. For this level, if we viewed the available files in Leviathan1, we'll see that we have a setUID file called check. If you're not familiar with the concept, a SetUID file allows you to have extra permissions to either read or execute a file. 

So you should have developed the idea of what we're going to do to reach Leviathan2🔎

# Solution
At first, make sure you're logged into leviathan1 using ssh -p 2223 leviathan1@leviathan.labs.overthewire.org and the password PiXaSWQqHq


Commands to solve the level:


ls

Now we'll see that we have a file called check. To view its type, run "file check". You'll see that it's a SetUID binary file. These files run using ./check <command>. Command is usually to read the password like cat /etc/leviathan_pass/leviathan2

It prompted me for a password so I tried several attempts:

<img width="318" height="150" alt="image" src="https://github.com/user-attachments/assets/87a49c3f-b8b6-4a7e-bb92-f24ff3b70e41" />


When I didn't get a result, I decided to see if there is a way to see what the program is doing. So I used ltrace:

<img width="877" height="176" alt="image" src="https://github.com/user-attachments/assets/5e46f371-3301-4722-8030-59f0db9ad82d" />

Turn out that the program compares our password with the word "sex"👀

So input sex as the password and pass the command to get the password:

<img width="406" height="67" alt="image" src="https://github.com/user-attachments/assets/d595d23b-8c7c-4fab-9154-4d92bba71d21" />



# Voila! 🎉
