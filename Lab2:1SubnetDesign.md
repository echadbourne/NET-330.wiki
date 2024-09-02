## Router Configuration

## Switch Configuration

 - `east-ew-01 (config)#int range Fa 0/4-12` - enters config for ports 4-12
 - `east-ew-01 (config-if-range)#switchport access vlan 100` - Sets the ports for that VLAN

 - `east-ew-01 (config-if)#switchport mode trunk` - sets that port to a trunk port

### Multilayer Switch Routing Config