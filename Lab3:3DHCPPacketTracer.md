# 3-2 Setup

In order to set up the FastEthernet0/3 port with an IP address I needed to configure it as a routable port, because I was getting an error when I tried to assign it an IP address (as shown below)

![image](https://github.com/user-attachments/assets/de91aead-d348-46f1-beb0-ad03e0a91a89)

To fix this, I went into the interface and used `no switchport` to declare the interface a routable port and not a simple switchport. I could then assign the IP address like I needed to

![image](https://github.com/user-attachments/assets/e2d56d7d-5792-4498-9788-6d98ad67739b)

I also made sure to enable the VLAN 1 interface by going into the interface (`int vlan 1`) and turning it on (`no shut`)


