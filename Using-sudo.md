## Edit a sudoers file
- Open a _sudoers_ editor and create a new file "update": `sudo visudo -f /etc/sudoers.d/update`
- In the file include the following content:

```
Cmnd_Alias UPDATER_ONLY = /usr/local/bin/updater
%MY_USERNAME ALL= NOPASSWD: UPDATER_ONLY
```

Where MY_USERNAME is the desired username. For example, if the user is "john", the file would read:
```
Cmnd_Alias UPDATER_ONLY = /usr/local/bin/updater
%john ALL= NOPASSWD: UPDATER_ONLY
```

# Extension setting
- You also need to go to the Advanced settings and check the corresponding option.
- In the "Command to check for updates (no password)" option put: `/usr/bin/sudo /usr/local/bin/updater`
- By default, the command given works with the information provided in this wiki. If different filenames/paths are used, the command in the settings needs to be tweaked accordingly.