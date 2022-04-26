## Dhcp 1 & 2 Setup
* Open configuration:
```
nmtui
```
* Set IP to 10.0.5.3/24 (Dhcp1) & 10.0.5.152 (Dhcp2)
* Set gateway to 10.0.5.2
* Set DNS to 10.0.5.5
* Join gateway.local and rename to dhcp1-final & dhcp2-final
* Add Administrator user and change password:
```
adduser Administrator
passwd Administrator
```
* Make Administrator an admin:
```
usermod -aG wheel Administrator
```
* Add dhcp1 to DNS records
* Allow Dhcp to pass through firewall
```
firewall-cmd --list-all
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --list-all
```

* Set up DHCPD Configuration File
```
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp*/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "gateway.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.100 10.0.5.200;
}
```


