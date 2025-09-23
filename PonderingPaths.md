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
In the problem statment it was givn that on executing the given program 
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

