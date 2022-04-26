## Dhcp 1 Setup
* Open configuration:
```
nmtui
```
* Set IP to 10.0.5.3/24
* Set gateway to 10.0.5.2
* Set DNS to 10.0.5.5
* Join gateway.local and rename to dhcp1-final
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

![Screenshot 2022-04-26 134028](https://user-images.githubusercontent.com/71039974/165360148-cc273c1f-cc31-47b2-bbf7-fc481b05aadd.png)

