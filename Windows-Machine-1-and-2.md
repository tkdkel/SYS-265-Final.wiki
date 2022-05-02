### W1 and W2 Setup
* Login to champuser account
* Set IP to 10.0.5.100, subnet to /24, gateway to 10.0.5.2, and DNS to 10.0.5.2
* Rename the machine to w1-final

![ww](https://user-images.githubusercontent.com/71039974/166192613-9ce45dc3-d53e-411e-bcb4-c51cf8e2f922.png)

![www](https://user-images.githubusercontent.com/71039974/166192753-3242fd5e-39b3-4e4d-90b0-aba7a1315809.png)

* Configuration for w2

![w2](https://user-images.githubusercontent.com/71039974/166192809-48dc6d0b-cd85-47dd-85a4-95b48b61db21.png)


* Open Chrome and go to http://10.0.5.2
* Login to pfSense
* Set hostname to fw-final
* Set domain to gateway.local
* Set primary DNS to 8.8.8.8
* Test by pinging 10.0.5.2 and google.com

### After Setup for mgmt
* Set DNS to dc1's IP (10.0.5.5)
* Join the gateway.local domain

### After Setting up dhcp1
* SSH into dhcp:
```
ssh Administrator@dhcp1-final
```
* Install Tree:
```
sudo yum install -y tree
```
