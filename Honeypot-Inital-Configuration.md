**Honeypot Installation**

This document hopes to outline what one of my typical standard honeypot systems require, and how to set it up, configure it, and manage it in accordance with the AIAP requirements. I did most of the configuration on my honeypot before I thought it was going to be in a system like this, and therefore I may miss or leave out some standard configuration information. I recommend first using this script to install Dionaea, Kippo, and p0f before installing the other components. 

[Honeypot Setup Script Repo](https://github.com/Theory5/honeypot-setup-script)

NOTE:As always,  andrewmichaelsmith built this script, configured it, tested it, and lost hair and sleep because of it. Anything done with this script is simply my piggybacking off of his success. He should get your adoration, idolization, and any other type of praise for this script. I have linked my fork of this repo because I plan on doing some heavy modifications to ensure that this script is more robust and will fit my needs exactly. As I write this (July 30th 2014) little to no modifications have been made.

**Rsyslog Remote Logging**

**NOTE:** This method is obsolete. Please refer to "logstash" setup/configuration in the ELK stack group.

[Rsyslog Remote Logging](https://github.com/Theory5/Lucid-Nonsense-AIAP/wiki/Rsyslog-Configuration)

**Daemon Tools**

After you get all programs you wish to run on your honeypot setup, you need to ensure that this software will run with minimum intervention. Since I am only one person, I am going to be using Daemon Tools to help keep programs running and alert me via errors to basic issues. 

[Keep Programs Running With Daemon Tools](https://github.com/Theory5/Lucid-Nonsense-AIAP/wiki/Keeping-Programs-Running-With-Daemon-Tools)

**Logstash-forwarder**

[Logstash-forwarder Configurations](https://github.com/Theory5/Lucid-Nonsense-AIAP/wiki/Logstash-forwarder-configuration)

**Bro-IDS**

[Bro-IDS Configurations](https://github.com/Theory5/Lucid-Nonsense-AIAP/wiki/Bro-ids-Configurations)

[Certificate Configurations for Logstash]

https://github.com/elastic/logstash-forwarder/issues/230