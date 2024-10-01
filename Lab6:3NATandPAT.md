Start by setting up the static configuration of the PCs and servers according to the subnet table

![image](https://github.com/user-attachments/assets/d00f3b26-221d-492c-8bca-653f4fd55c75)

Then in the CC Border router, set up an address pool:
 - `ip nat pool CC 219.93.144.10 219.93.144.254 netmask 255.255.255.0`