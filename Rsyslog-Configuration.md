**Rsyslog**
I wanted to be able to send and store all logs (system, application, security) in a single place, and to do that I needed to setup a syslog program that would send the system logs and STDERR to the same place. I had a bit of trouble, but I configured rsyslog using these resources:

http://www.thegeekstuff.com/2012/01/rsyslog-remote-logging/

http://www.rsyslog.com/doc/rsyslog_conf_examples.html

http://stackoverflow.com/questions/10620127/how-to-send-log-to-a-remote-log-server-through-rsyslog

I won't tell you exactly how I set it up (truthfully, I mucked around until it worked decently), but if you have any questions or anything please let me know. [My rsyslog.conf can be found here](https://github.com/Theory5/Lucid-Nonsense-AIAP/blob/master/rsyslog.conf).