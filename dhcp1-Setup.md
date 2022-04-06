### Dhcp 1 Setup
1. Open configuration:
```
nmtui
```
2. Set IP to 10.0.5.3/24
3. Set gateway to 10.0.5.2
4. Set DNS to 10.0.5.5
5. Join gateway.local and rename to dhcp1-final
6. Add Administrator user and change password:
```
adduser Administrator
passwd Administrator
```
7. Make Administrator an admin:
```
usermod -aG wheel Administrator
```
8. Add dhcp1 to DNS records
