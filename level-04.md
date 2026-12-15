# Bandit Level 5 -> Level 6

## Goal
The password for the next level is stored in a file over 8 files inside inhere directory located in the home directory. I have to find where it is.                                                                 ***CLUES: (file is human readable, size is 1033bytes, not executable ).***

## Password for Level
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG

## Commands Used 
-ssh bandit5@bandit.labs.overthewire.org -p 2220
-Method 1: find . -type f -size +1032c -size -1034c
-Method 2: su -ah -b (After this I can look for the file with 1033bytes)
-cat ./maybehere07/.file2
