# Level 5
Username: leviathan5

Password: Bub9gZ3BGU

ssh -p 2223 leviathan5@leviathan.labs.overthewire.org

# Concept - Binary Conversion
The concept of this level is binary conversion so it's fairly easy and I'll begin with the solution directly.

# Solution
Run ls -a and you'll see a hidden directory called trash. Move to it using cd ./.trash

Then run ls -la to view what files we have and with what permissions. We have bin file which is binary executable. Let me run it:

<img width="806" height="72" alt="image" src="https://github.com/user-attachments/assets/ad265d97-9eb5-4381-97ad-868343df209a" />

To convert binary to text, use https://www.rapidtables.com/convert/number/binary-to-ascii.html or any other tool you're comfortable with. And you'll get the password:

<img width="598" height="479" alt="image" src="https://github.com/user-attachments/assets/e0d2de60-7ff5-46fa-8abc-97c7b5162134" />


# Voila! 🎉
