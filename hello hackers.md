# 1.Intro to Commands
The challenge was to invoke the first command on the bash script,
The command `whoami` was introduced.

## My solve
**Flag:** `pwn.college{MNyHrwtwx5laGLzKp-bdeH_SUfL.QX3YjM1wCM0EzNzEzW}`

In the problem it was given that on using the `hello` command the flag is provided
```hacker@hello~intro-to-commands:~$ whoami
hacker
hacker@hello~intro-to-commands:~$ hello
Success! Here is your flag:
pwn.college{MNyHrwtwx5laGLzKp-bdeH_SUfL.QX3YjM1wCM0EzNzEzW}
```

## What I learned
I leraned the use of first command `whoami`
Linux Commands are case sensitive.
The problem stated that use the hello command to get the flag

## References 
The problem statement was the refernce used
```Here, the user executed the whoami command, which simply prints the username (hacker) to the terminal. When the command terminates, the shell once again displays the prompt, ready for the next command.

In this level, invoke the hello command to get the flag! Keep in mind: commands in Linux are case sensitive: hello is different from HELLO.
```

# 2. Intro to Arguments
The challenge was about using commands and arguments.
The command `echo` was introduced.

## My solve
**Flag:** `pwn.college{cPmMMQJ0iVmOvWCFDfllq0mAZls.QX4YjM1wCM0EzNzEzW}`

In the given problem the hello command was used with the argument hackers to generate the flag
```
hacker@hello~intro-to-arguments:~$ echo Hello Hackers!
Hello Hackers!
hacker@hello~intro-to-arguments:~$ hello hackers
Success! Here is your flag:
pwn.college{cPmMMQJ0iVmOvWCFDfllq0mAZls.QX4YjM1wCM0EzNzEzW}
```

## What I Learned 
I learned the use of echo command.
I learned how to add arguments to commands.
The problem was to use the `hello` command with a specific arguument that would get the flag.

## Refernces
The problem statement provided was used as the reference
```
Let's look at echo with multiple arguments:

hacker@dojo:~$ echo Hello Hackers!
Hello Hackers!
hacker@dojo:~$

In this case, the command was echo, and Hello and Hackers! were the two arguments to echo. Simple!

In this challenge, to get the flag, you must run the
 hello command (NOT the echo command) with
 a single argument of hackers. Try it now!
```

# 3. Command History
The challenge was to check the command history.

## My Solve
**Flag:** `pwn.college{ElyrhFxJ0Z6FmIS0r-if2-yYBeu.0lNzEzNxwCM0EzNzEzW}`

```
hacker@hello~command-history:~$ the flag is pwn.college{ElyrhFxJ0Z6FmIS0r-if2-yYBeu.0lNzEzNxwCM0EzNzEzW}^C
```
The flag was given after pressing the the `up arrow` key once.

## What I learned 
I learned how to check command history,
By pressing , the `up` and `down` keys, I can jump see the commands alredy used.

## References
The problem statement was th erefernce:
```
You're going to type a lot of commands, and typing everything from
scratch can be annoying. Luckily, the shell saves a history of every command you invoke.

You can scroll through those saved commands with the up/down arrow keys,
and we'll practice that in this challenge.
This challenge will inject the flag into your history.
Bring up a terminal, hit the up arrow, and grab it!
In other challenges, the history will contain the log of the commands you've run,
so if you need to run a similar command again,
you can use the arrow keys to scroll through and find it!
```
