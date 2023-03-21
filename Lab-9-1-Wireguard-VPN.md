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
Type `wg pubkey < privatekey` to generate the public key and output it to the console.  

Wireguard Config:  
Wireguard interface set:  `sudo ip link add wg0 type wireguard`  
Wireguard add IP: `sudo ip addr add 10.0.101.1/24 dev wg0`  
Set key: `sudo wg set wg0 private-key /etc/wireguard/privatekey listen-port 51900`  
Wireguard up: `sudo ip link set wg0 up`  

For Xubuntu do same but change IP to 10.0.101.2/24  