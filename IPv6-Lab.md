Start by setting the network prefix on the router:

![image](https://github.com/user-attachments/assets/80a08df8-2758-4bd1-a2a5-61e5c84af5c4)

Assign the ipv6 address to the right interface

![image](https://github.com/user-attachments/assets/394bee50-0eb2-44de-b11b-903b464a2227)

Select automatic ipv6 configuration

![image](https://github.com/user-attachments/assets/7f207289-b8c6-4067-a2a3-6cd48f7d9fe9)

Ping the router!

![image](https://github.com/user-attachments/assets/a3c92c7a-e86c-4419-a5d9-f9126ee77669)

VTEL configuration, using eui-64

![image](https://github.com/user-attachments/assets/0a43d61b-075b-49ab-aa89-6080c529d1a5)

> This next part did not work. We were supposed to assign an address to each of the routers on the VTEL network via autoconfig, but apparently that has some problems in cisco packet tracer, and I could not get it to work, so I had to assign the addresses manually. No matter what I did, there was only a link local address. Heres how the champlain router looks:
> 
> ![image](https://github.com/user-attachments/assets/4c697812-d7c0-4981-a903-716e11271080)
> 
> Apparently it sorta worked for the Middlebury router because this is how that address table looks:
> 
> ![image](https://github.com/user-attachments/assets/3f05d980-2c38-4cde-a175-96aaf3de37c8)
> 
> I do not know why one worked and the other didn't but I'm just gonna leave it. A ping to the address I assigned the champlain router works:
> 
> ![image](https://github.com/user-attachments/assets/c4288d92-55a0-4994-9ffc-af7beaec5cfc)

Finally, run the rip enabling command on all interfaces:

![image](https://github.com/user-attachments/assets/63e67593-4b28-425b-8df8-8483245331a0)

And then you should be able to ping across hosts! Heres what the `do show ipv6 route` looked like on VTEL:

![image](https://github.com/user-attachments/assets/d4b7ad65-b32f-4057-9914-56fedbdb9d24)







