# Level 1
Username: leviathan1

Password: PiXaSWQqHq

# Concept - Hidden HTML
In levathian0, and since there are no hints given to us, I thought about viewing the files listed. So I didn't find anything. 

But then I remembered that in Linux we have the concept of hidden files. To view them we use ls -a. 

Run this command and you will see that we have a hidden directory named backup. Move to it and view what's in it.

# Solution
In levathian0, I hope you didn't logout, run these commands in this order:


ls -a


cd ./.backup


ls -a


You'll find a file named bookmarks.html. I tried viewing its contents but it turned out to be a lot of text. So, instead I searched for what we need: password for leviathan1.


grep "leviathan1" bookmarks.html


This command searches for the string leviathan1 in the file bookmarks.html.


You'll get the output

  <DT><A HREF="http://leviathan.labs.overthewire.org/passwordus.html | This will be fixed later, the password for leviathan1 is 
        PiXaSWQqHq" ADD_DATE="1155384634" LAST_CHARSET="ISO-8859-1" ID="rdf:#$2wIU71">password to leviathan1</A>

    
# Voila! 🎉
