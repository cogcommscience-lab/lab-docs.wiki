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


