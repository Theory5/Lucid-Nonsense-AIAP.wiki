Each honeypot will be best configured to act and respond as needed in its environment. Each honeypot will be put into one of three environments namely the DMZ, the Student network, or the Staff network. The basic configuration for each honeypot will consist of at least 2 GB’s of RAM, two NIC cards (one for management, one for network interaction), at least 50 GB’s of HDD space, and TCPdump as well as rsyslog to send all log/capture information to the SIEM. Different configurations will be used to apply to different situations, as stated below.

Dionaea:  This type of honeypot is a malware capturing honeypot. When malware is “offered” to the machine, it accepts and downloads it. The malware is then saved to a specific location on the system (NOT run). Each Dionaea install will be similar, and consist of several modules. These modules are: Pcap (for detecting rejected connection attempts), curl (for uploading downloaded files to the log system), emu (for detecting shell code), nfq (emulate services not provided by default). This system may be phased out in favor of a honeyD malware capturing solution if possible.

HoneyD: This honeypot is by far the most configurable, and therefore several different configurations will be used. This honeypot allows emulation of multiple systems with various services, and can even emulate systems interacting with each other via services. The HoneyD configuration is divided up into two segments:

Clients: this honeyd install will emulate client systems on the student and staff networks, respectively. The OS’s to be emulated will include: Windows XP, Windows 7, Ubuntu 12.10/13.10, and OSX. Solaris may also be included if needed.

Servers: The servers emulated will contain various services, and will cover Windows Server 2003, 2008 R2, Ubuntu Server 13.10, and possibly Solaris. 

	On the staff network, both of these configurations will exist, and they will pretend to communicate with each other to emulate a portion of a faux JWU network. This configuration will most likely take the form of an enticing system, such as a payroll system (complete with database and user interface). The DMZ will only have honeyD in a server configuration, and the student network will only consist of a honeyD client configuration.
 
Kippo: This is an SSH honeypot. It is designed to log brute force attacks against itself, as well as the entire shell interaction performed by an attacker. It contains a completely fake file system and OS so attackers do not mess with the actual system. Any file that is downloaded via wget is saved for analysis, and you can configure the honeypot so certain commands don’t actually work as expected. 

WebServer: This webserver will be implemented via the honeyd honeypot. It will pretend to be a DMZ facing interface for internal use (most likely pretend to be a payroll access system). The webserver will contain large vulnerabilities and issues that make it a very enticing target.


Deployment:
	As this paper has been toting, this system will be automated to the fullest extent, and only require maintenance, and interaction during incidents. Therefore, each VM created will have a stored image that can be quickly deployed after an incident or problem using a deployment framework. Furthermore, each VM will have a “restore point” setup so remediation within the platform will happen at the push of a button.