Follow the steps below to go through the initial installation and setup of Proxmox VE

***

## Installation
1. Boot system with Proxmox Install USB Drive
2. Select Install Proxmox VE
3. Agree to EULA
4. Confirm Target Disk is internal SSD
5. Set root password & provide email address for server to send any notifications
6. Set the Management Interface to the wired NIC
7. Set hostname to `xxxxx.xxxxx.local`
8. Provide a static IP Address & Netmask
9. Configure your gateway & DNS server, if not auto detected
10. Remove USB Drive and wait for reboot
11. Visit the `<https://Static_IP_Address:8006>`
12. Login
13. Ack Subscription warning

***

## LVM Deletion (Single Drive Setup)
1. Select Datacenter > Storage
2. Select "local-lvm"
3. Click Remove

1. Select Node
2. Click >_Shell
3. `lvremove /dev/pve/data`
4. Confirm
5. `lvresize -l +100%FREE /dev/pve/root`
6. `resize2fs /dev/mapper/pve-root`

***

## Allow for storage of everything
1. Datacenter > Storage
2. Slect "local"
3. Click Edit
4. Click Drop Down
5. Select all options, by default only ISO image / Container Template / VZDump backup file are selected
6. Click Okay

***

## Updating LXC CT Templates
1. Click >_Shell
2. `pveam update`

## Updating PVE
1. Click >_Shell
2. `apt-get update`
3. `apt-get dist-upgrade`

***

## Stop laptop from sleeping
1. Select Node
2. Click >_Shell
3. `nano /etc/systemd/logind.conf`
    
```
\\ Uncomment
    HandleLidSwitch=suspend
\\ Change
    suspend to ignore
\\ Uncomment
    HandleLidSwitchExternalPower=suspend
\\ Change
    suspend to ignore
\\ Uncomment 
    HandleLidSwitchDocked=ignore
\\ Save (Ctrl-O, Enter, Ctrl-X)
    systemctl restart systemd-logind.service
```
	
## Make screen sleep
1. While still in the Shell
2. `nano /etc/default/grub`

```
\\ Update line 
    GRUB_CMDLINE_LINUX="" to GRUB_CMDLINE_LINUX="consoleblank=300"
\\ Save (Ctrl-O, Enter, Ctrl-X)
    update-grub
```
