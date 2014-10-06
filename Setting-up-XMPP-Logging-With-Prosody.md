NOTE TO MYSELF: Whether I am just an idiot, or there are legitimate issues, I am unable to setup XMPP logging to prosody via kippo and dionaea. Until I can get a test version working, I am going to disable prosody and setup mysql logging for both systems, which are both able to log that way. Please see the relevant information until I remove this note.

**XMPP Server Setup**

[XMPP Logging For Dionaea (And Kippo!)](http://carnivore.it/2010/02/10/xmpp_backend): This outlines the current system and code that was written to allow Dionaea and Kippo XMPP logging on a Prosody Server. 

Here is the basic Prosody installation instructions which I followed first. I used the Debian/Ubuntu section.

https://prosody.im/doc/install

I chose Prosody because it was recommended by the guys who built Dionaea, and their back-end will connect to it and parse/sort all the logging information. The logs will be stored in a Postgres database and passed to OSSIM. I want to get as many programs from my honeypots to log via XMPP so I don't have a mess of logging services, and very little needs to be installed on the honeypot for XMPP. 

I will be using Prosody with a Postgres database so the pg_backend created for dionaea will work with everything.

**Prosody Configuration**

https://prosody.im/doc/configure

you can find the configuration file here:

`/etc/prosody/prosody.cfg.lua`

Some of the Prosody configuration included things I didn't do yet, so I had to break and do those things, like create a Postgres database (and uncomment out the postgres line for SQL DB's).

**Prosodyctl**

Prosody includes a program called Prosodyctl, which you can use to manage, configure and otherwise control Prosody.

Basic Commands:
prosodyctl status (tells you the status of the prosody server)
prosodyctl restart (restarts prosody server)
 
Add new users:
prosodyctl adduser theory@example.com 

 
http://prosody.im/doc/console
 
**Create a Postgres database**

Since I am using ubuntu, I followed this: https://help.ubuntu.com/community/PostgreSQL
This Postgres database will not be used for Prosody logging as defined in the prosody.conf and Prosody website. That only serves to contain usernames and other information for usage, not full text logging. For this we will use a program that came with Dionaea. 

!!Do not point Prosody to this postgres database in the configuration file!!

I then changed the port of my postgres server, as I am not using the default ports for anything (except the honeypot programs). 

The path to the postgresql.conf file was different than most websites said:

`'/etc/postgresql/9.3/main/postgresql.conf'`

then I restarted postgres with

`'/etc/init.d/postgresql restart'`

**Create & Adding Keypair for Prosody**

One time SSL config, note wrong dir and names when created:

`openssl req -new -x509 -days 365 -nodes -out "prosody.crt" -keyout "example.key"`

**To add it to your prosody server:**

Add the cert & the private key:

`mv prosody.crt /etc/prosody/certs/`

`mv example.key /etc/prosody/certs/`

Add the path's to the configuration file here:

`ssl = {
        key = "/etc/prosody/certs/example.key";
        certificate = "/etc/prosody/certs/prosody.crt";
}`

