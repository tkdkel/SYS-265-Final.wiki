### Firewall Setup

* Set WAN to em0 and LAN to em1
* Set WAN IP to 10.0.17.210 and LAN to 10.0.17.2
* Both subnets are /24

```
 WAN (wan)     -> em0     -> v4: 10.0.17.210/24
 LAN (lan)     -> em1     -> v4: 10.0.5.2/24

 0) Logout (SSH only)                9) pfTop
 1) Assign Interfaces               10) Filter Logs
 2) Set interface(s) IP address     11) Restart webConfigurator
 3) Reset webConfigurator password  12) PHP shell + pfSense tools
 4) Reset to factory defaults       13) Update from console
 5) Reboot system                   14) Enable Secure Shell (sshd)
 6) Halt system                     15) Restore recent configuration
 7) Ping host                       16) Restart PHP-FPM
 8) Shell
```
* Ping Google to test connection 

![test](https://user-images.githubusercontent.com/71039974/166161943-1fab1e8b-ae4e-4d1a-91f6-9c1c750b64c3.png)
### Web Configuration

* Hostname FW1
* Domain **gateway.local**
* Changed Administrator password
* Reboot Firewall
