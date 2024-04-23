# Introduction

UFW (uncomplicated firewall) is a firewall configuration tool that runs on top of iptables, included by default within Ubuntu distributions. It provides a streamlined interface for configuring common firewall use cases via the command line.


### 1. Enable UFW

To check if ufw is enabled, run:
<pre>
sudo ufw status

Output
Status: inactive
</pre>
The output will indicate if your firewall is active or not.If you got a Status: inactive message when running ufw status, it means the firewall is not yet enabled on the system. You’ll need to run a command to enable it.

To enable UFW on your system, run:

`sudo ufw enable`

You’ll see output like this:
<pre>
Output
Firewall is active and enabled on system startup
</pre>

To see what is currently blocked or allowed, you may use the verbose parameter when running ufw status, as follows:
<pre>
sudo ufw status

Output
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip
Disable UFW
</pre>
If for some reason you need to disable UFW, you can do so with the following command:

`sudo ufw disable`

### 2. Setting Up Default Policies

If you’re just getting started with your firewall, the first rules to define are your default policies. These rules control how to handle traffic that does not explicitly match any other rules. By default, UFW is set to deny all incoming connections and allow all outgoing connections. This means anyone trying to reach your server would not be able to connect, while any application within the server would be able to reach the outside world.

Let’s set your UFW rules back to the defaults so we can be sure that you’ll be able to follow along with this tutorial. To set the defaults used by UFW, use these commands:
<pre>
 sudo ufw default deny incoming
 sudo ufw default allow outgoing
</pre>
These commands set the defaults to deny incoming and allow outgoing connections. These firewall defaults alone might suffice for a personal computer, but servers typically need to respond to incoming requests from outside users. We’ll look into that next.

### 3. Allowing SSH Connections

If we enabled our UFW firewall now, it would deny all incoming connections. This means that we will need to create rules that explicitly allow legitimate incoming connections — SSH or HTTP connections, for example — if we want our server to respond to those types of requests. If you’re using a cloud server, you will probably want to allow incoming SSH connections so you can connect to and manage your server.

To configure your server to allow incoming SSH connections, you can use this command:

`sudo ufw allow ssh`

This will create firewall rules that will allow all connections on port 22, which is the port that the SSH daemon listens on by default. UFW knows what port allow ssh means because it’s listed as a service in the /etc/services file.

However, we can actually write the equivalent rule by specifying the port instead of the service name. For example, this command works the same as the one above:

sudo ufw allow 22

If you configured your SSH daemon to use a different port, you will have to specify the appropriate port. For example, if your SSH server is listening on port 2222, you can use this command to allow connections on that port:

`sudo ufw allow 2222`

Now that your firewall is configured to allow incoming SSH connections, we can enable it.

### 4. Allowing Connections for wordpress

At this point, you should allow connections for wordpress that your server needs to respond to. 

HTTP on port 80, which is what unencrypted web servers use, using:
   
`sudo ufw allow http`

or 

`sudo ufw allow 80`

HTTPS on port 443, which is what encrypted web servers use, using: 

`sudo ufw allow https` 

or 

`sudo ufw allow 443`