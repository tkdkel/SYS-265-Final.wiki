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

* To set up access to other machines first we have to generate keys and enter credentials when prompt
```
ssh-keygen -t rsa -b 4096
```


* Then push the key towards desired nodes to manage
```
ssh-copy-id remote-user@hostname (OR just hostname)
```

* In order for Asnible to work it must have a passwordless SSH login

## Passwordless SSH

* To disable passwordless Authentication run and edit:
```
sudo nano /etc/ssh/sshd_config
```
* Find the following line
```
#PasswordAuthentication yes
```
* Change it to: ```PasswordAuthentication no```

* Find the next line
```
ChallengeResponseAuthentication yes
```
* Change it to: ```ChallengeResponseAuthentication no```

* Then restart ssh services 

* **Ubuntu**
```
sudo systemctl restart ssh
```

* **Centos 7**
```
sudo systemctl restart sshd
```

## Configuring Sudo access for Ansible

For Ansible to have Sudo access in order to run and install packages first we must configure which users have sudo access

* First create a file named sudo within the sudoers.d/ directory
```
sudo nano /etc/sudoers.d/sudo
```

* Type the following for sudo access on desired user
```
USERHERE     ALL=(ALL)     NOPASSWD: ALL
```

Now we are ready for Ansible

## Ansible

First we must configure the hosts for Ansible to manage

* Edit hosts file 
```
sudo nano /etc/ansible/hosts
```

* Scroll all the way to the bottom and enter the follwoing:
```
[Linux]
dhcp1-final
dhcp2-final
util-final
docker-final
```

* Now we can test connectivity 
```
ansible linux -m ping
```

* **Output**

![green](https://user-images.githubusercontent.com/71039974/166190944-9d71f448-d3b9-4770-819c-dec81edd7400.png)

Now we can use Ansible to automate any tasks
