So, you decided to irssi proxy?  
Good. Your life has now been drastically altered forever.  

_This guide assumes you have irssi up and running in a screen._

***

### 1. Set up irssi proxy
In irssi, type  
`/LOAD proxy`  
You will be prompted that you have not set a password or port yet. Set a password by typing  
`/SET irssiproxy_password super-secret-password`  
Set ports for the IRC networks you wish to access from the proxy.  
`/SET irssiproxy_ports itstud=[port]`  
Or, if you've got many networks:  
`/SET irssiproxy_ports itstud=[port1] freenode=[port2]`  
Where [port] is a number somewhere in between 49152 and 65535.

### 2. Load irkksome script
Begin by copying the [irkksome.pl](https://raw.githubusercontent.com/ircSEX/irkksome/develop/irssi/irkksome.pl) script to:  
`~/.irssi/scripts/`  
In irssi type  
`/script load irkksome.pl`  

### 3. Connect to the proxy in irkksome
In irkksome, start a new connection to Irssi proxy. Now you must decide whether you want to connect through SSH or not. For each network you wish to connect to:

To connect through SSH, enter the following:
* Hostname: **localhost**
* Port: **[port from step 1]**
* Username: **[username on the IRC network you're connecting to]**
* Password: **[password from step 1]**
* SSH hostname: **Hostname for your screen server**
* SSH username: **Your username on the screen host**
* SSH password: **Your password for the user on the screen host**

Press connect!

Oh wow. We're already done, look at that! Amazing!
A word of advice: the irssi proxy is a direct mirror of your irssi session running in the screen. Thus, if you drop the server in the app, the irssi session drops from the server. To detach from irssi proxy, you have to kill the app.