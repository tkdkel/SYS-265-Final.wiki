### Mgmt 1 and 2 Setup

1. Set IP to 10.0.5.10 (10.0.5.11 for mgmt2)
2. Set subnet to /24
3. Set gateway to 10.0.5.2
4. Set DNS to 10.0.5.5
5. Change name to mgmt1-final (mgmt2-final) and join gateway.local with Administrator
6. Promote server to Domain Controller on gateway.local
7. Add dc1 to server management
8. Create DNS records for fw1 and dc1