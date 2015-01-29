Due to the fact that I'm new to most of this type of coding, I'll be placing some notes and thought processes on building and modifying grok filters and other programs that utilize RegEx's. 

**Grok Debugger:**

https://grokdebug.herokuapp.com/

**Kippo RegEx Modification**

In this section, I learned via the grok debugger site that this regex wasn't working:

`KIPPO_BODY_SSHSERVICE \[SSHService ssh-userauth on HoneyPotTransport,\d+,%{IP:src_ip>}\]`

This was a grok filter I pulled from a very informative website on parsing Kippo logs in logstash. I'm not sure which version they were using, but I believe they were a tad behind the current versions as well as the current Kippo log formats. So I did some digging. If you attempt to put this into the debugger, you'll notice several things. 

1. The "SSHService ssh-userauth on HoneyPotTransport" now only applies to a single log event type. There are multiple log event types for Kippo that use this format with different words, or trundcated versions of this type. 
2. `\d+` works fine by itself for finding numbers greater than "0" but stops working the second you put it in the debugger with the rest of the pattern. 

So now I am constructing a new pattern based upon the old one. I replaced `\d+` with `(?<number>\d+)` which solves the issue of that portion not working when the full pattern is used. 

Now, I am constructing the first portion, which has to parse more data. The data it'll parse is. Ignore the line breaks, those allow me to see each portion in a "section" so I can build the regex incrimentally. It helps to not stress my brain out. The | are NOT related to the | character in regex's, unless specified. Also, unless I made a typo, each case is set the exact way it is in the log event:

[|SSHService|ssh-connection|on|HoneyPotTransport|]

            |ssh-userauth|

                 OR

[kippo.core.ssh.HoneyPotSSHFactory]

                 OR

                [-]

What may not be as obvious to your brain as it is to mine from the diagram above is that the "ssh-connection" and "ssh-userauth" are the only interchangable portions from that service type, so I don't want to have to add a whole other "OR" section, I just want the system to know that it can be either userauth or connection.

I also learned that spaces must be considered as well, so the above diagram isn't 100% accurate, as the first one has spaces between each word or phrase. 

Utilizing this regex debugger (http://rubular.com/), I've crafted this:

`\[(SSHService\s(ssh-connection|ssh-userauth)\son\sHoneyPotTransport|HoneyPotTransport|kippo.core.ssh.HoneyPotSSHFactory|-),(?<number>\d+),%{IP:src_ip>}\]`

Unfortunately, I'm still not done yet. I've got the first bit, which is 

`(SSHService\s(ssh-connection|ssh-userauth)\son\sHoneyPotTransport|HoneyPotTransport|kippo.core.ssh.HoneyPotSSHFactory|-)`

and will only hit on what we've discovered are the only event types named in the log events. 

But when I add the rest, it breaks and refuse to match anything.
The regex debugger is for perl, however I think regex's are supposed to be "generic" enough I can use that then port it over to the grok debugger with little to no modifications (I REALLY hope that's the case). I've stopped using it right now as I realized that it probably won't understand the last bit, which focuses on the IP. The grok debugger is still not able to properly parse them.

So this works for everything except defining the event types:

`\[(SSHService\s(ssh-connection|ssh-userauth)\son\sHoneyPotTransport|HoneyPotTransport|kippo.core.ssh.HoneyPotSSHFactory|-),(?<number>\d+),%{IP:src_ip>}\]`

By adding this:

`\[(?<SSHType>SSHService\s(ssh-connection|ssh-userauth)\son\sHoneyPotTransport|HoneyPotTransport|kippo.core.ssh.HoneyPotSSHFactory|-),(?<number>\d+),%{IP:src_ip>}\]`

It suddenly works! The "SSHType" bit can be changed to whatever you feel like.

**Kippo Message**
In this section, I am tackling the custom Kippo message regex. I have my work cut out for me, as the current regex for this only looks for a certain message, and doesn't appear to add others. The good thing is it already parses the username and password used in the login attempt, so I don't need to write a new thing for that. 

Starting off with this:
`KIPPO_MSG_LOGIN login\sattempt\s\[(?<src_user>\S+)/(?<src_pwd>\S+)\]\s(?<outcome>succeeded|failed)`

I quickly learned that the Login Attempt portion isn't actually recorded, just the rest. Since I want this regex to first identify the message type (in some cases, this message type is simply the message itself, like "NEW KEYS") I will need to add an identifier section. 

In this example, I labelled it the "message category".

`(?<message category>\login\sattempt\s)\[(?<src_user>\S+)/(?<src_pwd>\S+)\]\s(?<outcome>succeeded|failed)`

In different messages, the category may also be the message itself. Currently, I see no reason to duplicate the message body if it's the same as the category.