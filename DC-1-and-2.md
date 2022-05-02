### DC 1 and 2 Setup

* Start by changing info using:
```
sconfig
```
* Set the computer name to dc1-final (dc2-final for dc2)
* Set static IP to 10.0.5.5 (10.0.5.6 for dc2)
* Set subnet to /24
* Set gateway to 10.0.5.2
* Set the DNS to the same IP (10.0.5.2)

![d](https://user-images.githubusercontent.com/71039974/166187145-724e7ef0-6daa-4033-a6cc-9301c3cc6a08.png)

* (the virtual machine is named dc3 but dc3 = dc2 for context)

![dd](https://user-images.githubusercontent.com/71039974/166187298-76d4e5c4-91b8-401c-ad19-a6aa70d58a74.png)

* Exit to command line and invoke powershell:
```
powershell
```
* Install AD-DS:
```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
* Install a forest and say yes to all:
```
Install-ADDSForest -DomainName gateway.local
```

## DNS OConfiguration 

* A or AAAA record

![dns](https://user-images.githubusercontent.com/71039974/166188219-2256b11b-dca5-4c4b-a3d2-f9dfebbe266b.png)

* PTR Record

![ddns](https://user-images.githubusercontent.com/71039974/166188238-dfe18e74-783c-42fa-b6b2-85cb96931afa.png)


