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
In this challenge `grep` command was introduced and with the help of it we need to find the flag

## My Solve
**Flag:** `pwn.college{IYkWtMM1seU-GYCAEcLgDt1qdTp.QX3EDO0wCM0EzNzEzW}`
The problem stated that the flag is located in /challenge/data.txt
The grep command was invoked to extract the flag.
```
hacker@commands~grepping-for-a-needle-in-a-haystack :~ $ grep pwn.college /challenge/data.txt
 pwn.college{IYkWtMM1seU-GYCAEcLgDt1qdTp.QX3EDO0wCM0EzNzEzW}
```
## What I learned
Grep command is used to search file for lines of text containning SEARCH_STRING and prints it to the console, it is more helpful when there is huge amount of data

## Reference
The problem statement was the reference used
```
Sometimes, the files that you might cat out are too big. Luckily, we have the grep command to search for the contents we need! We'll learn it in this challenge.

There are many ways to grep, and we'll learn one way here:

hacker@dojo:~$ grep SEARCH_STRING /path/to/file
Invoked like this, grep will search the file for lines of text containing SEARCH_STRING and print them to the console.

In this challenge, I've put a hundred thousand lines of text into the /challenge/data.txt file. grep it for the flag!

HINT: The flag always starts with the text pwn.college.
```
# 5.Comparing Files
In this challenge `diff` command was invoked to compare the two files
## My solve
**Flag:** `pwn.college{cPgmS87a9Cp5eu2KBtZxR8JfncI.01MwMDOxwCM0EzNzEzW}`
The problem stated that the text that is different in the two files id the flag, hence the `diff` command was invoked
```
hacker@commands~comparing-files:~$ diff /challenge/decoys_only.txt /challenge/decoys_and_real.txt
51a52
> pwn.college{cPgmS87a9Cp5eu2KBtZxR8JfncI.01MwMDOxwCM0EzNzEzW}
```
## What I learned
The `diff` command compares two files line by line and shows exactly what is different 
b/w them.
For example the in the above output 51a52 means add the following line after line 51 in 
the in the first file to match the second line.

# Refrence 
The prooblem statement was the refernce used

# 6.Listing files
The `ls ` command was introduced in the challenge.

## My Solve 
**Flag:** `pwn.college{g5XXUVdxXWQ1hEmiebYbiEmFJOo.QX4IDO0wCM0EzNzEzW}
`
In the problem statement the file run was named differently so to find the correct name `ls` command was invoked to list the contents of challenge.
```
hacker@commands~listing-files:/challenge$ ls 3838-renamed-run-23119 DESCRIPTION. md
hacker@commands~listing-files:/challenge$ cat 3838-renamed-run-23119 
#!/opt/pwn.college/bash 
echo "Yahaha, you found me! Here is your flag:" 
cat /flag
hacker@commands~listing-files:/challenge$ ./3838-renamed-run-23119 
Yahaha, you found me! Here is your flag: pwn.college{g5XXUVdxXWQ1hEmiebYbiEmFJOo.QX4IDO0wCM0EzNzEzW}
```
## What I learned
The `ls` command is used to list the contents 

## Reference 
The problem statement was the refrence used

# 7.Touching files
In this challenge `touch` command was introduced to create a blank file

## Mysolve
**Flag:** `pwn.college{YLDwDrTjDStXjnM2iPZHHZ-TW10.QXwMDO0wCM0EzNzEzW}`
The problem stateted that first create two files and then run /challenge/run to get the flag
```
hacker@commands~touching-files:~$ cd /tmp
hacker@commands~touching-files:/tmp$ touch pwn
hacker@commands~touching-files:/tmp$ touch college
hacker@commands~touching-files:/tmp$ ls
bin  college  hsperfdata_root  pwn  tmp.4mK6TfTSUV
hacker@commands~touching-files:/tmp$ /challenge/run
Success! Here is your flag:
pwn.college{YLDwDrTjDStXjnM2iPZHHZ-TW10.QXwMDO0wCM0EzNzEzW}
```
 ## What I learned
 The `touch` command is used to create a blank file in the current directory

 ## Reference
 The problem statement was the refernce used

 # 8.Removing Files
 The challenge was to remove a file and run the given path to access the flag
## My Solve 
**Flag:**`pwn.college{QURULaYWhomuzk6mO0lplny4ZPX.QX2kDM1wCM0EzNzEzW}`
In the given problem using the `rm` command mentioned file was deleted and to access the flag the absolute path was invoked

``` 
hacker@commands~removing-files:~$ rm delete_me
hacker@commands~removing-files:~$ ls
Desktop  d  f  j  k
hacker@commands~removing-files:~$ /challenge/check
Excellent removal. Here is your reward:
pwn.college{QURULaYWhomuzk6mO0lplny4ZPX.QX2kDM1wCM0EzNzEzW}
```
## What I learned
The `rm` command is used to delete/remove files

## Reference
The problem statement was the reference used.

# 9.Moving Files 
The challenge is to move the flag from one location to other

## My solve
**Flag:** `pwn.college{wPG5Q2s5HInMfihEYqQjYRoC2h5.0VOxEzNxwCM0EzNzEzW}`

In the given problem we need to move the flag file to /tmp/hack-the-planet, the run /challenge/check to access the flag file
```bash
hacker@commands~moving-files:~$ mv /flag /tmp/hack-the-planet
Correct! Performing 'mv /flag /tmp/hack-the-planet'.
hacker@commands~moving-files:~$ /challenge/check
Congrats! You successfully moved the flag to /tmp/hack-the-planet! Here it is:
pwn.college{wPG5Q2s5HInMfihEYqQjYRoC2h5.0VOxEzNxwCM0EzNzEzW}
```

## What I learned
The `mv` command is used to move files 
syntax: mv file filelocation to be moved

## References 
The problem statement was the refernce used.

# 10.Hiddden files
The challenge was to find the hidden files in which the flag is contained

## My solve
**Flag:** `pwn.college{ATw8Sk233z0Cgj4FQqLT8aisnie.QXwUDO0wCM0EzNzEzW}`
First the the directory was changed to root directory
Then the  `ls -a` command is first invoked to find the hidden files in the root directory , then the file name starting with flag was invoked
```
hacker@commands~hidden-files :~ $ cd / hacker@commands~hidden-files:/$ ls
bin dev lib libx32 nix root srv usr boot etc lib32 media opt run sys var challenge home lib64 mnt proc sbin
hacker@commands~hidden-files:/$ ls -a
boot lib mnt run challenge lib32 nix sbin
 .dockerenv dev lib64 opt srv .flag-13662157696940
 etc libx32 proc sys bin home media root Itmpl
usr var
hacker@commands~hidden-files:/$ cat /.flag-13662157696940 pwn.college{ATw8Sk233z0Cgj4FQqLT8aisnie.QXwUDO0wCM0EzNzEzW}

```

## What I learned
`ls -a` lists all the files including hidden files here -a is a flag 
file names starting with `.` are hidden files

## References The problem statement was the refernce used.


# 11. An epic filesystem quest
type what the challenge asks

## My solve
**Flag:** `pwn.college{helloworld}`

type in your solve and your thought process behind solving the challenge. Include as much as info as possible.. Use triple ticks for bash.
```bash
example triple ticks for bash
pwn.college{helloworld}
```

## What I learned
explain what you learned

## References 
Add any references or videos you used while solving the challenge.
# Challenge Name
type what the challenge asks

## My solve
**Flag:** `pwn.college{helloworld}`

type in your solve and your thought process behind solving the challenge. Include as much as info as possible.. Use triple ticks for bash.
```bash
example triple ticks for bash
pwn.college{helloworld}
```

## What I learned
explain what you learned

## References 
Add any references or videos you used while solving the challenge.
# Challenge Name
type what the challenge asks

## My solve
**Flag:** `pwn.college{helloworld}`

type in your solve and your thought process behind solving the challenge. Include as much as info as possible.. Use triple ticks for bash.
```bash
example triple ticks for bash
pwn.college{helloworld}
```

## What I learned
explain what you learned

## References 
Add any references or videos you used while solving the challenge.
# Challenge Name
type what the challenge asks

## My solve
**Flag:** `pwn.college{helloworld}`

type in your solve and your thought process behind solving the challenge. Include as much as info as possible.. Use triple ticks for bash.
```bash
example triple ticks for bash
pwn.college{helloworld}
```

## What I learned
explain what you learned

## References 
Add any references or videos you used while solving the challenge.
# Challenge Name
type what the challenge asks

## My solve
**Flag:** `pwn.college{helloworld}`

type in your solve and your thought process behind solving the challenge. Include as much as info as possible.. Use triple ticks for bash.
```bash
example triple ticks for bash
pwn.college{helloworld}
```

## What I learned
explain what you learned

## References 
Add any references or videos you used while solving the challenge.


