## Quick Introduction

**Bash** is a special type of program called a _shell_ that allows you to interact directly with your computer's operating system. Generally speaking, you interact with shell programs by typing _commands_ into a text-based interface called a _terminal_ (also known as a _command line_). Bash and other shell programs like it are closely related to UNIX, a family of operating systems that includes Linux. On the NIU Mars Rover team, we often use Ubuntu as our preferred UNIX-like operating system (something you'll likely have already installed from [this guide](https://github.com/NIURoverTeam/RoverCoreOS/wiki/Running-ROS-on-Windows#install-the-wsl-and-bash-on-windows)), which uses Bash as its shell.

UNIX-like operating systems were first created all the way back in the 1970s, and today they form the backbone of almost all modern computers and computer systems. By learning how to use and interact with Bash and other UNIX-like systems, you'll discover a secret world of technology that allows you to gain an amazing level of control and freedom over computers and how they work. This crash course will hopefully get you up to speed on some of the basic concepts of how to use Bash.

## Commands: how are they structured?

In Bash, the majority of your actions will be in the form of commands. Commands use the following structure (things in [brackets] are optional and will depend on the command being used):

`$ command [-options] [arguments]`

Let's break down each part of that.

* First is the `$`. This is shorthand for what's known as the _command prompt_. You won't actually type this at the terminal - the main point of it being in guides is to let you know that the following text is a shell command. You might also see this as `%` in guides, which means the same thing. In Ubuntu, the command prompt will likely look something like `username@hostname:~$`, or similar.
* Next is `command`. This is the command you want the shell to run. For example, `echo` is a command that repeats back what you give as arguments. Open Ubuntu from the start menu (if you don't have it, install it using [this guide](https://github.com/NIURoverTeam/RoverCoreOS/wiki/Running-ROS-on-Windows#install-the-wsl-and-bash-on-windows)), and type `$ echo This is a test` and then hit Enter (note: don't include the `$` when you type it! It's just included here to let you know the following text is a shell command). `echo` is the command in this case, and it prints its output to the terminal when it's done running.
  * If you see something like `$: command not found`, that means you typed the `$` and Bash thought that was the command you wanted to run instead of echo. Type the line again without the dollar sign and it should work.
* The next part is `[-options]`. In UNIX-like systems, command options are specified using a hyphen, and are usually a single letter. For example, a possible option for echo is `-n`, which suppresses the **n**ewline after the output. Try typing `$ echo -n This is a test` and see how it differs from the last example. A command can accept anywhere from no options to many options.
* The last part is `[arguments]`. Some commands accept arguments, which will alter their behavior. In the previous example, we were giving the echo command 4 arguments: `This`, `is`, `a`, and `test`. Bash generally separates arguments based on spaces, so each separate word we gave `echo` was a separate argument. A command can accept anywhere from no arguments to many arguments.

## The UNIX File System

WIP

***

### talk about:
* [done] what bash is (how it fits in UNIX family, how it relates to linux & ubuntu WSL)
* [done] command structure (command, options, arguments)
* file system (root, home, directories, files, symlinks?)
* common commands w/ important options (ls, cd, mkdir, rmdir, mv, rm, pwd, grep?, cp, man, nano, sudo?, echo?, cat?, pushd & popd?)
* i/o redirection maybe? (<, >, >>, |)