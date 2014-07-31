**XMPP Server Setup**

Here is the basic Prosody installation instructions which I followed first. I used the Debian/Ubuntu section.

https://prosody.im/doc/install

I chose Prosody because it was recommended by the guys who built Dionaea, and their back-end will connect to it and parse/sort all the logging information. The logs will be stored in a Postgres database and passed to OSSIM. I want to get as many programs from my honeypots to log via XMPP so I don't have a mess of logging services, and very little needs to be installed on the honeypot for XMPP. 

I will be using Prosody with a Postgres database so the pg_backend created for dionaea will work with everything.

**Prosody Configuration**

https://prosody.im/doc/configure

you can find the configuration file here:

/etc/prosody/prosody.cfg.lua

Some of the Prosody configuration included things I didn't do yet, so I had to break and do those things, like create a Postgres database (and uncomment out the postgres line for SQL DB's).

CHECK THE LOG:
 
less /var/log/prosody/prosody.log
 
***
 
apt-get install prosody
 
prosodyctl status
 
***
Restart after every config change:
 
vi /etc/prosody/prosody.cfg.lua
 
prosodyctl restart
 
***
Test for errors in config syntax - if no errors you'll see no output:
 
luac -p /etc/prosody/prosody.cfg.lua
 
***
Add new users:
 
```
prosodyctl adduser theory@example.com 

```
 
http://prosody.im/doc/console
 
***
One time SSL config, note wrong dir and names when created:
 
```
openssl req -new -x509 -days 365 -nodes -out "prosody.crt" -keyout "nk.s62.net.key"
mv prosody.crt nk.s62.net.crt
mv nk.s62.net.* /etc/prosody/certs/

**Create a Postgres database**

Since I am using ubuntu, I followed this: https://help.ubuntu.com/community/PostgreSQL

I then changed the port of my postgres server, as I am not using the default ports for anything (except the honeypot programs). 

The path to the postgresql.conf file was different than most websites said:

'/etc/postgresql/9.3/main/postgresql.conf'

then I restarted postgres with

'/etc/init.d/postgresql restart'