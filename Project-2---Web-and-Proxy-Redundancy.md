Web02:

Changed the network settings using the same steps as web01. Changed network settings according to sheet.

Installed Apache same as web01 but changed index site.

--

Added the OPT to both vyOS VMs:

![image](https://user-images.githubusercontent.com/70814400/217143031-c7b97bca-fb34-40b2-8fca-59696165ad2d.png)

VYOS 1:

![image](https://user-images.githubusercontent.com/70814400/217144269-974181a4-6dac-4f54-ad02-f8324e006735.png)

VYOS 2: 

![image](https://user-images.githubusercontent.com/70814400/217144299-f473f0f0-c540-431b-bf84-eef56cdf06bc.png)

![image](https://user-images.githubusercontent.com/70814400/217145087-965525eb-f2a7-4ae9-910e-f11a6cc49728.png)
-
![image](https://user-images.githubusercontent.com/70814400/217145749-07c3f235-c600-4945-88aa-a477a6726983.png)

![image](https://user-images.githubusercontent.com/70814400/217147025-ff41137d-189b-4199-8a69-dcdd8b1782ad.png)

--

Setting up the HA boxes:

Set up the networking using netplan on both boxes according to network sheet. Netplan instructions here: https://github.com/EnlightenedMint/TJ265/wiki/Docker-v--Ubuntu

Set up keepalive on the HA boxes:

https://www.learnitguide.net/2021/11/configure-ha-cluster-using-keepalived.html


***

Config Files:

VYOS 1: https://github.com/EnlightenedMint/440Journal/blob/main/VYOS1Proj2

VYOS 2: https://github.com/EnlightenedMint/440Journal/blob/main/VYOS2Proj2