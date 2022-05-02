## Network Diagram
You can view the code output by pasting the code into **https://www.planttext.com/**
```
@startuml


title SY5265 Final Project Network Diagram - Milestone-01\n-Team: TEAM 10 Spring ‘22

nwdiag {
  
    internet [ shape = cloud];
    internet -- fw_team10;
  
  network Team10 {
      address = "10.0.5.0/24"
      color = "grey";
      Wks01[address = "10.0.5.100"];
      Wks02[address = "10.0.5.101"];
      DC01[address = "10.0.5.5"];
      DC03[address = "10.0.5.6"];
      Dhcp01[address = "10.0.5.3"];
      Dhcp02[address = "10.0.5.152"];
      Dfs01[address = "10.0.5.150"];
      Dfs02[address = "10.0.5.156"];
      Mgmt01[address = "10.0.5.10"];
      Mgmt02[address = "10.0.5.153"];
      Docker[address = "10.0.5.151"];
      Util[address = "10.0.5.100"];
      // define group
    group db {
      color = "skyblue";
      description = "Team 10 Machines!";
      Wks01 [address = "10.0.5.100", description = "Wks01-final\n OS_Windows_10\n Windows Workstation"]
      Wks02 [address = "10.0.5.101", description = "Wks02-final\n OS_Windows_10\n Windows Workstation"]
      Util[address = "10.0.5.100", description = "Util-final\n OS_Cent7\n nmap"]
      }
    }
      color = "black";
      // define group
    group db {
      color = "orange"
      description = "Team 10 Servers!"
      DC01 [address = "10.0.5.5", description = "DC01-final\n OS_Server_Core\n ADDS & DNS"]
      DC03 [address = "10.0.5.6", description = "DC03-final\n OS_Server_Core\n ADDS & DNS"]
      Dhcp01 [address = "10.0.5.3", description = "Dhcp01-final\n OS_Cent7\n DHCP"]
      Dhcp02 [address = "10.0.5.152", description = "Dhcp02-final\n OS_Cent7\n DHCP"]
      Dfs01 [address = "10.0.5.150", description = "Dfs01-final\n OS_Server_Core\n File Share"]
      Dfs02 [address = "10.0.5.156", description = "Dfs02-final\n OS_Server_Core\n File Share"]
      Docker[address = "10.0.5.151", description = "Docker-final\n OS_Ubuntu\n Docker - NextCloud"]
  }
}
      color = "black";
      Mgmt01[address = "10.0.5.10"]
      // define group
    group db {
      color = "teal"
      description = "Back End management of all the servers and services available"
      Mgmt01 [address = "10.0.5.10", description = "Mgmt01-final\n OS_Server\n Server Manager"]
      Mgmt02 [address = "10.0.5.153", description = "Mgmt02-gateway\n OS_Ubuntu\n Ansible"]
      }
@enduml
```

### Output

![uml](https://user-images.githubusercontent.com/71039974/166189279-cedbb5e4-97f7-42ff-aa00-be34ce13e1a5.png)

