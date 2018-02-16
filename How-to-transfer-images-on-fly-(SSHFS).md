Today, the typical workflow on donkey includes : 
- drive manually the car, the car recording the images and associated steering and throttle
- transfert the images and annotation back to a laptop/desktop/cloud to perform model training

We can merge those two steps to have continuous sync of data over the network and avoid to loss data.
To do that, we create a filesystem over the network with SSHFS.
SSHFS server would be the laptop/desktop, and client would run on our raspberry pi.

To do that, 
# On you mac
go there https://osxfuse.github.io/ and install SSHFS and FUSE packages

# On raspberry pi :

## Prepare raspberry
sudo apt-get install sshfs
sudo mkdir /mnt/sshfs
sudo chmod a+r+w /mnt/sshfs

## Prepare donkey
cd <donkey install dir>
rm -r -f data
ln -s /mnt/sshfs data

## Mount SSHFS 

### Manually 
sshfs <ipn>@<remote hostname>.local:<remote dir> /mnt/sshfs

### Automatically
to do