I connected the devices as shown in the photo, then did this to set up each of the interfaces on the router

`Router>en`

`Router#conf t`

### Skiff

`Router (config)#int Fa0/0`

`Router (config-if)#ip address 192.168.1.1 255.255.255.0'

`Router (config-if)#no shut`

### Foster

`Router (config)#int Fa0/1`

`Router (config-if)#ip address 192.168.3.1 255.255.255.0'

`Router (config-if)#no shut`

After running `show run`

![image](https://github.com/user-attachments/assets/38f7d7c0-6e9e-444f-aa59-933f269ee842)

I then configured the laptop with IP 192.168.1.15 and the server with 192.168.3.15 and each of their appropriate default gateways and pinged across the network

![image](https://github.com/user-attachments/assets/88d0fe39-7328-47a2-8f8e-c124519f7f0c)

Saving running config for router:`Router#copy running-config startup-config`

OR in config tab, Save NVRAM
