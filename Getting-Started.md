# Getting Started

Welcome to Stripstarter!  We're using [vagrant](https://github.com/stripstarter/stripstarter/wiki/Vagrant) to keep all developers on the same page.  Follow these steps to get up and running.  The only thing that should take a bit is downloading the virtual box image (~10-20 minutes).

##### To start, you will need:

1.  [Ruby](https://gorails.com/setup/) <- quick install
2.  Virtualbox: 
  - Debian/Ubuntu: `sudo apt-get install virtualbox`
  - Mac: [this site](https://www.virtualbox.org/wiki/Downloads)
3.  [Chefdk](http://downloads.getchef.com/chef-dk/)
4.  [Vagrant](https://www.vagrantup.com/downloads)

##### Installation

```bash
git clone http://github.com/stripstarter/stripstarter.git # Recommended path is ~/Sites/stripstarter
# If you put it elsewhere, you'll need to change the the `config.synced_folder` line in `Vagrantfile`
cd stripstarter
cp config/secrets.yml.example config/secrets.yml
cp config/database.yml.example config/database.yml
gem install berkshelf
vagrant plugin install vagrant-berkshelf
vagrant plugin install vagrant-omnibus
berks install
# if you're on mac
sudo echo '10.11.12.13 local.stripstarter.org' > /etc/hosts
# if you're on linux
echo '10.11.12.13 local.stripstarter.org' | sudo tee --append /etc/hosts > /dev/null
export PATH="/opt/chefdk/bin:$PATH"
sudo apt-get install nfs-kernel-server # linux only
vagrant up # This will take a while (only the first time)
```

That's it!  You're up and running.

##### To start the server
```bash
vagrant ssh
bundle exec rails s
```

Go to `local.stripstarter.org` in your browser.  Profit.

## Additional devops (optional)

###### SSH config
To use `ssh vagrant` from anywhere, add this to your `~/.ssh/config` file:

```bash
Host vagrant
    Hostname 10.11.12.13
    User vagrant
    Port 22
    IdentityFile ~/.ssh/id_rsa.pub
```

and then do:

```bash
pubkey=$( cat ~/.ssh/id_rsa.pub )
ssh vagrant@10.11.12.13 "echo $pubkey >> /home/vagrant/.ssh/authorized_keys"
# password is 'vagrant'
```

Now you can ssh into vagrant from anywhere with `ssh vagrant`.  Unfortunately, you'll have to do this every time you do `vagrant destroy`. 

##### Shortcuts

So many shortcuts.

```bash
./shortcuts.sh
```