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
