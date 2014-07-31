This document hopes to outline what one of my typical standard honeypot systems require, and how to set it up, configure it, and manage it in accordance with the AIAP requirements. I did most of the configuration on my honeypot before I thought it was going to be in a system like this, and therefore I may miss or leave out some standard configuration information. I recommend first using this script to install Dionaea, Kippo, and p0f before installing the other components. 

[Honeypot Setup Script Repo](https://github.com/Theory5/honeypot-setup-script)

NOTE:As always,  andrewmichaelsmith built this script, configured it, tested it, and lost hair and sleep because of it. Anything done with this script is simply my piggybacking off of his success. He should get your adoration, idolization, and any other type of praise for this script. I have linked my fork of this repo because I plan on doing some heavy modifications to ensure that this script is more robust and will fit my needs exactly. As I write this (July 30th 2014) little to no modifications have been made.

**Rsyslog**
I wanted to be able to send and store all logs (system, application, security) in a single place, and to do that I needed to setup a syslog program that would send the system logs and STDERR to the same place. I had a bit of trouble, but I configured rsyslog using these resources:

http://www.thegeekstuff.com/2012/01/rsyslog-remote-logging/

http://www.rsyslog.com/doc/rsyslog_conf_examples.html

http://stackoverflow.com/questions/10620127/how-to-send-log-to-a-remote-log-server-through-rsyslog

I won't tell you exactly how I set it up (truthfully, I mucked around until it worked decently), but if you have any questions or anything please let me know. You may view my rsyslog configuration file [rsyslog.conf can be found here](https://github.com/Theory5/Lucid-Nonsense-AIAP/blob/master/rsyslog.conf).