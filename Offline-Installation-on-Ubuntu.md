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

* Download LXC and its dependencies:
```
apt-get --print-uris --yes install lxc | grep ^\\' | cut -d\\' -f2 | xargs wget
```

* Download rapidftr-x.y.deb from the [[Releases]] page

## Copying to a CD or USB

* Copy all the downloaded deb files from above two steps (including rapidftr-x-y.deb) to a CD or USB and distribute it

## In the Target Ubuntu NetBook

In the target netbook, now RapidFTR can be installed even without any internet connectivity.

* Install LXC and its dependencies
```
dpkg -i *.deb
```

* Now Install the RapidFTR deb:
```
sudo dpkg -i rapidftr-x.y.deb
```
## For Server to Server Synchronization

Refer "Security bits for deploying RapidFTR during server to server synchronisation" under [Server To Server Sync](https://github.com/rapidftr/RapidFTR/wiki/Server-to-Server-synchronization)

More information is available in the [Google Groups Thread](https://groups.google.com/d/msg/rapidftr/Qt7_BouzKyk/A4wg1L060OUJ)