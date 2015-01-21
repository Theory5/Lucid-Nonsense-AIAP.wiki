Since I can't keep everything straight, when adding the broctl cron job, don't use $PREFIX, use the actual path which in this case can be sen below:

`0-59/1 * * * * /usr/local/bro/bin/broctl cron`

Every minute, the script will check and run the broctl cron maintinance tasks incl starting crashed nodes.