**XMPP Server Setup**

Here is the basic Prosody installation instructions which I followed first. I used the Debian/Ubuntu section.

https://prosody.im/doc/install

I chose Prosody because it was recommended by the guys who built Dionaea, and their back-end will connect to it and parse/sort all the logging information. The logs will be stored in a Postgres database and passed to OSSIM. I want to get as many programs from my honeypots to log via XMPP so I don't have a mess of logging services, and very little needs to be installed on the honeypot for XMPP. 

**Prosody Configuration**
