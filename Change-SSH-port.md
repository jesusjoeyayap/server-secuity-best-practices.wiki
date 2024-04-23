**1. First, create a backup of the original SSH configuration file:**

`cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`

**2. You can change your Droplet’s default SSH port by editing its SSH configuration file. To do this, open the `/etc/ssh/sshd_config` file in a text editor:**

`nano /etc/ssh/sshd_config`

**3. Remove the comment hash (#) in the # Port `22` line and then replace the `22` value with your desired port value. In the following example, the Port line is uncommented and the `22` value is replaced with `1988`. This makes the Droplet only accessible via SSH using port `1988`.**

<pre>
# The strategy used for options in the default sshd_config shipped with
# OpenSSH is to specify options with their default value where
# possible, but leave them commented.  Uncommented options override the
# default value.

Include /etc/ssh/sshd_config.d/*.conf

Port 1988
#AddressFamily any
#ListenAddress 0.0.0.0
#ListenAddress ::
</pre>

**4. Configure Firewall Rules for the Custom SSH Port. Update the firewall rules to allow inbound connections on the custom SSH port. First, delete the previous SSH rule:**

`ufw delete limit 22`

Then, add a new rule for the custom SSH port:

`ufw allow 1988/tcp`


**5. Restart the SSH service to apply the changes:**

`systemctl restart ssh`

**6. Verify that SSH has been enabled and the new SSH port and firewall rules have been configured correctly, run the following command in the terminal window:**

`systemctl status ssh`

If the configuration was successful, you should see information about the SSH service running with the new port number.

**7. Connect to the Custom SSH Port. When connecting to your system via SSH, make sure to specify the new custom port. For example, if your system's IP address is `192.168.1.123` and you've changed the SSH port to `1988`, Open a new terminal and use the following command:**

`ssh -p 1988 yourusername@192.168.1.123`

You've successfully enabled SSH, configured the necessary firewall rules, and changed the default SSH port on your Ubuntu 22.04 system. Remember to use the custom port when connecting to your system via SSH in the future.

