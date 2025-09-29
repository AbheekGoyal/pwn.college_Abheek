# _Comprehending Commands_

# 1.Cat: not the pet, but the command!
In this challenge `cat` command was introduced

## My Solve
**Flag:** `pwn.college{0IgfSmF-ctrw2fw7E3cox2TcJoz.QXxcTN0wCM0EzNzEzW}`

In the problem statement on using the command `cat` with argument flag the flag displays
```
hacker@commands~cat-not-the-pet-but-the-command:~$ cat flag
pwn.college{0IgfSmF-ctrw2fw7E3cox2TcJoz.QXxcTN0wCM0EzNzEzW}
```

## What I Learned
I learned that the `cat` command concatenate, display files.

## Refernce
The problem statement was the reference used
```
One of the most critical Linux commands is cat. cat is most often used for reading out files,
like so:

hacker@dojo:~$ cat /challenge/DESCRIPTION.md
One of the most critical Linux commands is `cat`.
`cat` is most often used for reading out files, like so:
cat will concatenate (hence the name) multiple files if provided multiple arguments. For example:

hacker@dojo:~$ cat myfile
This is my file!
hacker@dojo:~$ cat yourfile
This is your file!
hacker@dojo:~$ cat myfile yourfile
This is my file!
This is your file!
hacker@dojo:~$ cat myfile yourfile myfile
This is my file!
This is your file!
This is my file!
Finally, if you give no arguments at all, cat will read from the terminal input and output it.
 We'll explore that in later challenges...

In this challenge, I will copy the flag to the flag file in your home directory (where your
shell starts). Go read it with cat!One of the most critical Linux commands is cat. cat is most
often used for reading out files, like so:
```

# 2. Catting Absolute Paths
In this challenge the `cat` command was invoked to access the flag file through its absolute path
## My Solve
**Flag:**  `pwn.college{gLFnq_szlpQ8Z5pSp1G4mWxZ5U2.QX5ETO0wCM0EzNzEzW}`
The flag is accessed here on using the cat command to read the flag file 
```
hacker@commands~catting-absolute-paths:~$ cat /flag
pwn.college{gLFnq_szlpQ8Z5pSp1G4mWxZ5U2.QX5ETO0wCM0EzNzEzW}
```
## What I learned
Using the cat command

# 3.More Catting Practice
In this challenge the flag was located in a specific directory and the constraint was to 
access the flag file without changing the directory.

## My Solve
**Flag:** `pwn.college{8wIwQjMlHdwE0Xhtioz-BGxecej.QXwITO0wCM0EzNzEzW}`

```
hacker@commands~more-catting-practice:~$ cat /usr/share/dbus-1/flag
pwn.college{8wIwQjMlHdwE0Xhtioz-BGxecej.QXwITO0wCM0EzNzEzW}
```

## What I learned
using cat command

## Reference
The problem statement was the refernce used

# 4.Grapping for a needle in a haystack

