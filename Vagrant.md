# Vagrant

Vagrant is a management interface for Virtualbox.  Using `vagrant up` in the app directory, we create a box that is identical to all developers.  This fixes the "works on my machine" syndrome.

### General usage

With the exceptions of **first time set-up** below, you'll simply do `vagrant up` to start up the virtual machine, and `vagrant halt` to close it down.  Your application folder should symlink to a folder in the vagrant machine, so use your text editor as you normally would to see your changes applied.  If you ever fuck your virtual machine up, just do `vagrant destroy` from your host computer to tear it down, then `vagrant up` to start fresh.  Your code changes will not be lost, though you will need to follow the steps below again.

**Before you get started with vagrant**, there are a few external commands you need to perform before **and** after you do `vagrant up` for the first time:

### Before


### After
`scp -p 'vagrant' ~/.ssh/id_rsa vagrant@10.11.12.13:/home/vagrant/.ssh/`