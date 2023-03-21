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