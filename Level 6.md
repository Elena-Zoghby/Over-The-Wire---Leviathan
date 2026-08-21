# Level 6
Username: leviathan6

Password: JRGj9iWNOb

ssh -p 2223 leviathan6@leviathan.labs.overthewire.org

# Concept - File Link 🔗
As usual we have a binary file, and we're going to figure out how it works. Also, the concept here is not complicated. The idea is to create a file and link it to the password for leviathan6 so we can easily retrieve it. Linux allows you to do so using command ln

# Solution
<img width="689" height="115" alt="image" src="https://github.com/user-attachments/assets/c30565d3-5af3-4af4-ada2-535030531c95" />

Seems like the file they're looking for is file.log. Let's create one and link it to leviathan6:

<img width="611" height="50" alt="image" src="https://github.com/user-attachments/assets/2e235c32-26d1-426c-a7e5-1b86626ebb64" />

And bam!


# Voila! 🎉
