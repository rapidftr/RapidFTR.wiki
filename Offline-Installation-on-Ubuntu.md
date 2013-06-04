In some situations, we may need to install RapidFTR in places where there is no internet connectivity. Hence we need an offline installer package which can then be installed offline via a CD or USB drive.

#### NOTE: The instructions are more important than the attached code

## General Workflow:

* Create the package in a separate, Sys-Admin machine, with full access to internet
* Copy it to the field in a CD or USB or any other medium
* Install it on a Field Netbook, which does not have any internet connection

## Assumptions

* Ubuntu 12.04

## In the Sys-Admin machine

First step is to get all the dependencies (like CouchDB, Ruby, etc), and then to create the offline installer package.

### Download the External Dependencies

* Before you do anything, first download the necessary dependencies
* **Don't** use the RapidFTR folder for this
* Create a separate folder where you want to download all the dependencies, and run:
```
sudo apt-add-repository ppa:nilya/couchdb-1.3
sudo apt-get update
sudo apt-get --print-uris --yes install libxml2-dev libxslt1-dev build-essential git openjdk-7-jdk imagemagick openssh-server zlib1g-dev couchdb ruby1.9.3 | grep ^\\' | cut -d\\' -f2 > /tmp/dependencies.txt
wget -i /tmp/dependencies.txt
```
* Ensure that you now have a big bunch of deb files in this folder

### Create the Installer DEB

* Ensure that you've downloaded the dependencies separately first
* Make sure that gem installs do not install unnecessary documentation:(Skip if this fails)
```
echo "gem: --no-ri --no-rdoc" tee /etc/gemrc
```
* Now install some of the dependencies, just to generate the installer package:
```
sudo apt-get install ruby1.9.3 libxml2-dev libxslt1-dev build-essential git zlib1g-dev openssh-server
sudo gem install fpm
```
* Get the latest RapidFTR codebase from git:
```
git clone https://github.com/rapidftr/RapidFTR.git
cd Rapidftr
```
* Run the following command from the RapidFTR codebase to create the package:
```
sudo lib/tasks/ubuntu/package.sh
```
* This will copy all RapidFTR files into /usr/lib/rapidftr temporarily, and will create a "deb" file out of it
* "rapidftr-x.y.deb" should now be present in your current folder

## Copying to a CD or USB

Once the dependencies are downloaded and the installer package is created, they can now be copied over to any medium for distribution.

* Copy all the external dependencies that were downloaded in the first step
* Copy the rapidftr-x.y.deb which was generated in the second step

## In the Target Ubuntu NetBook

In the target netbook, now RapidFTR can be installed even without any internet connectivity.

* First install all the external dependencies:
```
sudo dpkg -i *.deb
```
* Then install the RapidFTR deb:
```
sudo dpkg -i rapidftr-x.y.deb
```

## Start/Stop/Restart RapidFTR server
```
sudo rapidftr-server start|stop|restart
```
## For Server to Server Synchronization

Refer "Security bits for deploying RapidFTR during server to server synchronisation" under [Server To Server Sync](https://github.com/rapidftr/RapidFTR/wiki/Server-to-Server-synchronization)
