## Overview

The [development VM](Using-a-VM-for-development) uses the vanilla [Ubuntu Precise 32 Vagrant box](http://files.vagrantup.com/precise32.box). The first time the Vagrant box is started (via `vagrant up`), [Chef](http://www.opscode.com/chef/) recipes are run to provision the VM with the RapidFTR dependencies (core software, CouchDB, RVM, Ruby, etc).

The advantage of this approach is that there is no need to create a special packaged box for RapidFTR and the Chef recipes can be easily updated in line with changes to the RapidFTR codebase (the Chef recipes are stored in the main RapidFTR repository). The disadvantage of this approach is that each person who uses the virtual machine has to download the RapidFTR dependencies (this is done automatically as part of the Chef provisioning).

This page contains instructions for creating and using a packaged VM (e.g. for use on a site that has limited / slow internet connectivity).

## Creating the packaged VM

1. Provision the virtual machine via the instructions on the [development VM page](Using-a-VM-for-development) up to and including the step to run `vagrant up` (the remaining steps will still need to be run by each person who uses the packaged box and should not be run to create the packaged box)
2. Run `vagrant package` to convert the provisioned VM into a packaged box. This will create a file called 'package.box'
3. Distribute the packaged box file ('package.box') to those who need to use it (e.g. copy it to a USB stick or upload it to a web server)

## Using the packaged VM

#### If the box is available on a web server:

1. Run `vagrant box add precise32 http://www.someserver.com/package.box` to register the box with Vagrant (replace http://www.someserver.com/package.box with the actual path to the box)

#### If the box is not available on a web server (e.g. it is on a USB stick, etc):

1. Copy the packaged box file to somewhere on your local file system and run `vagrant box add precise32 package.box` to register the box with Vagrant (you will need to include the path to 'package.box' if it is not in the current directory)

#### Then:

2. Follow the instructions on the [development VM page](Using-a-VM-for-development) but add a `--no-provision`  argument when running the `vagrant up` command (e.g. `vagrant up --no-provision`). You will need to add this argument whenever you run the `vagrant up` command to prevent the packaged box from being re-provisioned.