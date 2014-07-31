Daemon Tools is a suite of programs you can use to manage your services. It includes many utilities that allow you to keep your programs running, restart them if they crash, and give reports on what's going on. In this tutorial I will be setting up supervise for everything except Kippo, as I currently have a special bash file for ensuring kippo is continuously running. 

First, download and install Daemon Tools. Since I am on ubuntu, I am using aptitude and can just run:

`sudo apt-get install daemontools`

Next we will setup the runtime environment. The way supervise works (the utility that ensures your programs stay running) is that it has it's own directory called `/service` (found at `/opt/service`) which expects a run file for each program you wish to manage. The run file can be in most types of code, and simply contains the commands needed to run the program in question.

The Ubuntu provided version of Daemontools does not appear to create a directory on installation so we do it here:

`mkdir -p /etc/service`
 
Now we need to make a conf file for booting

`cd /etc/init/`

`touch svscan.conf`
 
Then we treat it like a cron process
 
`echo "start on runlevel [2345]" > svscan.conf`

`echo "" >> svscan.conf`

`echo "expect fork" >> svscan.conf`

`echo "respawn" >> svscan.conf`

`echo "exec svscanboot" >> svscan.conf`
 
`service svscan start`

`echo "complete"`

`cd $BASE_DIR`

I got these commands from this [Little Script](https://gist.github.com/gregory80/563598)
