This is a series of notes (and when I get around to it and finish this project it'll  be a full blown configuration guide) that detail how to setup Kippo for Lucid Nonsense. 

**Port Configurations**
Kippo listens on port 2222 so you don't have to run it as root, but we want to use port 22 to make it look like it's a normal system with open SSH. To do that on Ubuntu/Debian in IPtables, use this:
  
    `accept traffic to the normal ssh port 

    iptables -A INPUT -i eth0 -p tcp --dport 22 -j ACCEPT 

    accept traffic on the port kippo is listening on 

    iptables -A INPUT -i eth0 -p tcp --dport 2222 -j ACCEPT 

    direct traffic inbound on port 22 to port 2222 

    iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 22 -j REDIRECT --to-port 2222 `


**How to prevent Kippo suicide**
My kippo install does a weird thing, it will occasionally delete the /kippo/ directory in /var/run/ and since it can't find that directory it won't restart itself. Until I figure out why I wrote a tiny script to fix this, [located here.](https://github.com/Theory5/otherscripts/blob/master/kippoantipill.sh)