### W1 and W2 Setup
1. Login to champuser account
2. Set IP to 10.0.5.100, subnet to /24, gateway to 10.0.5.2, and DNS to 10.0.5.2
3. Rename the machine to w1-final
4. Open Chrome and go to http://10.0.5.2
5. Login to pfSense
6. Set hostname to fw-final
7. Set domain to gateway.local
8. Set primary DNS to 8.8.8.8
9. Test by pinging 10.0.5.2 and google.com

### After Setup for mgmt
1. Set DNS to dc1's IP (10.0.5.5)
2. Join the gateway.local domain

### After Setting up dhcp1
1. SSH into dhcp:
```
ssh Administrator@dhcp1-final
```
2. Install Tree:
```
sudo yum install -y tree
```
