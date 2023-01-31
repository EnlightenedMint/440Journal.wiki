Reset CentOS 7 Root password:

`web01 did not have the correct password set, so a reset of the root password was needed for access`

Web01 was restarted and the e key was pressed so that the grub loader would be entered.

![image](https://user-images.githubusercontent.com/70814400/215352652-567e7ce9-7c5a-47dd-a64a-565d5e94128d.png)

`rhgb quiet` was searched for in the config and it was replaced with `init/bin/bash`

`ctrl+x` was entered once the change was made and the machine booted with a bash prompt.

`mount | grep root` was used to check the status of the root partition and perms were changed from ro to rw with `mount -o remount,rw /`

The partition was checked once more with `mount | grep root`

After the change was confirmed, the password was changed with `passwd root` and then `touch /.autorelabel`

Source: `https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/`

***
Setting up the networks:

vyOS adapters were changed to `Net 1 = WAN` `Net 2 = LAN`

vyOS password was changed with `set system login user [username] authentication plaintext-password [password]`

![image](https://user-images.githubusercontent.com/70814400/215357937-9b80ffb1-448e-4108-b315-2336f194fba9.png)

![image](https://user-images.githubusercontent.com/70814400/215623005-b820c3f5-de03-479e-b4c6-086d9af147da.png)


On the Xubuntu boxes, new admin accounts were created with useradd and usermod -aG sudo

Champuser was then deleted with sudo deluser champuser

Xubuntu WAN and LAN had their network adapters changed to the WAN and LAN respectively. 

Then the network settings were changed according to the network assignment spreadsheet.

![image](https://user-images.githubusercontent.com/70814400/215356148-1956c888-5b84-4a0d-bae5-b3e28885b935.png)


![image](https://user-images.githubusercontent.com/70814400/215356125-b989faf5-f495-4018-b756-e6968d256a39.png)

Connectivty was checked with the ping command to 1.1.1.1

![image](https://user-images.githubusercontent.com/70814400/215356645-0718580c-a5ae-44de-ad0d-b8b5d73a3126.png)

WEB01 networking:

Network adapter 1 was switched to LAN

Settings were changed with `nmtui` according to the network assignment spreadsheet

hostname was changed with `hostnamectl set-hostname my.new-hostname.server`

then the /etc/hosts file was modified with `sudo vim /etc/hosts`

![image](https://user-images.githubusercontent.com/70814400/215358278-a3e372d4-2229-44d8-b7e4-331277780278.png)


![image](https://user-images.githubusercontent.com/70814400/215358150-59869290-83c3-4f69-bacb-1851ab92d7e2.png)

---

APACHE INSTALL ON WEB: https://github.com/EnlightenedMint/TJ/wiki/Apache-Installation-and-Firewall-config
---

Port forwarding and 2FA: 

vyOS 1 + 2 - 

`set nat destination rule 5 description "HTTP to WEB01 v WAN"`
`set nat destination rule 5 destination port 80`
`set nat destination rule 5 inbound-interface eth0`
`set nat destination rule 5 protocol tcp`
`set nat destination rule 5 tranlation address 10.0.5.100`
`set nat des.... translation port 80`

![image](https://user-images.githubusercontent.com/70814400/215624387-5cad109e-2a0e-46a8-b182-1c88d6ddb950.png)

WEB01 2FA:

[Instructions for CentOS7](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7)

VRRP: 

https://docs.vyos.io/en/latest/configuration/highavailability/index.html