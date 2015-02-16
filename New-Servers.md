Since chef only currently works to provision a Vagrant machine, I still need to set up servers by hand.

### Online
1.  Register new droplet with DigitalOcean.  Update DNS/Zone files on gandi.net(stripstarter.us) and webhero.com(stripstarter.org) with new IP address.

### On server
##### As `root`
1.  Change root password.
2.  Edit /etc/ssh/sshd_config to accept SSH over port 1138 and set `PermitRootLogin no` & `AllowUsers stripstarter deploy`.  Restart with `sudo service ssh reload`
3.  Add stripstarter user: `useradd -m stripstarter`; set password: `passwd stripstarter`
4.  Add stripstarter user to sudoers file: `sudo adduser stripstarter sudo`
5.  Add user `deploy` and set password.  Add SSH key to authorized keys and set default shell to bash.   Add `deploy` user to sudoers
6.  Make `/var/www` directory and give it to deploy: `chown -R deploy:deploy /var/www`

##### As `stripstarter`
1.  Add ssh public key to ~/.ssh/authorized_keys and set default shell to bash.
2.  [Add Postgres](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04)
3.  [Add RVM, Ruby, and Rails](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-on-ubuntu-14-04-using-rvm)
4.  [Install nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts)

##### As `deploy`
1.  Install RVM like above.  Install ruby 2.1.2
2.  Generate an ssh key:  `ssh-keygen -t rsa -C "stripstarter@gmail.com"` and put it in the Github settings under the stripstarter account.  Then authenticate with `ssh -T git@github.com`
3.  `sudo apt-get install libpq-dev`
4.  Add the secrets.yml, database.yml, site_production.yml, unicorn_init.sh, and nginx.conf files to the shared/config directory; `chmod +x` the unicorn file
5.  `cd /var/www && git clone git@github.com:stripstarter/blog.git`
6.  `gem install god`; `gem install sidekiq`
7.  [install redis](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis)
8.  ...do local stuff...
9.  `cd /var/www/stripstarter.org/current; bundle install`
10.  `sudo service nginx restart`
11.  `gem install jekyll`; `gem install rails` - WTF
12.  `sudo apt-get install nodejs`

##### as `postgres`
1.  `createdb stripstarter`
2.  `sudo nano /etc/postgresql/9.3/main/pg_hba.conf` and change 'peer' to 'trust'
3.  `sudo /etc/init.d/postgresql reload`
4.  IN postgres, `ALTER USER postgres WITH PASSWORD '<newpassword>';`

##### Back to `deploy`
1.  `RAILS_ENV=production bundle exec rake db:migrate`
2.  `RAILS_ENV=production bundle exec rake db:seed`

### Locally
1.  `bundle exec cap deploy:setup`
2.  `bundle exec cap ss:blog:start`
3.  `bundle exec cap deploy`