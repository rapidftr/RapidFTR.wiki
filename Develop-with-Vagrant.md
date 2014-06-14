# Develop with Vagrant

Rather than installing and running RapidFTR directly on your workstation/laptop/what-have-you, you can develop using a virtual machine. This will get you up and running more quickly than trying to install the components yourself. Performance may be slower than if you run "native." We'd recommend starting with a VM and setting up RapidFTR natively only once you understand a bit about how the system works and only if you find the performance of the VM annoying.

The development VM is run using [Vagrant](http://vagrantup.com/), which uses [VirtualBox](https://www.virtualbox.org/). It should work regardless of the OS you're running (Mac OS X, Linux, or Windows) so long as you have VirtualBox installed.

Here are the instructions to get up and running.

* Install [VirtualBox (version 4.2 or above)](https://www.virtualbox.org/)
* Install [Vagrant (version 1.6 or above)](http://docs.vagrantup.com/v2/installation/index.html)
* Download RapidFTR Source Code:
 `git clone git://github.com/rapidftr/RapidFTR.git`
* Run `git submodule init && git submodule update`
* From the folder where you just cloned RapidFTR, run `vagrant up` to download and boot the VM.
  * Beware, the box file is large. It should only have to download once.
  * The first time `vagrant up` is run the [Chef](http://www.opscode.com/chef/) recipes will be executed to provision the VM, this may take a lot of time.
  * Once that command completes, the VM is running, headless, in the background.
* `vagrant ssh` to log into the VM. (You can do this from as many terminal windows as you like.)
* `cd /vagrant`
* `rails server`
* Once the Rails server is running on the VM the RapidFTR website can be accessed from the standard port via a web browser on the host machine (http://localhost:3000/)
* CouchDB is automatically started on the VM and does not need to be started manually. It can be accessed from the standard port via a web browser on the host machine (http://localhost:5984/).
* Shut down the server with Ctrl-C (or open a new terminal window, go to your working directory, and use `vagrant ssh` to open a new connection).

When you're finished working on RapidFTR for a bit, you'll want to shut down the box.

  * `vagrant suspend` will save the current running state of the machine. You can come back up from this with `vagrant resume`.
  * `vagrant halt` will shut down the machine. You can come back up from this with `vagrant up`.

If you want to trash the VM completely (and recover disk space), use `vagrant destroy`. After doing this you'll need to download the box again to run it again.
