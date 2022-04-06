### DC 1 and 2 Setup

1. Start by changing info using:
```
sconfig
```
2. Set the computer name to dc1-final (dc2-final for dc2)
3. Set static IP to 10.0.5.5 (10.0.5.6 for dc2)
4. Set subnet to /24
5. Set gateway to 10.0.5.2
6. Set the DNS to the same IP (10.0.5.2)
7. Exit to command line and invoke powershell:
```
powershell
```
8. Install AD-DS:
```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
9. Install a forest and say yes to all:
```
Install-ADDSForest -DomainName gateway.local
```
