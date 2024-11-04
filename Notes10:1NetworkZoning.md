## Reasons to segment a network

 - Reduce the size of broadcast domains
 - restrict unnecessary traffic crossing long distance and/or slow links
 - conserve public ip addresses with an organized NAT implementation
 - security

## Security and network segmentation

what is one of the primary rules of information security?
 - Least privilege
 - Providing network access to servers/services introduces risk
 - therefore limit access to only those remote systems that need it

Least privilege for network access: risk matrix

<img width="458" alt="Screenshot 2024-11-04 at 1 16 05 PM" src="https://github.com/user-attachments/assets/84c43a64-b4d1-4b5e-860a-5748f70ad7a6">

## Network-based defenses: Access Control

How is the system connected to the network?
 - Not connected to any network (stand-alone)?
   - the best network defense
 - On a private network (not the internet)?
   - highly secure environments (military, utility grid...) may run separate networks
 - On the internet?

Use network connections and routing devices to control access to a system

## Network Defense Techniques

Technical Solutions
 - Network Address Translation (NAT)
 - Access Control Lists (ACLs)
 - Firewalls

Planning/layout solutions
 - Network zoning

### Access Control

Network address translation
 - using private IP addresses internally and translating to "public" IPs when communicating on the Internet

Private IP addresses
 - 10.0.0.0
 - 192.168.0.0
 - 172.16.0.0

Organizations use private addresses on the local network

Router translates private to public IPs and keeps track of translation in a table

<img width="509" alt="Screenshot 2024-11-04 at 1 21 18 PM" src="https://github.com/user-attachments/assets/507b69bf-7f02-444e-9a0d-92ce5b29fd01">

Routers - devices that "route" traffic between different networks (think Post Office)
 - Can create routing rule to control which networks can communicate
 - Can create access control lists (ACLs) to drop certain types of traffic
   - spoofed addresses
   - certain protocols

## Network Based defenses: Firewalls

Device that controls traffic in and out of a network based on ruleset

<img width="313" alt="Screenshot 2024-11-04 at 1 23 47 PM" src="https://github.com/user-attachments/assets/ba599107-c189-479e-92c9-9971d1589a7e">

### Layer 4 firewalls

Rules based on layer 3
 - IP addresses of both internal and external computers
   - ex allow all external systems to 170.129(public).20.101
   - Allow 153.104.15.6 to 170.129.118..112
   - Allow 153.104.15.0/24 to 170.129.18.0/24
   - Deny any to 170.129.15.0/24

And Layer 4 "Port Numbers"
 - Such as Port 80 (HTTP), 443(HTTPS), 3389(RDP)
   - ex allow all external systems to 170.129.20.101 on port 80
   - Allow 153.104.15.6:3389 to 170.129.118.112:3389
   - Allow 153.104.15.0/24 to 170.129.18.0/24 on port 443
   - Deny Any to 170.129.15.0/24 on port 3389

### Layer 7 Application Firewalls

Newer firewalls, can inspect entire packet - including the data

Can set rules on layers 3 and 4 plus
 - Info in the data such as URLs
 - Particular applications, regardless of ports

Examples:
 - Allow port 80(HTTP) but block facebook
 - Allow port 80(HTTP) to 170.129.20.101 but block if URL contains "/admin.php"

## Network Zoning

Designing networks to improve security by:
 - Placing systems with similar security requirements in "zones" protected by firewalls
 - These requirements can include:
   - Services they run
   - who accesses them
   - who manages them
   - operation criticality
   - data they store/process
   - regulatory requirements

## Case study network

20,000+ node network managed by central team

two primary data centers with 1,000+ servers

Historical use of firewalls
 - perimeter firewalls with minimal ruleset to put in a few years ago
 - a few firewall protected vlans om data center for certain administrative and research system
 - other data center vlans a "hodge-podge" of administrative, academic, and research systems

### Project Overview

Move all servers into security "zones" behind network firewalls
 - recognized best-practice (ISO, NIST, SANS, CSC)
 - hardware firewalls required by policy and regulations (PCI, FISMA)
 - asset-based as opposed to perimeter approach to network traffic flow policy

### Goals

Place all data center servers behind hardware firewall

Simplify rulesets as much as possible
 - administrative access
 - services
 - user access

Quicker troubleshooting and incident response

Improve intrusion prevention and monitoring

Defense in depth

## Firewall contexts

Context - Firewall contexts can be viewed as virtual firewalls on the same hardware

Reasons for configuring separate contexts include:
 - simplify rule sets while maintaining security requirements
 - isolate systems according to security requirements
 - comply with policy and regulator controls for isolation, monitoring, and logging

### Planned Contexts
 - PCI: Systems processing credit cards
 - HIPAA: Systems processing/storing Protected Health Info (PHI)
 - ITS: Systems administered exclusively by central IT team
 - General: Systems administered by central IT, other IT, and/or vendors
 - Management: Systems used to manage network devices, building control or other embedded devices
 - Other possible:
   - research projects
   - professional schools (tuck business, thayer engineering)

## VLAN groups

Grouping VLANS within context. These can include:
 - DMZ: VLANS with systems directly accessible by internal and or external users
 - Production: production systems only directly accessible by administrators and load balancers
 - dev/non-prod: development and/or non-production systems
   - Firewall rule update testing
   - allows different inbound, outbound and back-end rules
   - policy requirement and best practice
   - minimal impact for admins (different IP and checkbox on request)
 - DMZ and Production will have both public and private (10.x) VLANs

<img width="624" alt="Screenshot 2024-11-04 at 1 50 16 PM" src="https://github.com/user-attachments/assets/579b8e29-8f2c-4d3d-a0f7-54afcc913313">

<img width="568" alt="Screenshot 2024-11-04 at 1 50 52 PM" src="https://github.com/user-attachments/assets/44c249b3-b9b3-4a2d-8c53-5c56c5c77902">

# Access-Lists on Cisco

Access-lists provide basic firewall capabilities on cisco routers

Two types:
 - Standard
   - Apply to source IP address or network only
   - layer 3
 - extended
   - apply to source and destination ip address and/or network
   - can also create rule for TCP ports
   - layer 3 and 4

## Creating access lists

Two-step process
1. In global config mode - use ip access-list command to create list
2. Apply list to interface with ip access-group command
   - interface config mode
   - specify in or out
   - does list apply to packets entering interface (in) or leaving interface (out)

### Step 1: Extended and standard

Standard is: `ip access-list standard [name of list]`
 - Then rules: permit/deny [ip address] [wildcard mask]

Extended: `ip access-list extended [name of list]`
 - rules: permit/deny protocol [source ip] [wildcard mask] [dest ip] [wildcard mask] (port)

<img width="488" alt="Screenshot 2024-11-04 at 1 57 14 PM" src="https://github.com/user-attachments/assets/ae450248-ce90-406e-b6a7-0906e0423e40">

<img width="513" alt="Screenshot 2024-11-04 at 1 57 26 PM" src="https://github.com/user-attachments/assets/3581eaff-02b8-49fd-82fe-edeed11a0a5e">

<img width="589" alt="Screenshot 2024-11-04 at 1 57 55 PM" src="https://github.com/user-attachments/assets/ed71b70f-206a-4853-bf58-63a19ca4826a">


