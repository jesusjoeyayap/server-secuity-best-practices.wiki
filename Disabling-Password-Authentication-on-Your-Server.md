Confirm that your remote account has administrative privileges, log into your remote server with SSH keys, either as root or with an account with sudo privileges. Then, open up the SSH daemon’s configuration file:

`sudo nano /etc/ssh/sshd_config`

Inside the file, search for a directive called PasswordAuthentication. This line may be commented out with a # at the beginning of the line. Uncomment the line by removing the #, and set the value to no. This will disable your ability to log in via SSH using account passwords:
<pre>
/etc/ssh/sshd_config
. . .
PasswordAuthentication no
. . .
</pre>
Save and close the file when you are finished by pressing CTRL+X, then Y to confirm saving the file, and finally ENTER to exit nano. To actually activate these changes, we need to restart the sshd service:

`sudo systemctl restart ssh`

As a precaution, open up a new terminal window and test that the SSH service is functioning correctly before closing your current session:

`ssh username@remote_host`

Once you have verified your SSH service is functioning properly, you can safely close all current server sessions.

The SSH daemon on your Ubuntu server now only responds to SSH-key-based authentication. Password-based logins have been disabled.
