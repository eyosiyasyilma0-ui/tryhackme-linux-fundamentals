# Introduction
As part of my cybersecurity learning journey, I completed the Linux Fundamentals room on TryHackMe.
Before starting this room, I had limited experience working with Linux commands and using the terminal. This room helped me understand some basic Linux commands and how to interact with a Linux system using the command line.

During the exercises, I practiced identifying the current user, displaying text, navigating through directories, reading files, searching for information, and combining commands using shell operators.

In this write-up, I will explain the main things I learned and show some screenshots from my practical exercises.

# Task one: Who are you on this machine?
The first commands I practiced were whoami and echo.

The whoami command is used to find out which user is currently logged into the system.

The echo command is used to display text in the terminal.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a1dd176c-5413-485d-a2d4-b6241ca7149b" />

# Task two: Move around without ever touching a mouse
In this section, I learned how to move around the Linux filesystem and check the contents of directories.
And also practiced four important commands: pwd, ls, cd, and cat.

pwd stands for Print Working Directory. It shows the full path of the directory I am currently working in.

The ls command is used to list the files and directories in a location.

cd stands for Change Directory. It allows me to move from one directory to another.
And also learned that cd .. command use to move back to the parent directory.

The cat command is used to display the contents of a file directly in the terminal.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c7794702-fb79-456d-aada-97510ee9303c" />

# Task three: Never search for things by hand again

In this section, I learned how Linux can help us search for specific files and information instead of checking everything manually.

The two commands introduced in this exercise were find and grep.

The find command is used to search for files and directories.and I learned that this command can save time when working with directories containing many files.

The grep command is used to search for specific text or patterns inside files.Find helps locate files, while grep helps search inside files. 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ecbea708-8d61-43e1-9fac-21cfe0321af8" />

# Task four: Linux Shell Operators(combining command)
In this section, I learned how to combine commands and redirect their output using special characters called shell operators.

The four operators introduced were &, &&, > and >>.

This starts the sleep command in the background instead of making the terminal wait for it to finish.
This COMMAND is useful when we want a command to continue running while perform other tasks.

The && operator allows me to run multiple commands in sequence.
The second command runs only if the first command completes successfully.

The > operator is used to redirect the output of a command into a file.
If the file does not exist, it creates it. If it already exists, its previous contents are overwritten.

The >> operator also redirects output into a file, but it works differently from >.
It adds new content to the end of an existing file without deleting its previous contents.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/03eb3c56-1cef-4e7a-b1db-e18a723d5a06" />
