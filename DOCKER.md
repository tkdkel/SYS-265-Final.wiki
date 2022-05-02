# Docker Configuration

* Set IP to 10.0.5.151
* Set gateway to 10.0.5.2
* Set DNS to 10.0.5.5

## Docker Installation

* To install we need to install some prerequisites
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
* Then add the GPG key for the official Docker repo
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
* Add Docker repo to APT sources
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
* Double check
```
apt-cache policy docker-ce
```
* Finally, Install **Docker**
```
sudo apt install docker-ce
```
* Check that Docker is running 
```
sudo systemctl status docker
```
* **Output**
```
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2020-05-19 17:00:41 UTC; 17s ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 24321 (dockerd)
      Tasks: 8
     Memory: 46.4M
     CGroup: /system.slice/docker.service
             └─24321 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```
