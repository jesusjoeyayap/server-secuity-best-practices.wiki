### 1. Logging Into Your Server

`ssh root@your_server_ip_address`

### 2. Adding a New User to the System

Use the `adduser` command to add a new user to your system:

`adduser guardian`

Be sure to replace guardian with the username that you want to create. You will be prompted to create and verify a password for the user:
<pre>
Output
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
</pre>
Next, you’ll be asked to fill in some information about the new user. It is fine to accept the defaults and leave this information blank:
<pre>
Output
Changing the user information for guardian
Enter the new value, or press ENTER for the default
    Full Name [ ]:
    Room Number [ ]:
    Work Phone [ ]:
    Home Phone [ ]:
    Other [ ]:
Is the information correct? [Y/n]
</per>

### 3. Adding the User to the sudo Group

Use the usermod command to add the user to the sudo group:

`usermod -aG sudo guardian`

Again, be sure to replace guardian with the username you just added. By default on Ubuntu, all members of the sudo group have full sudo privileges.

### 4. Testing sudo Access

To test that the new sudo permissions are working, first use the su command to switch to the new user account:

`su - guardian`

As the new user, verify that you can use sudo by prepending sudo to the command that you want to run with superuser privileges:

`sudo command_to_run`

For example, you can list the contents of the /root directory, which is normally only accessible to the root user:

`sudo ls -la /root`

The first time you use sudo in a session, you will be prompted for the password of that user’s account. Enter the password to proceed:
<pre>
Output:
[sudo] password for guardian:
</pre>
Note: This is not asking for the root password! Enter the password of the sudo-enabled user you just created.

If your user is in the proper group and you entered the password correctly, the command that you issued with sudo will run with root privileges.

