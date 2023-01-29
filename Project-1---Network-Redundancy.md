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

Words