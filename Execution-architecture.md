Of processes running in the system, the following are worthwhile mentioning:

1. udhcpc

   This daemon take care of requesting a HDCP address for the device.

2. /usr/bin/dropbear

   This is the SSH daemon. Dropbear is relatively low-footprint.

3. /usr/bin/webbridge

   This is the main webbridge application. It loads a number of standard plugins, and serves the requests to query and load and configure all plugins.
   Webbridge is automatically started through init.d (/etc/init.d/S80webbridge)
   Command line parameters:
   - -b                       Start in background mode
   - -c <configuration file>  Specify configuration file
   - -h                       Display help and exit

4. rpcprocess

   Every plugin is loaded through and rpcprocess instance, it behaves as a container for the plugin, and forms the communication channel with the webbridge.
   Command line parameters:
   - -a <path>
   - -c <name>
   - -d <path>
   - -i <number>
   - -l <plugin binary name>
   - -m <path>
   - -p <path>
   - -r <communicator socket path>
   - -s <plugin directory>

5. WPENetworkProcess

6. WPEWebProcess
   This forms the web browser