Since chef only currently works to provision a Vagrant machine, I still need to set up servers by hand.

### Online
1.  Register new droplet with DigitalOcean.  Update DNS/Zone files on gandi.net(stripstarter.us) and webhero.com(stripstarter.org) with new IP address.

### On server
1.  Change root password.
2.  Edit /etc/ssh/sshd_config to accept SSH over port 1138 and set `PermitRootLogin no` & `AllowUsers stripstarter`.  Restart with `sudo service ssh reload`
3.  Add stripstarter user: `useradd -m stripstarter`; set password: `passwd stripstarter`
