BarbaTunnel usually should be used conjunction with a VPN or an exiting tunnel or proxy software, it can also be used for port redirection too.

# Requirements
BarbaTunnel requires .NET Framework 4.6 for "Barba Monitor" and "Barba Service", but BarbaTunnel.exe does not need .NET Framework, so you can run it manually on both client and server side without .NET Framework.

**Note: ** Does not work on Amazon servers with Elastic IP!

# Configure Server
1. Login to your Windows Server
1. [Download Barbatunnel](https://github.com/BarbaTunnelCoder/BarbaTunnel/releases) and extract it
1. Open "[barbatunnel.ini](barbatunnel.ini)" in BarbaTunnel folder and set "ServerMode=1"
1. Go to BarbaTunnel folder and open "config\servername" folder then open "HTTP-Retunnel.ini" file
   * Set "ServerAddress" to your server ip address (required)
1. Run "Install.vbs"
1. Run "Run.Vbs"
   * Server already configured for specific ports, for custom configuration see "[config.ini](config.ini)"

# Configure Client Machine
1. Login to your Windows Client
1. Download BarbaTunnel and extract it
1. Copy "config" folder and its config files that you have already created them in the server machine
1. Run "Install.vbs"
1. Run "Run.Vbs"
1. Try to establish a VPN connection to your server

# Remarks
* It is recommended to rename "servername" folder to your server name or server IP (optional)
* Ensure the major version of BarbaServer and BarbaClient is same. Such 1.0 and 1.1
* Make sure both server config file and client config file is same
* Make sure the enterprise firewall does not block tunnel ports
* Make sure your Local Firewall such as Windows Firewall does not block tunnel ports or BarbaTunnel
* Make sure you have access to reboot your system if you lose the connection to your server, before run BarbaTunnel you can create a timer-job to restart your server if you have limited access to your server reboot

# Support
No support!