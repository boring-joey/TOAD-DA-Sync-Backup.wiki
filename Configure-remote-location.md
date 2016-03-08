If you want to place the backups on a remote location you will need a SSH key of the DirectAdmin server and the remote location. Your SSH Key is generated with the plugin installation and can be found in the DirectAdmin plugin from your 'admin' user. When copying the key, make sure there are no spaces within the public key. 

Place the public key in the '/.ssh/' folder under the users root directory, for example:
```
/mnt/user/.ssh/
```

To test if your public key and ssh connection is ready. You can use the following command:
```
ssh -F /usr/local/directadmin/plugins/toad-dabackup/.ssh/ backup-user@backup-server-ip
```