Start by setting up the static configuration of the PCs and servers according to the subnet table

![image](https://github.com/user-attachments/assets/d00f3b26-221d-492c-8bca-653f4fd55c75)

Then in the CC Border router, set up an address pool:
 - `ip nat pool CC 219.93.144.10 219.93.144.254 netmask 255.255.255.0`

And create an access list for each of the networks:
 - `access-list 1 permit 192.168.3.0 0.0.255.255` - Foster
 - `access-list 1 permit 192.168.7.0 0.0.255.255` - Ireland Data Center
 - `access-list 1 permit 192.168.1.0 0.0.255.255` - Skiff

Link the access list and address pool
 - `ip nat inside source list 1 pool CC overload`

