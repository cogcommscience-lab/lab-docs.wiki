# Lab Servers and Workstations

The lab has several servers and workstations. Their names and IP addresses are shown, below:

```
username@peloton.cse.ucdavis.edu			marr (Peloton head node)
169.237.107.49						miller (Lab workstation; LS-190346)
169.237.107.47						corkin (Lab workstation; LS-190345)
169.237.107.48						dennett (Richard's workstation)
//frey-nas.dss.ucdavis.edu/Huskey_Lab			hopper (Lab production server)
http://huskey-nas.dss.ucdavis.edu/Huskey-Scratch	gazzaniga (Lab backup server)
```

# Modifying Prompt
It can be hard to recognize what server you are connected to since each computer has an alphanumeric hostname. You can change that by modifying your bashrc file. This [how-to](https://vitux.com/how-to-customize-ubuntu-bash-prompt/) is particularly useful and shows all the different ways you can customize your profile to suit your individual needs. As just one example, here is what Richard uses.

1. Temporarily back up your PS1 settings in .bashrc. This helps you restore things should you make an error. The "DEFAULT" variable has all the information we need to recover our default prompt settings.

	```
	$ DEFAULT=$PS1

	$ cp ~/.bashrc ~/.bashrc.back
	```

2. Set the a new profile that makes it easier to understand what system you are working on:

	```
	$ PS1="\u@servername:\$ "

3. You'll see that the profile in your terminal has now changed. In this example, we've updated the `.bashrc` file on dennett.

	```
	rwhuskey@dennett:$
	```

4. Now you'll need to make this change permanent. To do that

	```
	$ nano ~/.bashrc
	```

5. Update the FIRST PS1 setting. In this example, we're updating the `.bashrc` file on dennett to match the above:

	```
	PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@dennett\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
	```

6. Close the terminal, and re-open. Changes should be applied. If you are unhappy, or made an error, just restore from `.bashrc.back`. Otherwise

	```
	rm ~/.bashrc.back
	``` 

7. If you want these changes to apply to tmux sessions do the first make a `.tmux.conf` file in your `home` directory and add:

	```
	set -g default-terminal "screen-256color"
	```

NB: If you make an error when testing your configuration settings, just run: `PS1=$DEFAULT`

# How to Mount the lab storage server (hopper)

For [Ubuntu:](https://wiki.ubuntu.com/MountWindowsSharesPermanently)

1. Open a terminal

2. Add the following line to `/etc/fstab`

	```
	$ sudo nano /etc/fstab
	//frey-nas.dss.ucdavis.edu/Huskey_Lab /mnt/ccsl_nas cifs credentials=/home/REPLACEWITHYOURUSERNAME/.smbcredentials,domain=ad3,vers=1.0,iocharset=utf8,sec=ntlm 0 0
	
	NB: On later releases of Ubuntu, you may need to add this, instead
	
	$ sudo nano /etc/fstab
	//frey-nas.dss.ucdavis.edu/Huskey_Lab /mnt/ccsl_nas cifs credentials=/home/rwhuskey/.smbcredentials,domain=ad3,vers=1.0,iocharset=utf8 0 0
	```

3. In your `home` directory make a smbcredentials file. It should only include your username. Do NOT add password as this is insecure on a system with multiple sudoers. You will be prompted for your Kerberos password when trying to mount the server.

	```
	$ nano ~/.smbcredentials
	
	username=YOURKERBEROSID
	```

4. Make it so that no one but you has access to that file

	```
	$ chmod 600 ~/.smbcredentials
	```

5. Mount the share. It should now mount on startup

	```
	$ sudo mount -a
	```

For MacOS:

1. Connect to [OpenVPN](https://www.library.ucdavis.edu/wp-content/uploads/vpn-clients/UCD-VPN-Instructions-Mac.pdf)

<img src="pictures/Lab_servers_image1.png" width="300px" height="250px">

<img src="pictures/Lab_servers_image3.png" width="300px" height="250px">

2. Open Finder -> Connect to vpn.dss.ucdavis.edu

<img src="pictures/Lab_servers_image2.png" width="200px" height="400px">

3. Type in `cifs://AD3;<your Kerbose ID>@frey-nas.dss.ucdavis/Huskey_Lab`

<img src="pictures/Lab_servers_image5.png" width="300px" height="200px">

And then hit Connect

4. Type in your KerboseID password and hit connect

<img src="pictures/Lab_servers_image4.png" width="400px" height="200px">

5. Then you can access the server through sidebar

6. Go to System Preferences -> Users&Groups -> Login Items

7. Hit '+' button and then navigate to 'frey-nas.dss.ucdavis.edu/Huskey_Lab'

	Then hit 'Add'

<img src="pictures/Lab_servers_image6.png" width="600px" height="400px">

8. Click the checkbox next to the item 'Huskey_Lab'

	Your mac will connect to the server upon reboot

 
# How to access the lab backup server

NB: Only Richard has access to this

Navigate to http://huskey-nas.dss.ucdavis.edu/Huskey-Scratch

Username: AD3\rwhuskey
Password: Kerberos Password

# Roles

User/group permissions are handled via [Roles](https://roles.dss.ucdavis.edu/).

# For [Synology Drive](https://www.synology.com/en-global/knowledgebase/DSM/help/SynologyDriveClient/synologydriveclient) Backups

NB: Only Richad has access to this

	Fully Qualified Domain Name (FQDN): ls-190473-com-s.ou.ad3.ucdavis.edu
	Domain (use this for Synology Drive): huskey-nas.dss.ucdavis.edu
	IP Address: 169.237.107.18
	
	Username: AD3\rwhuskey
	Password: Kerberos Password

# Connect to UCD Library from off Campus

You will need a VPN to access the UCD Library from an off campus location:

)1. Install and connect using a [VPN](https://www.library.ucdavis.edu/service/connect-from-off-campus/#desktops-notebooks-1)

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

# OpenVPN for Linux

1. Follow the instructions at this website: https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux

2. Download the OpenVPN DSS (UCD) client, requires Duo: https://vpn.ls.ucdavis.edu The client might be called a "user-locked profile". That is fine, just use whatever is appended with .ovpn in step 3

3. Run the client from the CLI by following the instructions here: https://openvpn.net/vpn-server-resources/connecting-to-access-server-with-linux/

## Some helpful commands:

* Start a session `openvpn3 session-start --config client.ovpn`
* End a session `openvpn3 session-manage --disconnect --config $'client'.ovpn`

## UC Davis Listserves:

1. cmnsenatefaculty@ucdavis.edu: This email list is used for reaching out to Senate faculty members.  This is the primary list that we use for personnel matters as well as announcements that only pertain to senate faculty.
2. cmnacademics@ucdavis.edu: This email list has all departmental faculty personnel (senate faculty, continuing and pre-six lecturers), and is used to announce events open to the general department personnel and for broad announcements, such as building facilities issues or general campus updates. Temporary affiliates such as post-docs and visiting scholars will also be added to this list.
3. cmngrads@ucdavis.edu: This is the email list that we use to send messages to our graduate students.  Senate faculty members are also subscribed to this list and they will also receive emails sent to this list. Graduate students, if you want to send a message to all in the department, please send it to Stephanie for distribution.
