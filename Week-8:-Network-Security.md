Networking Fundamentals:
Why do we need network security?
Network security is everywhere, in every single industry. 
It’s one of the most essential components of an organization's cybersecurity. 
At the most simple state, networking allows data transit between devices using binary states of electricity.

Common Networking Components:
Data: What is being sent

Host/Receiver: Where the data is
sent from/goes

Medium: How the data is 
Transmitted: Wired/Wireless

Protocol: A set of rules that
standardize device communication

Common Networking Topologies:
Bus: Uses a single cable all data
Travels through.

Ring: All network wraps around
with a circular direction of traffic.

Star: Uses a single network device
to centralize network traffic.

Other Network Topologies:
Mesh Topology:
A topology consisting of
redundant connections
Hybrid Topology:
A combination of multiple topology types

Common Network Types:
PAN - Personal Area Network
EX: Bluetooth connection

LAN - Local Area Network
EX: PC1 to PC2

WAN - Wide Area Network
EX: A connection of multiple LANS

MAN - Metropolitan Area Network
EX: The entire city of Burlington

Network Threats:
-Internal
Out of Date Security
Employees
-External
Nation State
Cyber Criminals

Common Terms:

Vulnerability
Any weakness in the network 
and devices.

Threat
What can go wrong because of 
the exploit of vulnerabilities or
attacks on assets.

Attack
Unauthorized action with intent to 
cause damage, hinder, or breach 
security.

Network Vulnerabilities:
Networking Devices
Security Devices
Protocols
Weak Policies
Improper Configuration

Each common protocol has a: 
Name
HTTP, HTTPS, DNS, SSH, SMTP
RFC #
2616, 2818, 1035, 4253, 5321
Default Port #
80, 443, 53, 22, 25
TCP (guaranteed delivery) or UDP (faster)
Purpose

TCP 3-Way Handshake:
The 3-way handshake establishes connections:
PC-1: 
Sends a SYN request, asking for permission to connect.

PC-2: 
Responds with a SYN/ACK if open for connection.

PC-1: 
Sends ACK to then begin the connection.

1 - Syn 

2 - Syn/Ack

3 - Ack

How Networks are Attacked:
Attackers need information about:
Network layout: Topologies
Hardware/Software
Configuration settings
Open ports + Services
Vulnerabilities

(It all starts with Reconnaissance!)

Denial of Service Attacks:
Denial of Service Attacks:

Denial of Service Attacks make
network/system resources unavailable
by bringing down a network through a 
huge amount of network traffic.

Denial of Service (DoS)
One source is used to take down
or slow services.

Distributed DoS (DDoS)
Multiple sources are used to take
down or slow services.

DoS and DDoS Attacks:
Denial of Service - (DoS):
Ex: Sending an IP packet larger than the limit of 65536 bytes, causing system error.

Distributed Denial of Service - (DDoS):
Ex: A massive group of botnet computers requesting a resource at once, past a network’s limit.

DDoS and the 3-way Handshake:

SYN Floods:
Attacker sends a bunch of ‘junk’ SYN’s (not meant for real communications), but does consume network/system resources & blocks others from actual communications.
DDoS and the role of TTL:
TTL Floods:
Time to Live floods involve the attacker manipulating the IP headers TTL field which will aid in overwhelming the system. Attackers also may user shorter TTLs to force frequent routing updates.

Applying Network Knowledge:
Your IP address might be 192.168.1.34/24

What would happen if you could craft a ping request that had a spoofed source IP address of 140.211.115.30/24?

What would happen if you sent that request, using the broadcast address as the destination?

SRC IP = 140.211.115.30, DST = 192.168.1.255.

AITM:
Adversary / Man in the middle attacks take advantage of weak encryption to insert themselves between a source and destination. 

This would intercept communications, allowing attackers to read, delete, or alter data before reaching its destination.

Other various Network Attacks:
Spoofing

A device on a network claims a fake
source or destination address.

Tunneling

Bypassing network traffic control
Ex: SSH, VPNs, etc.

Session Hijacking


Attacker takes over a valid session
Between the user and the server.

How to Protect a Network:
Implement Defense in Depth:
Firewalls
Network segmentation
Subnets
VLANS
Session Management 
Admin accounts = admin work only
Change all default configs

How to Protect a Network Pt. 2:
Create and enforce clear and appropriate security policies:
Password requirements
User/Employee training:
Avoid phishing emails

