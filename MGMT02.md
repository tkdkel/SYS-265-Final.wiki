## MGMT02 Configuration

* set hostname to **mgmt2-gateway**
* set DNS to 10.0.5.5
* set gateway to 10.0.5.2

## User configuration
* create user named **controller**
```
useradd controller
```
* Set up controller to have sudo access

```
usermod -aG sudo champuser
```
## Joining MGMT02 to Domain

* added MGMT2 to windows domain using **realmd**
```
realm join --user=Administrator gateway.local
Password for Administrator:
```

* Verify MGMT02 is domain joined

```
controller@mgmt02-gateway:~/ansible# realm list
gateway.local
  type: kerberos
  realm-name: GATEWAY.LOCAL
  domain-name: gateway.local
  configured: kerberos-member
  server-software: active-directory
  client-software: sssd
  required-package: sssd-tools
  required-package: sssd
  required-package: libnss-sss
  required-package: libpam-sss
  required-package: adcli
  required-package: samba-common-bin
  login-formats: %U@gateway.local
  login-policy: allow-realm-logins
```
 
# Ansible

* To install Ansible run 
```
sudo apt install ansible sshpass python3-paramiko
```
