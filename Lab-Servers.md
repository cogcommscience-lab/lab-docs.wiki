# Lab Servers and Workstations

The lab has several servers and workstations. Their names and IP addresses are shown, below:

```
username@peloton.cse.ucdavis.edu	marr (Peloton head node)
xxx.xxx.xxx.xx				miller (Lab workstation)
xxx.xxx.xxx.xx				corkin (Lab workstation)
xxx.xxx.xxx.xx				dennett (Derby workstation)
xxx.xxx.xxx.xx				hopper (Lab production server)
xxx.xxx.xxx.xx				TBD (Lab storage server)
```

<!--(# How to Mount the Remote Lab Data Storage Servers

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

NOTE: If you change your OSU password, you will need to update your password in step #1, above.	)-->

# Connect to UCD Library from off Campus

You will need a VPN to access the UCD Library from an off campus location:

1. Install and connect using a [VPN](https://www.library.ucdavis.edu/service/connect-from-off-campus/#desktops-notebooks-1)

The VPN does not support Linux, but there are [some clients](https://www.library.ucdavis.edu/service/connect-from-off-campus/vpn-questions-known-issues/) that seem to work. If you install the package, it is best to do it from the command line as you may need to install some extra packages. To do this, change into the directory where you downloaded the .deb file and run the following commands:

	$ sudo dpkg -i pulse-9.1R1.x86_64.deb

If you need to install dependencies, enter this command:

	/usr/local/pulse/PulseClient_x86_64.sh install_dependency_packages

You can run the VPN from a terminal, but this is not mandatory:

	$ /usr/local/pulse/PulseClient_x86_64.sh -h vpn.library.ucdavis.edu -u <your kerberos id> -r Library

# Connect to lab servers and make edits to https://communication.ucdavis.edu

You need a different VPN to connect to lab servers or to make edits to the department website. If you have a PC or Mac, this is easy. If Linux, a bit more involved. First thing you will need to do is navigate to the [DSS VPN](https://it.dss.ucdavis.edu/services/dss-vpn) website. Then, follow these steps:

1. If PC or Mac, follow the steps on the webiste. IFF Linux, follow the steps below:

2. In a web browser, go to https://vpn.dss.ucdavis.edu.

3. Enter in your KeberosID and KerberosPassphrase.

4. In the dropdown, select "Login" then press "Go".

5. Download your profile under connection profiles (user-locked profile). Save it to a known location.

6. On your computer, open System Settings, then open Network settings.

7. Click on the “Plus” icon in the lower-left corner. A prompt should appear.

8. In the interface dropdown, select VPN, then click “Create”. A new prompt should appear.

9. For the VPN type, check if “OpenVPN” is an option. If it is not an option (most likely), then follow these instructions:

	1. Close the Network settings windows.

	2. Open a terminal window.

	3. Enter:

	`$ sudo apt-get install openvpn network-manager-openvpn network-manager-openvpn-gnome`

	`$ sudo service network-manager restart`

	4. Refer to: https://help.ubuntu.com/community/NetworkManager if you need more help.

10. Now you need to create individuals files from the client.ovpn file you download:

	1. Make a directory called openvpn in your home directory

	2. Copy the client.ovpn file you downloaded into the openvpn you created.

	3. Optional: Keep an original copy of the file – call it client.ovpn.orig

	4. Open the client.ovpn file in a text editor.

	5. Create a file called ca.crt – copy the text between `<ca>` and `</ca>` from client.ovpn into this file.

	6. Create a file called client.crt – copy the text between `<cert>` and `</cert>` from client.ovpn into this file.

	7. Create a file called client.key – copy the text between `<key>` and `</key>` from client.ovpn into this file.

	8. Create a file called ta.key – copy the text between `<tls-auth>` and `</tls-auth>` from client.ovpn into this file.

	9. At this point, you should have at least 5 files in your openvpn directory: client.ovpn, ca.crt, client.crt, client.key, ta.key.

11. Now you need to modify the client.ovpn file:

	1. Open client.vpn with a text editor.

	2. Just before the ## —–BEGIN RSA SIGNATURE—– line add the lines:

	```
	ca ca.crt
	
	cert client.crt
	
	key client.key
	
	tls-auth ta.key
	```

	3. Save the file and exit the editor.

12. Restart your system.

13. Navigate to the Network Manager and create the VPN interface. For the VPN connection type, select: Import a saved VPN configuration. Click “Create”. Navigate to the openvpn directory that you created, select the “client.ovpn” file and click “Open”. This should import most settings into the next screen. 

14. In the Editing Connection window, most settings should have auto-populated.

	1. Connection name: change from client to DSS IT VPN

	2. Gateway must be imported already

	3. Type is: Password with Certificates ( TLS ) – this was also set for me

	4. Provide the username and password for VPN

		1. Username: YourKerberosID

		2. Password: YourKerberosPassphrase

	5. User certificate will be client.crt

	6. CA certificate will be ca.crt

	7. Private Key will be client.key

	8. Click on Advanced -> TLS Authentication Tab

	9. Key file will be ta.key

	10. Key Direction must be 1

15. Click save on all windows and close all windows.

16. Connect to the VPN by enabling it Network Manager.

17. You can now access lab servers or edit the department website (https://communicationedit.dss.ucdavis.edu/) from off campus.
