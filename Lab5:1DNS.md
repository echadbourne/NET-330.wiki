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
