# Getting Started

Welcome to Stripstarter!  We're using [vagrant](https://github.com/stripstarter/stripstarter/wiki/Vagrant) to keep all developers on the same page.  Follow these steps to get up and running.  The only thing that should take a bit is downloading the virtual box image (~10-20 minutes).

```bash
mkdir ~/Sites
cd ~/Sites
git clone http://github.com/stripstarter/stripstarter.git
cd stripstarter/
cp config/secrets.yml.example config/secrets.yml
cp config/database.yml.example config/database.yml
gem install vagrant
gem install berkshelf
vagrant plugin install vagrant-berkshelf
vagrant plugin install vagrant-omnibus
berks install
sudo echo '10.11.12.13 local.stripstarter.org' > /etc/hosts
vagrant up # This will take a while only the very first time
vagrant ssh
# From within vagrant:
bundle install
```

## Optional add-ons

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
host:user> $pubkey=$( cat ~/.ssh/id_rsa.pub )
host:user> ssh vagrant@10.11.12.13 "echo $pubkey >> /home/vagrant/.ssh/authorized_keys"
# password is 'vagrant'
```

Now you can ssh into vagrant without a password from anywhere with `ssh vagrant`