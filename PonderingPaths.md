# 1.The Root
The challenge was to invoke the absolute path by using `/`

## My Solve
**Flag:** `pwn.college{s7p_WiBEYE6L4FVS5nFJR_BJHF3.QX4cTO0wCM0EzNzEzW}`
 In the problem statment, it was provided on using the `/`
 with the absolute path gives the flag
 ```
hacker@paths~the-root:~$ /pwn
BOOM!!!
Here is your flag:
pwn.college{s7p_WiBEYE6L4FVS5nFJR_BJHF3.QX4cTO0wCM0EzNzEzW}
```
## What I learned
The file system in linux starts with `/` under that thera are many directories,files,
programs and flags
The root directory is represented by `/`
I learned that the one which start with the root directory
is reffered as absolute path

## Reference
The problem statement was the reference used
```
Alright, so the filesystem starts at /. Under that, there are a whole mess of
other directories, configuration files, programs, and, most importantly, flags.
In this level, we've added a program right in /, called pwn, that will give you
 the flag. All you need to do for this level is to invoke this program!

You can invoke a program by providing its path on the command line. In this case, you'll
be giving the exact path, starting from /, so the path would be /pwn. This style of path, one
that starts with the root directory, is referred to as an "absolute path".

Start the challenge, launch a terminal, invoke the pwn program using
its absolute path, and Capture that Flag! Good luck!
```
# 2.Program and Absolute paths
The challenge was to execute the program using the abolute path

## My Solve
**Flag:** `pwn.college{od5vZA_KK3L63_8Dz0dnX138-_f.QX1QTN0wCM0EzNzEzW}`
In the problem statment it was given that on executing the given program 
the flag is appeared
```
hacker@paths~program-and-absolute-paths:~$ /challenge/run
Correct!!!
/challenge/run is an absolute path! Here is your flag:
pwn.college{od5vZA_KK3L63_8Dz0dnX138-_f.QX1QTN0wCM0EzNzEzW}
```
## What I learned
I learned how to execute the program with more directories and files 
The flag was in the `/challenge/run` path
## Refernces
The problem statement was the reference used
```
Let's explore a slightly more complicated path! Except for in the previous level, challenges
in pwn.college are in the challenge directory and the challenge directory is,
 in turn, right in the root directory (/). The path to the challenge directory is,
 thus, /challenge. The name of the challenge program in this level is run, and it
lives in the /challenge directory. Thus, the path to the run challenge program is /challenge/run.

This challenge again requires you to execute it by invoking its absolute path. You'll want to execute
 the run file that is in the challenge directory that is, in turn, in the / directory. If you invoke
the challenge correctly, it will give you the flag. Good luck!
```
# 3.Position thy Self
The challenge prompted to execute the path which was in a different directory using the `cd` command

## My Solve
**Flag:**  `pwn.college{YCkPBwexBumi9tQ2bifM4nYWmGy.QX2QTN0wCM0EzNzEzW}`
In the problem the flag was given in an absolute path that belonged to a specific directory.
```
hacker@paths~position-thy-self:~$ /challenge/run
Incorrect...
You are not currently in the /usr/share/doc directory.
Please use the `cd` utility to change directory appropriately.
hacker@paths~position-thy-self:~$ cd /usr/share/doc
hacker@paths~position-thy-self:/usr/share/doc$ /challenge/run
Correct!!!
/challenge/run is an absolute path, invoked from the right directory!
Here is your flag:
pwn.college{YCkPBwexBumi9tQ2bifM4nYWmGy.QX2QTN0wCM0EzNzEzW}
```
## What I learned
`~` denotes the cuurent path where the shell is located, mostly pointing the home director,
The `cd` command changes the directory by passing a path in it as an argument.

## Reference
The video given under the pondering paths was the reference used
`https://youtu.be/b67Jq6IZ3U8?list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC`

# 4.Position elsewhere
The challenge was to find the flag which is not in the cuurent directory used by the shell.

## My Solve
**Flag:** `pwn.college{cnJFB5EiplsVkthNd0KkKvSwv9-.QX3QTN0wCM0EzNzEzW}`
In the problem statement it was given that the flag is located in a path that belonged to a specific directory , so by using the cd command the directory could be changed
```
hacker@paths~position-elsewhere:~$ /challenge/run
Incorrect...
You are not currently in the /usr/share/build-essential directory.
Please use the `cd` utility to change directory appropriately.
hacker@paths~position-elsewhere:~$ cd /usr/share/build-essential
hacker@paths~position-elsewhere:/usr/share/build-essential$ /challenge/run
Correct!!!
/challenge/run is an absolute path, invoked from the right directory!
Here is your flag:
pwn.college{cnJFB5EiplsVkthNd0KkKvSwv9-.QX3QTN0wCM0EzNzEzW}
```
## What I learned
`~` denotes the cuurent path where the shell is located, mostly pointing the home director,
The `cd` command changes the directory by passing a path in it as an argument.

## Reference
The video given under the pondering paths was the reference used
`https://youtu.be/b67Jq6IZ3U8?list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC`

# 5. Position yet elsewhere
The challenge was to find the flag which is not in the cuurent directory used by the shell.

## My Solve
**Flag:** `pwn.college{ceiT0Y1KsE_sx7f7bXUcsquKe1x.QX4QTN0wCM0EzNzEzW}`
In the problem statement it was given that the flag is located in a path that belonged to a specific directory , so by using the cd command the directory could be changed
```
hacker@paths~position-yet-elsewhere:~$ /challenge/run
Incorrect...
You are not currently in the /sys directory.
Please use the `cd` utility to change directory appropriately.
hacker@paths~position-yet-elsewhere:~$ cd /sys
hacker@paths~position-yet-elsewhere:/sys$ /challenge/run
Correct!!!
/challenge/run is an absolute path, invoked from the right directory!
Here is your flag:
```
## What I learned

## Reference
The video given under the pondering paths was the reference used
`https://youtu.be/b67Jq6IZ3U8?list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC`

# 6. Implicit relative paths,from/
The challenge was to invoke the flag using relative paths 

## My Solve
**Flag:** `pwn.college{IiDBfYEmvfDGY867KnIufan-GnL.QX5QTN0wCM0EzNzEzW}`
In this problem we need to be in the directory where the /challnge/run is present then use the relative path of it.
```
hacker@paths~implicit-relative-paths-from-:~$ /challenge/run
Incorrect...
You are not currently in the / directory.
Please use the `cd` utility to change directory appropriately.
hacker@paths~implicit-relative-paths-from-:~$ cd /
hacker@paths~implicit-relative-paths-from-:/$ challenge/run
Correct!!!
challenge/run is a relative path, invoked from the right directory!
Here is your flag:
pwn.college{IiDBfYEmvfDGY867KnIufan-GnL.QX5QTN0wCM0EzNzEzW}
```
## What I learned
Specifying a file depends on where the terminal prompt is located.
I learned what a relative directory is .
## Refernce 
The problem statement was the refernce used
```
Now you're familiar with the concept of referring to absolute paths and changing directories. If you put in absolute paths everywhere, then it really doesn't matter what directory you are in, as you likely found out in the previous three challenges.

However, the current working directory does matter for relative paths.

A relative path is any path that does not start at root (i.e., it does not start with /).
A relative path is interpreted relative to your current working directory (cwd).
Your cwd is the directory that your prompt is currently located at.
This means how you specify a particular file, depends on where the terminal prompt is located.

Imagine we want to access some file located at /tmp/a/b/my_file.

If my cwd is /, then a relative path to the file is tmp/a/b/my_file.
If my cwd is /tmp, then a relative path to the file is a/b/my_file.
If my cwd is /tmp/a/b/c, then a relative path to the file is ../my_file. The .. refers to the parent directory.
Let's try it here! You'll need to run /challenge/run using a relative path while having a current working directory of /. For this level, I'll give you a hint. Your relative path starts with the letter c
```
# 7.Explicit relative paths, from/
In this challenge we need to locate the flag using relative paths like `.\abc\efg`

# My Solve
**Flag:** `pwn.college{YGr0WEe_JZlTeJlLdnSIC7VtH8h.QXwUTN0wCM0EzNzEzW}`
In the given problem statement we need to locate the flag using relative path in a specific directory here it is the root directory
```
hacker@paths~explicit-relative-paths-from-:~$ /challenge/run
Incorrect...
You are not currently in the / directory.
Please use the `cd` utility to change directory appropriately.
hacker@paths~explicit-relative-paths-from-:~$ cd /
hacker@paths~explicit-relative-paths-from-:/$ ./challenge/run
Correct!!!
./challenge/run is a relative path, invoked from the right directory!
Here is your flag:
pwn.college{YGr0WEe_JZlTeJlLdnSIC7VtH8h.QXwUTN0wCM0EzNzEzW}
```
## What I learned
Representing relative paths


## Reference
The problem statement was the reference used
```
Previously, your relative path was "naked": it directly specified the directory to descend into from the current directory. In this level, we're going to explore more explicit relative paths.

In most operating systems, including Linux, every directory has two implicit entries that you can reference in paths: . and ... The first, ., refers right to the same directory, so the following absolute paths are all identical to each other:

/challenge
/challenge/.
/challenge/./././././././././
/./././challenge/././
The following relative paths are also all identical to each other:

challenge
./challenge
./././challenge
challenge/.
Of course, if your current working directory is /, the above relative paths are equivalent to the above absolute paths.
```

# 8.Implicit Relative path

 ## My Solve
 **Flag:** `pwn.college{ME62xGXIHnobqjuIYUETwN6Hn9i.QXxUTN0wCM0EzNzEzW}`
In the problem we  need to invoke the file to acces the flag
```
hacker@paths~implicit-relative-path:~$ /challenge/run
Incorrect...
You are not currently in the /challenge directory.
Please use the `cd` utility to change directory appropriately.
hacker@paths~implicit-relative-path:~$ cd /challenge
hacker@paths~implicit-relative-path:/challenge$ ./run
Correct!!!
./run is a relative path, invoked from the right directory!
Here is your flag:
pwn.college{ME62xGXIHnobqjuIYUETwN6Hn9i.QXxUTN0wCM0EzNzEzW}
```
## What I Learned
/ =Finding the file
./ = acessing the file from current directory

# 9.Home sweet home
The challenge is to find the flag where the argument is an absolute path with 3 characters or less

## My Solve
**Flag:** `pwn.college{YKu-o28NOfYG0JDJPGz7eiBV-zv.QXzMDO0wCM0EzNzEzW}`
In the given problem statement /challenge/run reads the flag when the argument contains an absolute path with three charcters or less
```
hacker@paths~home-sweet-home:~$ /challenge/run ~/j
Writing the file to /home/hacker/j!
... and reading it back to you:
pwn.college{YKu-o28NOfYG0JDJPGz7eiBV-zv.QXzMDO0wCM0EzNzEzW}
```
## What I learned
Use of `~` to expand in the absolute path
