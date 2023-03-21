Access the AWS Academy Learner Lab Console:  
Launch a Ubuntu 22.04 Free-Tier Instance  
t2 micro  
default instance details  
Create a key and save it to xubuntulan  

Wireguard Install (on xubuntu-lan + AWS-Ubuntu):  
`sudo apt-get update`  
`sudo apt-get install wireguard`  

Keypair:  
SSH in to the AWS Ubuntu instance with key.  
Type `sudo -i` to switch to the root user.  
Navigate to the /etc/wireguard directory using the command `cd /etc/wireguard/`.  
Type `wg genkey` to generate a private key for the Ubuntu instance.  
Save the private key by typing `wg genkey > privatekey` and hit Enter.  
Type `wg pubkey < privatekey > publickey` to generate the public key and save it.  

Wireguard Config:  
Wireguard interface set:  `sudo ip link add wg0 type wireguard`  
Wireguard add IP: `sudo ip addr add 10.0.101.1/32 dev wg0`  
Set key: `sudo wg set wg0 private-key /etc/wireguard/privatekey listen-port 51900`  
Wireguard up: `sudo ip link set wg0 up`  

For Xubuntu do same but change IP to 10.0.101.2/32

Set peers:

AWS-Ubuntu:  
copy text of public xubuntu-lan public key (example pubkey below) on aws paste the key in.  
`wg set wg0 peer CHOgWp7S4aBVvdk/8pYac9nfTYqvjWTVJLnupOHaulM= allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`

XUbuntu:  
copy text of aws wireguard public key  on xubuntu-lan do the same (example pubkey below)  
`wg set wg0 peer tBsGnPUqj7LaB9xZBrJ4905I6Rj0qioINpUagBW0418= allowed-ips 10.0.101.1/32 endpoint ec2-3-88-197-168.compute-1.amazonaws.com:51900` 

Inbound Rules on AWS:  
Edit the security group you assigned to your ubuntu instance  
Add Custom Inbound UDP rule to allow port 51900  
Add ICMP Inbound Rule to allow (if it doesn’t exist already)  

Save Configs on both machines:  
`wg showconf wg0 | tee /etc/wireguard/wg0.conf` - This will take the current wireguard config for wg0 and save it as a config file  

Edit wg0.conf to add IP addr:  
Change in VI: `Address = 10.0.x.x` under Interface  

Tests:  
SSH from AWS to Xubuntu  
Install and configure apache on AWS-Ubuntu and have it listen on port 8080  
xubuntu-lan to aws-peer over an arbitrary port  
AWS-Ubuntu to web via xubuntu-lan forwarding  
From AWS-Ubuntu - curl to a web server inside the SEC-440 network  