## Realmd Configuration for linux Machines - gateway.local

* verify Domain Name Resolution

```
nslookup gateway.local
```
**Output:**
```
Server: 10.0.5.5
Address: 10.0.5.5#53
```

## Installing Packages (RHEL/CentOS 7)
* Installing the following packages is required in order to join the windows domain
```
yum install adcli sssd authconfig realmd krb5-workstation oddjob oddjob-mkhomedir samba-common-tools
```
## Installing Packages (Ubuntu 20.04 TLS)
```
apt-get adcli sssd authconfig realmd krb5-workstation oddjob oddjob-mkhomedir samba-common-tools
```

## Discover gateway.local

* run the following command in either linux machine 
```
realm discover gateway.local
```
**Output:**
```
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

## Joining gateway.local

* To join the domain type the following and make sure to know the password for the **Administrator Account**
```
realm join --user=Administrator gateway.local
Password for Administrator:
```

* To verify that you have joined the Domain type:
```
realm list
```
**Output:**
```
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

## Troubleshooting Tips

* If you recieve error in joining the Domain then make sure that you have all required packages installed. It is usually the samba-common-tools **or** samba-common-bin
