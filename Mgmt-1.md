### Mgmt 1 Setup

* Set IP to 10.0.5.10 
* Set subnet to /24
* Set gateway to 10.0.5.2
* Set DNS to 10.0.5.5
* Change name to mgmt1-final and join gateway.local with Administrator

![m](https://user-images.githubusercontent.com/71039974/166187573-61114b29-52dd-457d-b269-6540b5dfd0af.png)


* Promote server to Domain Controller on gateway.local
* Add dc1 to server management

![mm](https://user-images.githubusercontent.com/71039974/166187633-8e767af2-821c-4b76-a336-6b4efee36ba3.png)


* Create DNS records (Domain Controller's)

* A or AAAA Records

![dns](https://user-images.githubusercontent.com/71039974/166187678-9cff5d73-512b-42b5-a97c-226296b4ead4.png)

* PTR Records

![ddns](https://user-images.githubusercontent.com/71039974/166187910-9cb85900-15e5-4f48-b7f7-eae40c9b206e.png)

