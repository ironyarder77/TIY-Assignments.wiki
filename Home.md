Welcome to the TIY-Assignments wiki!
STUDY GUIDE COMMAND LINE ACTION:

Table A-1  Special path characters and their meaning
Path string
Description
.
The . directory (single period) is a special directory that, when accessed, points to the current working directory. This value is often used as a shortcut to eliminate the need to type in a full path when running a command.
For example, if you type ./mytool and press return, you are running the mytool command in the current directory (if such a tool exists).
..
The .. directory (two periods) is a special directory that, when accessed, points to the directory that contains the current directory (called its parent directory). This directory is used for navigating up one level towards the top of the directory hierarchy.
For example, the path ../Test is a file or directory (named Test) that is a sibling of the current directory.
Note: Depending on the shell, if you follow a symbolic link into a subdirectory, typing cd .. directory will either take you back to the directory you came from or will take you to the parent of the current directory.
~ or$HOME
At the beginning of a path, the tilde character represents the home directory of the specified user, or the currently logged in user if no user is specified. (Unlike . and .., this is not an actual directory, but a substitution performed by the shell.)
For example, you can refer to the current user’s Documents folder as ~/Documents. Similarly, if you have another user whose short name is frankiej, you could access that user’s Documents folder as ~frankiej/Documents (if that user has set permissions on his or her Documents directory to allow you to see its contents).
The $HOME environment variable can also be used to represent the current user’s home directory.
In OS X, the user’s home directory usually resides in the /Users directory or on a network server.

Table A-2  Input and output sources for programs
File descriptor
Description
stdin
The standard input file descriptor is the means through which a program obtains input from the user or other tools.
By default, this descriptor provides the user’s keystrokes. You can also redirect the output from files or other commands to stdin, allowing you to control one tool with another tool.
stdout
The standard output file descriptor is where most tools send their output data.
By default, standard output sends data back to the user. You can also redirect this output to the input of other tools.
stderr
The standard error file descriptor is where the program sends error messages, debug messages, and any other information that should not be considered part of the program’s actual output data.
By default, errors are displayed on the command line like standard output. The purpose for having a separate error descriptor is so that the user can redirect the actual output data from the tool to another tool without that data getting corrupted by non-fatal errors and warnings.

Command
Meaning
Description
cat
(con)catenate
Prints the contents of the specified files to stdout.
cd
change directory
Changes the current working directory to the specified path.
cp
copy
Copies files (and directories, when using the -r option) from one location to another.
date
date
Displays the current date and time using the standard format. You can display this information in other formats by invoking the command with specific flags.
echo
echo to output
Writes its arguments to stdout. This command is most often used in shell scripts to print status information to the user.
less andmore
pager commands
Used to scroll through the contents of a file or the results of another shell command. This command allows forward and backward navigation through the text.
The more command got its name from the prompt “Press a key to show more....” commonly used at the end of a screenful of information. The less command gets its name from the idiom “less is more”.
ls
List
Displays the contents of the specified directory (or the current directory if no path is specified).
Pass the -a flag to list all directory contents (including hidden files and directories).
Pass the -l flag to display detailed information for each entry. Pass -@ with -l to show extended attributes.
mkdir
Make Directory
Creates a new directory.
mv
Move
Moves files and directories from one place to another. You also use this command to rename files and directories.
open
Open an application or file.
You can use this command to launch applications from Terminal and optionally open files in that application.
pwd
Print Working Directory
Displays the full path of the current directory.
rm
Remove
Deletes the specified file or files. You can use pattern matching characters (such as the asterisk) to match more than one file. You can also remove directories with this command, although use of rmdir is preferred.
rmdir
Remove Directory
Deletes a directory. The directory must be empty before you delete it.
Ctrl-C
Abort
Sends an abort signal to the current command. In most cases this causes the command to terminate, although commands may install signal handlers to trap this command and respond differently.
Ctrl-Z
Suspend
Sends the SIGTSTP signal to the current command. In most cases this causes the command to be suspended, although commands may install signal handlers to trap this command and respond differently.
Once suspended, you can use the fg builtin to bring the process back to the foreground or the bg builtin to continue running it in the background.
Ctrl-\
Quit
Sends the SIGQUIT signal to the current command. In most cases this causes the command to terminate, although commands may install signal handlers to trap this command and respond differently.
Table A-3  Frequently used commands and programs
Command
Meaning
Description


















































