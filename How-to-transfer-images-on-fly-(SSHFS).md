Today, the typical workflow on donkeycar includes : 
- drive manually the car, the car recording images and associated steering and throttle value
- transfert the images and annotation (as jpg and json files) back to a laptop/desktop/cloud to perform model training

We can merge those two steps to have continuous sync of data over the network and then saving time and avoiding losing data.

This recipe suggests to create a filesystem over the network with SSHFS.
SSHFS server would be the laptop/desktop, and client would run on our raspberry pi.

To do that, 
# On you desktop/laptop (tested with a macbook), install SSHFS.
(for mac : https://osxfuse.github.io/ and install SSHFS and FUSE packages)

# On raspberry pi :

## Prepare raspberry
```sh 
sudo apt-get install sshfs
sudo mkdir /mnt/sshfs
sudo chmod a+r+w /mnt/sshfs
```

## Prepare donkey
```sh
cd <donkey install dir>
rm -r -f data
ln -s /mnt/sshfs data
```

## Mount SSHFS 

### Manually 
sshfs <ipn>@<remote hostname>.local:<remote dir> <local dir>

### Automatically
We will use autofs to automatically mount sshfs partition between raspberry and a laptop/desktop.
To be effective, the configuration needs to know the ip address of your laptop/desktop, which is most of the time dynamically allocated by the network (DHCP). To overcome this issue, we use mdns (.local) name (require mdns support on raspberry and your laptop/desktop). 

#### Setting passwordless SSH connection to your laptop/desktop
(we use sudo here because autofs run as root)
  
##### Create your rsa key on your raspberry:
```sh
sudo ssh-keygen -t rsa
```
##### From your raspberry, transfert your pmublic key to your laptop/desktop (you will be asked for your laptop/desktop password):
```sh
sudo ssh-copy-id -i /root/.ssh/id_rsa.pub <remote username>@<remote machine>
```
##### Test that now, SSH connection from your raspberry to your laptop/desktop is not asking anymore your password.
```sh
sudo ssh <remote username>@<remote machine>
```
#### Install sshfs
```sh
sudo apt-get install sshfs
```
#### Install autofs
Install the package :
```sh
sudo apt-get install autofs
``` 
Edit the master configuration file :
```sh
sudo vi /etc/auto.master
```
Add the following line:
```
/net   /etc/auto.sshfs  uid=1000,gid=1000, --timeout=30, --ghost
```
Create a sshfs specific configuration file :
```sh
sudo vi /etc/auto.sshfs
``` 
Add the following lines:
```sh
<remote machine name> -fstype=fuse,port=22,rw,allow_other :sshfs\#<remote login>@<remote hostname/IP>\:<remote directory>
```

start/restart autofs :
```sh 
sudo service autofs restart
``` 

You should see now an new entry in your raspberry's /net directory :
```sh
ls /net
<remote machine name>
```

#### Debug autofs
Stop autofs service
```sh 
sudo service autofs stop
``` 
Start it manually in debug mode
```sh 
sudo automount -f -v
``` 



