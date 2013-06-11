In some situations, we may need to install RapidFTR in places where there is no internet connectivity. Hence we need an offline installer package which can then be installed offline via a CD or USB drive.

#### NOTE: The instructions are more important than the attached code

## General Workflow:

* Create the package in a separate, Sys-Admin machine, with full access to internet
* Copy it to the field in a CD or USB or any other medium
* Install it on a Field Netbook, which does not have any internet connection

## Assumptions

* Ubuntu 12.04

### Download the External Dependencies

* **Don't** use the RapidFTR folder for this
* Create a separate folder where you want to download all the dependencies, and run:

* Download LXC:
```
apt-get download lxc
```

 **WARNING:** The following 2 artifacts are development snapshots, they may be unstable, use at your own risk.

* Download [rapidftr-x.y.deb](http://ec2-54-224-119-2.compute-1.amazonaws.com:8111/repository/download/bt21/latest.lastSuccessful/rapidftr_1.1_i386.deb)

## Copying to a CD or USB

* Copy the following to CD or USB
 
 * lxc_x.y.deb
 
 * rapidftr-x.y.deb

## In the Target Ubuntu NetBook

In the target netbook, now RapidFTR can be installed even without any internet connectivity.

* First install LXC on the NetBook:
```
sudo dpkg -i lxc_x.y.deb
```

* Now Install the RapidFTR deb:
```
sudo dpkg -i rapidftr-x.y.deb
```
## For Server to Server Synchronization

Refer "Security bits for deploying RapidFTR during server to server synchronisation" under [Server To Server Sync](https://github.com/rapidftr/RapidFTR/wiki/Server-to-Server-synchronization)