## Util Configuration

* Created user named team10
```
useradd team10
```
* To configure Util we have to enter the Network Manager Text User Interface
```
[team10@util-final ~]$ nmtui
```
* Within the Network Manager TUI select **Edit a connection**

![nmtui](https://user-images.githubusercontent.com/71039974/166162373-197ac335-61f6-4bfb-9f82-87c666c952a4.png)

* Then we configured the Network Adapter IPV4 Configuration Settings

![utilconf](https://user-images.githubusercontent.com/71039974/166162402-9d40f177-b06c-4f12-97b9-42eee38023d8.png)

* To set the Hostname we go back to the Network Manager TUI and select **Set system hostname** and then configure it to **util-final**

![host](https://user-images.githubusercontent.com/71039974/166162467-6db43b2d-f689-4d76-8b51-321d713763bf.png)

## Ansible Integration

Used Ansible-playbook feature to install [Nmap](https://github.com/tkdkel/SYS-265-Final/wiki/Test#test-4---new-util-package) in uitl-final 


