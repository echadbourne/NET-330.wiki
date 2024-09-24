## Multilayer Switch

Start by enabling routing on the switch with `ip routing`

Add VLANs using the configuration tab:
 - 1 - Default
 - 20 - Office
 - 30 - Clinic
 - 40 - Visitor
 - 50 - Counseling

I configured all of the vlan interfaces with their appropriate gateway addresses according to my table:
 - `int vlan [#]`
 - `ip addr [ip] [mask]`

> As I made each vlan they were automatically turned on. I made sure to turn on vlan 1 when I configured it, since it was off by default

Next was to configure the trunk ports. I went into each of the intended trunk port interfaces, set their encapsulation, then set their mode to trunk
 - `int Fa0/1` > `switchport trunk encapsulation dot1q` > `switchport mode trunk`

Here's what it looked like

![image](https://github.com/user-attachments/assets/b2edbfd8-513e-454a-a82c-f41f97adbbf7)

I then did a `copy run start` to save the configuration on the switch before moving on

## North Core Switch

Add all the vlans: `vlan [#]` > `name [name]`

Configure the two trunk ports (refer to the above)
 - Did not need to do encapsulation, I believe that is only for routing.

## North Edge Switch

Configure the trunk ports as seen above, then configure 6 ports for Office, 6 ports for Clinic, and 4 ports for Visitor
 - Can do this with int range: `int range Fa0/4-9` > `switchport access vlan 30`

## DHCP

Configure the server pools as shown:

![image](https://github.com/user-attachments/assets/4ec70951-80eb-4c34-be5a-9a887816db0f)

I then went to the multilayer switch and set the helper address for all the vlans to that of the dhcp server
