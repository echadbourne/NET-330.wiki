## Setting up NAT

Set up the inside and outside interfaces:
 - `int Fa0/0`
 - `ip nat inside`
 - `int serial 0/0/0`
 - `ip nat outside`

Create the static rule:
 - `ip nat inside source static 10.0.0.2 50.0.0.1`

If I am understanding this correctly, now the address 50.0.0.1 maps to the 10.0.0.2 server'

This is the configuration for this network:

![{37BBC2AF-37E6-4EDF-B026-1299F5DD8C08}](https://github.com/user-attachments/assets/c0c94f05-45f4-4c3b-92f8-817feea36bba)
