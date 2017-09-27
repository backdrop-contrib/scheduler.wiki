The scheduler will run when Backdrop's cron runs, and will (un)publish nodes timed on or before the time at which cron runs.  If you'd like finer granularity to scheduler, but don't want to run Backdrop's cron more often (due
to its taking too many cycles to run every minute, for example), you can set up another cron job for the scheduler to run independently.  Scheduler's cron is at `/scheduler/cron`; a sample crontab entry to run scheduler every minute would look like:

`* * * * * /usr/bin/wget -O - -q "https://example.com/scheduler/cron"`

