# Basic Linux Command Line Operations

Often times, you will be working with a remote linux server to deploy your web applications. It is important to be familiar with basic linux command line operations to perform your job as a l33t h4x0rz. The remote server works just like your computer. You can move to different folders, edit/copy/delete files, etc.

In CS3220, a CS3 account will be provided to you, and you can SSH to the CS3 server to deploy your web applications. Feel free to play with the commands on CS3. If you are using OSX, bring up the "Terminal" application and you can play with the same commands. If you are using Windows, use git bash/cygwin to run the commands.

[] denote optional arguments

## Accessing the server

On OSX via the "Terminal" application or on Windows via git bash/cygwin, run the following command (You can of course use Putty to do this):

    ssh REPLACE_WITH_REMOTE_SERVER_URL

## Basic Commands

### Checking Current Working Directory
Always be aware of where you are at in the command line. Many commands take advantage of absolute relative paths. The command to check the current working directory is:

    pwd

### Listing the Current Working Directory
See what files are in the current directory

    ls -la

The "-la" portion of the command are arguments you pass in. "l" is for long listing and "a" is for showing all files. A linux command is a program, just like the Java programs that you made, and it can take command line arguments. You can see a full list of arguments of ls [here](http://linuxcommand.org/man_pages/ls1.html)

### Moving files/directories

    mv SOURCE_FILE_DIRECTORY DESTINATION_FILE_DIRECTORY

Like most Linux commands, the file/directory resolution of the source/destination is relative to your current directory. You can use absolute paths, which means the command will run the same everywhere, or use relative paths, which means the output will be different depending on what is you current working directory. For example:

Moving a file named "example.txt" in your current directory to /home/mike
    
    mv example.txt /home/mike

"example.txt" is a relative path, and "/home/mike" is an absolute path (You can tell by the forward slash at the beginning)

Moving a directory named "example" 1 directory up

    mv example ../

Moving a file named "example.txt" to a folder named "other" that is same level with your current directory

    mv example.txt ../other

### Copying Files/Directories

    cp [-r] SOURCE_FILE_DIRECTORY DESTINATION_FILE_DIRECTORY

    The -r flag is needed when you're copying a directory. Source/destination resolution works the same as mv

### Deleting Files/Directories

    rm [-r] FILE_DIRECTORY_TO_DELETE

    The -r flag is needed when you're deleting a directory. **Note that usually you cannot undo a delete on Linux systems. Use with caution**

### Editing Files on the Server

I recommend using Vim to edit files on server, as it is usually present on every Linux system. It is very useful if you want to edit something on the fly without recopying the files. You can of course use Vim to edit files locally. You can create or edit existing files.

    vim FILE_TO_EDIT_OR_CREATE

Vim can be very confusing for beginners. You can follow along the tutorial [here](http://www.openvim.com/). Some basic concepts to get you started.

#### Normal Mode vs Insert Mode

Vim is very powerful because of the many commands you can run to quickly edit large amounts of text. The default mode is normal mode, where on the bottom of the editor various commands can be run.

To switch to insert mode, press i. you can then move the cursor with your keyboard and edit just like your regular text editor.

To exit and save, press ESC to go back to normal mode, then type

    :wq

to save the changes and quit the editor. If you don't want to save the changes, type the following to force quit

    :q!

Some very useful commands are provided [here](http://vim.rtorr.com/), feel free to play around.