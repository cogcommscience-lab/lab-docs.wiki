# Introduction

This page includes a non-exhaustive list of shell commands that you might find useful. It was originally compiled by Michael 
Mangus, but has been added to over the years. If there is something you are trying to do in a terminal shell, this is a great 
place to start looking for tips.

## How to multiply a terminal session

Tmux is a great resource. It keeps a terminal session active, even if you flip the lid closed on your laptop. This is great if 
you are trying to run an analysis on a remote machine. Also lets you set up a session and keep it configured just the way you 
like it. There are a number of ways you can customize a tmux session, but the basic commands to start one are:

```$ tmux new-session -t sessionname```

If you close your terminal, you can always reattach to the tmux section:

```$ tmux attach -t sessionname```

The tmux session will persist until you (a) turn off the machine where you initiated the session (e.g., the remote machine), 
or (b) kill the session. To kill a session, enter:

```$ tmux kill-session -t sessionname```

## How to monitor system resources

If you want very detailed information about system load, all the processes running, their PID, etc, run:

```$ top```

That said, the `top` command consumes system resources. So, if you are running a big analysis, this might not be a great idea. 
If you want a quick look at load averages, then run:

```$ uptime```

## How to quickly read parts of text files

By default, you can only read the first ten lines of a file. You can change the number of lines displayed by specifying a 
number option.

```$ head -20 filename```

You can do the same for the last n lines of a file.

```$ tail -20 filename```

## How to connect to various lab machines

You will connect using the secure shell protocol, SSH. SSH encrypts all traffic and requires authentication. We are not 
running an FTP server; if you need to transfer files, use the secure copy command, 'scp' (see explanation below). To ssh into 
a system, just open a terminal and execute:

```$ ssh username@machineipaddress```

NOTE: You will need to be connected to the VPN to ssh into remote machines (unless you are doing this from a lab workstation).

You will be prompted for your password. This can get annoying after a while. The better solution is to use cryptographic 
keypair. Authentication for these servers is handled by using cryptographic keypairs. Your public key is stored on the 
server. The public key matches exactly one private key, which is stored on your laptop and should never be shared with anyone. 
When you attempt to login, the server checks whether your private key on your personal computer matches one of the public keys 
for your user on the server. You will not be prompted for a password.

### How to setup a crypto keypair

This assumes you have never generated an RSA keypair for your system. If you have, you can skip to step 3.

1. Create the RSA keypair

	```$ ssh-keygen -t rsa```

2. Store the Keys and Passphrase

	Once you have entered the Gen Key command, you will get a few more questions:

	```Enter file in which to save the key (/home/username/.ssh/id_rsa):```

	You can press enter here, saving the file to the user home directory

	```Enter passphrase (empty for no passphrase):```

	You do NOT have to enter a passprhase. This is basically an extra password on top of your key. If you do NOT want to enter a 
passphrase, just press "enter" on your keyboard. You will be prompted to enter the passprhase again. If you did not enter a 
passphrase, just hit "enter" again on your keyboard. You'll get an output telling you what happened.

	The public key is now located in `/home/username/.ssh/id_rsa.pub.` The private key (identification) is now located in 
`/home/username/.ssh/id_rsa.`

3. Copy the public key

	Now it is time to place your public key on the remote machine. You'll want to do this by copying your public key to the remote 
machine's authorized_keys file. This is simple:

	```$ ssh-copy-id username@machineipaddress```

	You will get a message asking you if you want to add the key. Type `yes`

	You can now ssh into a system without entering your password.

If you get stuck, [here is a great guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)

### How to add a shortname for a remote machine

It can get pretty difficult to remember a remote machine's IP address. So, you can give the remote machine a shortname. This 
makes it easier to ssh into a remote machine. This is simple:

1. Change to the `/etc` directory

	```$ cd /etc```

2. Use a text editor to add IP address information. This example uses the `nano` text editor.

	```$ nano hosts```

3. Add the IP addressess for the remote machines. You'll want to add these IPs BELOW the IP address for your local machine 
(probably something like 127.0.0.1). You'll want to start adding IPs on line 3. IP addresses for lab systems are:

```
128.146.45.245  scom-marr (Unity cluster)
128.146.241.19  scom-miller (Lab workstation)
128.146.241.17  scom-corkin (Lab workstation)
```

### How to add ssh aliases to make getting into remote systems even easier

A ssh alias makes it even faster to connect to a remote machine. To set one up:

1. Edit the hidden `.bash_aliases` file in your home directoury. This example uses the `nano` text editor.

	```$ nano ~/.bash_aliases```

2. In the file, write a new line for each alias, e.g.,

	```alias scom-marr='ssh name.#@scom-marr'```
	```alias scom-corkin='ssh localusernameoncorkin@scom-corkin'```

3. Restart `.bash_aliases`

	```$ source ~/.bash_aliases```

4. You can now ssh into systems simply by entering, e.g.,

	```$ scom-marr```

### How to do x-forwarding

Now that you have this set up, lets say you just did an analysis on Unity, and you want to have a look at the results. You could copy the data from Unity to 
your local workstation, but that is slow and a pain. Or, you could use x-forwarding to run some simple graphics programs that 
rely on x.

The first step is to ssh into Unity with x-forwarding

```$ ssh -Xc arcfour scom-marr```

NOTE: the `-Xc` flag starts x-forwarding for your ssh session, `arcfour` is a form of compression so that graphics load 
quickly (but tradeoff quality - if quality and not speed matters, don't use `arcfour`)

You can now call programs that rely on x. For example, fsl (and its various viewers):

```$ fsl```


# A Crash Course in a Shell

The text-based environment you'll use to interact with remote machines is called a shell. There are many different programs. 
By default, Ubuntu and macOS use the `bash` shell. The next section explains some core shell concepts before providing a 
non-exhaustive list of shell commands.

## Core Concepts

### Commands and their flags/arguments

Your input to the shell takes the general form:

```$ command -flags arguments```

where command is some program installed on the system, -flags are single letters which modify command behavior, and arguments 
are one or more objects to be accessed or modified by the command. Flags are generally needed for specialized uses of a 
command. Arguments are not required for all commands, but when they are, they are most often the paths to files. For example:

```$ ls -lh /home/username```

`ls` is a command to list files in a directory (see below)
`-lh` tells the ls command to include more detailed information and use human-readable filesizes (see below)
`/home/username` tells ls which directory to list files for, in this case, files in the home directory for username

NOTE: for certain programs, some flags are introduced with -- instead of - and are written out in words instead of individual 
letters.

### An Important Note on How Commands Work

All paths are interpreted relative to the current working directory, where all directories branch from the filesystem root, 
`/`. If you are working in `/home/username`, running `command x` and `command /x` are not equivalent. In this example, 
`command x` runs a program in your current working directory whereas `command /x` runs a prgram in the `/x` directory.

As an alternate example... If you are working in `/home/username command x` and `command /home/username/x` are equivalent.

## A smattering of useful commands

0. man [command] – MANual for the given command. This is the 0th on the list because it is the most useful command out there! 
If you're ever confused about how to use some command (lets say `chown,` which I mention briefly below) then just do something 
like:

	```$ man chown```

1. `pwd` -- Print Working Directory i.e. return the path of the current directory. Doesn't take an argument.

2. `ls (-lh) [directory]` -- LiSt contents i.e. return a list of all files and directories inside the specified directory. If 
no directory is specified, it uses the current directory (equivalent to running `ls .`, see below). `-l` (Long) gives info on 
ownership, permissions, file size, and modification time. `-h` (Human-readable) prints filesizes with MB/GB/TB as appropriate 
for that file (default behavior doesn't vary the unit of measurement).

3. `cd [directory]` -- Change Directory to the one specified. Recalling that paths are interpreted based on the working 
directory, note that `cd /etc` and `cd etc` are different (unless you are currently working in `/`, which you generally 
shouldn't). 

4. `cp (-r) [file1] [file2]` --CoPy file1 to file2. If file1 is a directory, you must specify `-r` (recursive) to copy all of 
its contents. 

5. `mv [file1] [file2]` --MoVe file1 to file2. If you need to rename a file, use mv, as in:

	```$ mv old_name new_name```

6. `df (-h) and du (-h)` – No idea what these are supposed to stand for, but you can list the filesystem usage (% of space 
used, etc) for all mounted filesystems using `df -h`. You can also calculate the size of a directory particular and all its 
children using `du -h [directory]`. 

7. `top` – Shows stats about memory and CPU usage, and the programs which are consuming the most resources. Doesn't take an 
argument.

8. `locate [keyword]` – Used to locate a file within the filesystem whose location is unknown. If you have just installed 
something, it will not be indexed for searching yet; run 'sudo updatedb' to index it. 

9. `ps (-ef)` -- ProceSes i.e. returns the processes currently running on the system which are owned by your user. `-e` 
returns processes owned by all users, while `-f` returns more detailed information. I suggest using `-ef` to get the most 
relevant information. Doesn't take an argument. Most useful in conjunction with grep, explained next.

10. `grep [keyword] [file1]` – search file1 for keyword and return any matching lines. Specifying a file is optional; more 
often, grep's input is a pipe from another command (see details on how to use pipes below), as in:

	```$ ps -ef | grep python```

	This line will (a) run `ps -ef` and (b) use the output of `ps -ef` as input to grep, searching the list of all active 
processes for one with 'apache' as part of the name. 

11. `|` - The above is just one exampe of using a pipe `|` command. You can make complex arguments. For example, lets say you 
wanted to count the number of dicom files in the directory you are working in. You could do this with:

	```$ ls -l | grep "dcm" | wc -l```

	Here, `ls -l` lists all files in the working directory, `grep "dcm" searches that output for any that include dcm, and 
`wc -l` counts the number of lines. Together, this would tell you how many dicoms are in a working directory.

12. `rm [file1]` -- ReMove the specified file. THERE IS NO "TRASH." IF YOU USE THIS COMMAND RECKLESSLY, THINGS WILL BREAK IN 
VERY UGLY WAYS. READ THE PARANOIA SECTION BELOW BEFORE YOU USE THIS COMMAND!


## Understanding permissions and sudo

### Permissions

All files stored on the system have access privileges (“permissions”) specifying who has access to read, write, or execute the 
file. You can see these by using ls -lh. For example, consider this output from a file named `library.txt` that I have saved:

```rwxr-xr-x 1 huskey_admin huskey_admin 246k Nov 13 2016 library.txt```

Permissions depend on the owner (a particular user) and the group (a group of users). These are the 3rd and 4th columns in the 
output from `ls -lh'. Here, we can see the file is owned by the user `huskey_admin` and the group `huskey_admin` (all users 
are part of a group named after their username which is the default group ownership for their personal files). 

The first column of r's, -'s, w's and x's shows the permissions. The first character represents that this file is a not 
directory (d if it is, - if not). The next set of three characters shows that file is Readable, Writeable, and Executable by 
its owner (huskey_admin). The next set of three shows that it is readable and executable, but not writeable, by other members 
of the specified group (also huskey_admin).  The final set of three shows that it is readable and executable, but not 
writeable, by "others" – that is, users who are neither the owner nor a member of the group.

If you need to change ownership, use the command `chown [user]:[group] [file]` as in:

```$ chown nobody:nogroup library.txt```

To change user ownership:

```$ chown nobody library.txt```

If you need to change permissions, use the command `chmod [permissions] [file]` as in:

```chmod u+x script.py```

See 'man chmod' and 'man chown' for details on how to use these commands properly.

If you need to expand premissions for directory you didn’t create:

```sudo chmod a+rw somefile```

NOTE: If you are trying to change permissions or ownership of a directory, you will need to use the `-R` flag.

You may also find [this guide](https://www.wired.com/2010/02/modify_user_permissions/) helpful.


### Sudo

Ubuntu (and other Debian-type Linux distributions) do not have a `root` user account. Instead, root-level privileges are 
granted by use of the `sudo` (Super-User DO) command, which takes another command as its argument, as in:

```$ sudo nano /etc/some.config```

A user can run `sudo` only if that user is a member of the group `sudo` (new lab members are not). When you run a command with 
`sudo` for the first time in a session, you will be prompted for your password. There is no separate `sudo` password – just 
the regular password for your account. **Subsequent uses of 'sudo' in the same session won't prompt again, so don't count on 
the password prompt as a safety net against doing something bad.**

# Using a Text Editor

There are some beefy command-line text editors, but they have a steep learning curve. If you want to upgrade your 
computer skills, I suggest you learn to use `emacs`. Others will virulently object that you should learn `vi` instead of 
emacs. Honestly, though, if you just want to edit a configruation file, use `nano`, as in:

```$ nano /etc/example.cfg```

Nano is the most self-explanatory and user-friendly editor available. The relevant commands are listed at the bottom of the 
screen. Read ^ as the control key. Note that “Write Out” = save. 

# Other Tips

1. If you want to run two commands serially, use `&&`, as in:

	```$ cd /home/ysername && ls -lh```

2. If you need to embed a command as an argument to a second command, enclose the embedded command inside a pair of grave 
accent marks (also known as backticks), as in:

	```$ ls -lh `locate authorized_keys` ```
