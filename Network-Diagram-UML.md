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
      Dfs01[address = "10.0.5.150"];
      Mgmt01[address = "10.0.5.10"];
      Mgmt02[address = "10.0.5.153"];
      Docker[address = "10.0.5.151"];
      Util[address = "10.0.5.100"];
      // define group
    group db {
      color = "skyblue";
      description = "Team 10 Machines!";
      Wks01 [address = "10.0.5.100", description = "Wks01-team10\n OS_Windows_10"]
      Wks02 [address = "10.0.5.101", description = "Wks02-team10\n OS_Windows_10"]
      Docker[address = "10.0.5.151", description = "Docker-team10\n OS_Ubuntu"]
      Util[address = "10.0.5.100", description = "Util-team10\n OS_Cent7"]
      }
    }
      color = "black";
      // define group
    group db {
      color = "orange"
      description = "Team 10 Servers!"
      DC01 [address = "10.0.5.5", description = "DC01-team10\n OS_Server_Core"]
      DC03 [address = "10.0.5.6", description = "DC03-team10\n OS_Server_Core"]
      Dhcp01 [address = "10.0.5.3", description = "Dhcp01-team10\n OS_Cent7"]
      Dfs01 [address = "10.0.5.150", description = "Dfs01-team10\n OS_Server_Core"]
  }
}
      color = "black";
      Mgmt01[address = "10.0.5.10"]
      // define group
    group db {
      color = "teal"
      description = "Back End management of all the servers and services available"
      Mgmt01 [address = "10.0.5.10", description = "Mgmt01-team10\n OS_Server"]
      Mgmt02 [address = "10.0.5.153", description = "Mgmt02-team10\n OS_Ubuntu"]
      }
@enduml
```

### Output