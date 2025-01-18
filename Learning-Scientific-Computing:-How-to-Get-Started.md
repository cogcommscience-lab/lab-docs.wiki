# Step 1: Bookmark Some Resources on the Wiki (5 minutes)

Over the years, Richard has tried to create useful details about scientific computing. These quick links on the lab wiki will really help you. You'll poprobably return to them regularly. Consider bookmarking them in your web-browser

* Scientific Computing Resources on the Wiki:
    * The wiki: Lab servers: https://github.com/cogcommscience-lab/lab-docs/wiki
    * Bash Commands: https://github.com/cogcommscience-lab/lab-docs/wiki/Shell-Basics
    * Lab Servers: Lab servers: https://github.com/cogcommscience-lab/lab-docs/wiki/Lab-Servers

# Step 2: Make an Account on the a Lab Workstation (5 minutes)

To to this, you will need to physically sit down in front of a lab workstation. Once there, follow these steps:

1. Wake the computer display by clicking a mouse button or pressing a keyboard key

2. If you've never signed into that workstation before, click "not listed"

3. Enter your kerberos ID

4. Enter your kerberos password

5. Follow the prompts (do not share your data to improve Ubuntu)

# Step 3: Mount the Lab Server on Your Lab Workstation (15 minutes)

It will probably be easiest for you to do this, for the first time, while physically sitting in front of the lab workstation. Simply follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Lab-Servers#for-ubuntu).

# Step 4: Practice Remote Access (2 Hours)

Once you've created an account, it is time to figure out how to access the lab resources from home. To do this, you'll need to have the LS IT VPN installed and configured. If you haven't done this already, here are instructions for how to do it on [Windows](https://lsit.ucdavis.edu/using-dss-vpn-windows) or [macOS)(https://lsit.ucdavis.edu/using-lsit-vpn-macintosh).

Once the VPN is installed, configured, and connected, complete these tasks:

## Task 1: Mount the Lab Server on Your Personal Computer

Follow these instructions for:

* [macOS](https://github.com/cogcommscience-lab/lab-docs/wiki/Lab-Servers#for-macos)
* [Windows](https://github.com/cogcommscience-lab/lab-docs/wiki/Lab-Servers#for-windows)

## Task 2: ssh Into Your Workstation

You’ll need to know the IP address of your workstation, You can find that on the lab wiki on the [lab servers](https://github.com/cogcommscience-lab/lab-docs/wiki/Lab-Servers) page.

Follow [these instructions](https://github.com/cogcommscience-lab/lab-docs/wiki/Lab-Servers) to ssh into your workstation.

## Task 3: Set up a Cryptographic Keypair 

Campus HPC has a [great tutorial](https://hpc.ucdavis.edu/faq/access-to-hpc#ssh-key) on this. Be SURE to make a passphrase.

## Task 4: Log Into Your Lab Workstation Using Your Cryptographic Keypair

Follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Shell-Basics#how-to-setup-a-crypto-keypair). NOTE: You’ve already done steps 1 and 2, so start at step 3.

## Task 5: Create a Shortname for Your Lab Workstation

Follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Shell-Basics#how-to-add-a-shortname-for-a-remote-machine)

## Task 6: Learn How to Use tmux

Follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Shell-Basics#how-to-multiply-a-terminal-session)

## Task 7: Learn How to ssh Into marr

Follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Peloton#server-details)

## Task 8: Learn How to scp Something From Your Local Computer to Your Remote Workstation

Follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Shell-Basics#transfering-files-with-scp)

Figure out how to tell if it worked (hint, you’ll need some basic bash commands like `$ cd` and `$ ls`)

## Task 9: Learn How to rsync Something From Your Local Computer to Your Remote Workstation

Follow [these steps](https://github.com/cogcommscience-lab/lab-docs/wiki/Shell-Basics#transfering-with-rsync)

Figure out how to tell if it worked (hint, you’ll need some basic bash commands like `$ cd` and `$ ls`)

## Task 10: Copy Your ssh Key to Your Lab workstation

You will need physical access to the workstation (i.e., be sitting in front of your workstation) to do this securely. Once in front of your workstation, follow [these steps](https://hpc.ucdavis.edu/faq/access-to-hpc#ssh-key). The reason you made a passkey is because anyone with sudo access (all lab users) can have access to your ssh key, which they can use to impersonate you (unless, you made a passkey and keep this secret).
