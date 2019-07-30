# Lab Servers and Workstations

The lab has several servers and workstations. Their names and IP addresses are shown, below:

```
128.146.45.245			scom-marr (Unity cluster)
128.146.241.19			scom-miller (Lab workstation)
128.146.241.17			scom-corkin (Lab workstation)
128.146.105.111			scom-dennett (Derby Workstation)
com-fs01.asc.ohio-state.edu	scom-hopper (Lab Production Server)
```

# How to Mount the Remote Lab Data Storage Servers

Steps:

1. Open a terminal and run

	`$ kinit name.#`

	Enter your password

2. Double check that server is not already mounted on root

	`$ cd /asc`

	If the above fails, server is not mounted. You will want to mount it by entering:

	`$ sudo mount -vv -o sec=krb5p,vers=4 com-fs01.asc.ohio-state.edu:/com01 /asc`

	If you can change into the server directory on root, then you will need to unmount it

	`$ sudo umount -f -l /asc`

	Then remount the server by following the commands above.

3. You can now access the lab server

	`$ cd /asc/huskey_group`

NB: If you ssh into scom-hopper, the mountable directories are at `/srv/com01`

# How to Establish a Constant Connection to scom-hopper

scom-hopper is secured using the Kerberos network authentication protocol. This protocol has two clocks: (1) a ticket timeout clock, and (2) a ticket renewal clock. The ticket timeout clock expires every 10 hours, while the ticket renewal clock expires every 12 days. Renewing a ticket does not require a password, and can simply be done by running `kinit -R` within a terminal. Issuing a new ticket requires a password, and is done by running `kinit name.#` from a termninal. Manually renewing tickets is a pain and risks interrupting server access. Follow these steps to get persistent server access:

1. From your home directory, run (be sure to update your name.#):

	```
	$ ktutil
	$ ktutil: addent -password -p name.# -k 1 -e rc4-hmac
	$ Password for name.#@ASC.OHIO-STATE.EDU:
	$ ktutil: wkt name.#.keytab
	$ ktutil: q
	```

2. Make a shell script that issues a new Kerberos ticket (again, update your name.#)

	```
	$ nano krb_keytab_renew.sh
	
	#!/bin/bash
	kinit name.# -k -t name.#.keytab
	```

3. Change the file permissions

	`chmod a+x krb_keytab_renew.sh`

4. Set a cron job. You'll want to specify the nano editor if this is your first time running cron (note, add text below at the bottom of the crontab file). Be sure to update the file path to your username.

	```
	$ crontab -e

	#
	# every hour process this
	#
	#be sure to be cognizant of the user directory with respect to user name

	0 * * * * /home/local_username/krb_keytab_renew.sh
	```

5. Check your work:

	```
	$ bash krb_keytab_renew.sh
	$ klist
	```

	Should return a ticket that expires in 10 hours. Run `klist` one hour later, to check that the expiration time updated.

NOTE: If you change your OSU password, you will need to update your password in step #1, above.	

# Connect from Wifi, or from off Campus

You will need a VPN to access the lab servers from wifi or from an off campus location:

1. Install and connect using a [VPN](https://www.library.ucdavis.edu/service/connect-from-off-campus/#desktops-notebooks-1)

The VPN does not support Linux, but there are [some clients](https://www.library.ucdavis.edu/service/connect-from-off-campus/vpn-questions-known-issues/) that seem to work. If you install the package, it is best to do it from the command line as you may need to install some extra packages. To do this, change into the directory where you downloaded the .deb file and run the following commands:

	`$ sudo dpkg -i pulse-9.1R1.x86_64.deb`

If you need to install dependencies, enter this command:


	`/usr/local/pulse/PulseClient_x86_64.sh install_dependency_packages`

You can run the VPN from a terminal, but this is not mandatory:

	`$ /usr/local/pulse/PulseClient_x86_64.sh -h vpn.library.ucdavis.edu -u <your kerberos id> -r Library`
