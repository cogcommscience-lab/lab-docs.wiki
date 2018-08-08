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

```# tail -20 filename```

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

	```$ alias scom-marr='ssh huskey.29@scom-marr'```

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
