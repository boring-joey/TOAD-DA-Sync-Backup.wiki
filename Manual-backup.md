To run a manual backup, run the following command from the root user in shell. 
```
sh /usr/local/directadmin/plugins/toad-dabackup/scripts/backupnow
```
To track your manual backup, read the log file by running the following command in a new shell:
```
tail -f /usr/local/directadmin/plugins/toad-dabackup/logs/php-error.log
```