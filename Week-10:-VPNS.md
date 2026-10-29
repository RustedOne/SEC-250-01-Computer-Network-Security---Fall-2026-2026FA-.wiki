There are 2 main ways for organizations to connect their networks with outside partners / vendors and internal, remote staff:
Dedicated Leased Lines
Shared network bandwidth 
With existing lines

Dedicated Leased Lines
WAN Connections that are:
Non-shared
Physically private
Expensive
Not always the best option for an organization.

Shared Lines are public WAN connections.

Virtual Private Networks (VPNs) create a “virtual” tunnel connection routed through Internet from a company’s trusted network to the remote office / workstation.

The CIA of VPNs:
VPNs encrypt data before passing it through the tunnel to ensure Confidentiality of all data sent through.

Data Integrity and Authenticity are also maintained before creation of the tunnel.

VPN does not impact Availability.

VPN Advantages
Cost Savings
Secure Remote Access
Seamless Integration
Extranet Connections
Low Maintenance

Types of VPN
Remote Access 
(host-to-site)
Site-to-Site
(Intranet and Extranet)

Remote Access VPN
Connection between the user and the LAN.
Host-to-Site
Remote employees, once they connect to the Internet, use their VPN client to connect to corporate LAN.

Site-to-Site VPN:
Connects one LAN to another LAN over Internet
Tunnel created between 2 VPN gateways.
VPN gateways are responsible for authentication, network traffic, encryption and integrity.
Once a VPN gateway receives encrypted data, it:
strips headers,
decrypts  content,
Relays unencrypted data toward the target host inside the trusted LAN.

Types of Site-to-Site VPN:
Intranet Based:
Creates “single internal LAN” within an organization via different locations and LANs using VPNs.
Extranet Based:
Multiple organizations create additional, but limited network access between themselves to share certain resources and access.

VPN Protocols
VPNs support secured communication over public network(s):
Each party should know…
How  they securely communicate
How they encrypt data
How they exchange decryption keys 
… so that each party can transmit information securely.

VPN Connection has two phases:
Both parties establish a secure connection by identifying themselves as genuine parties & exchanging keys to support data encryption/decryption, and data integrity.
Data transfer happens with encrypted data, where only two parties know the keys.

For a secured connection, VPN protocols should support:
Tunneling
Data Authentication
Data Integrity
Data Encryption
Anti-Replay Services

Tunneling:
Definition:
Encapsulation of one type of data packet within another data packet.
Example: IP packet is wrapped around PPTP (VPN tunneling protocol) & transmitted.

Data Authentication & Integrity:
Data authentication guarantees authenticity of two parties communicating with each other.

How are the I and A of the CIA triad fulfilled?

Anti-Replay Services:
Anti-Replay Services prevent adversaries from intercepting and changing packets. It's usually done by assigning a unique sequence number to each encrypted packet.

Network Data Encryption:
Implementation of VPNs are based upon one of the following products:

Point-to-Point Protocol (PPP):
Full-duplex simulations and bi-directional operation: two directly connected network nodes can transmit and receive packets simultaneously.
Delivered in order.
Two separate channels
Common solution for easy connections.
Point-to-Point Tunneling Protocol (PPTP) allows PPP to be tunneled through IP networks. It provides congestion control and encryption for PPP packets.

Point-to-Point Protocol:
Initially designed for ISP to service dial-in lines.
Needed to assign addresses and authenticate users.
How do we get PPP across various ISP networks using TCP/IP?

Death of PPTP:
PPTP is considered an obsolete protocol due to unfixable vulnerabilities in its MS-CHAPv2 authentication and MPPE encryption, which can be cracked in hours.

Layer Two Tunneling Protocol (L2TP):
Layer Two Tunneling Protocol (L2TP) is an extension of PPTP.
L2TP connections are made up of two items: 
Tunnel 
Session
While L2TP tunnels & connects, it does not authenticate nor encrypt data…

Adding IPSec to L2TP:
L2TP is paired up with Internet Protocol Security (IPSec), which runs on Layer 3 of the OSI model.

Main Functions: Authentication, Encryption, and Key Management.

IPSec is a Protocol Suite, or multiple protocols packaged together.

IPSec:
There are 2 main security protocols:

Authentication Header (AH)
Encapsulating Security Protocol (ESP)

There are 2 main modes:
Tunnel Mode
Transport Mode (host-to-host)

IPSec - Security Protocols:
There are two main security protocols:
Authentication Header (AH)
Encapsulation Security Payload (ESP):

Together, AH and ESP provide the full set of security features for IP, and these are configured in a data structure called Security Association (SA).

IPSec - Security Architecture:
Security Protocols:
Authentication Header (AH) and Encapsulating Security Payload (ESP).
Security Associations:
What they are and how they work, how they are managed, and associated processing.
Key Management:
Manual and automated via The Internet Key Exchange (IKE).
Cryptographic algorithms for authentication and encryption.

IPSec - Authentication Header (AH):
Provides authentication of the origin and integrity of the datagram transported between two systems. 
Authentication Headers use a special hashing algorithm and a unique key known only to the sender and receiver; this helps set up Security Association (SA).

There are two modes of Authentication Headers:
Transport Mode
Tunnel Mode

IPSec - Encapsulation Security Protocol (ESP):
Can be used alone or with AH.
Encryption algorithms are specified by the SA during the negotiation phase.
ESP is designed for use with symmetric encryption algorithms: DES, 3DES, RC5, RC4, & AES.
ESP uses a shared key for encrypting and decrypting data, which is exchanged between the two parties.

IPSec - ESP:
ESP has two modes:
Transport Mode
Tunnel Mode

IPSec - Internet Key Exchange (IKE):
Before secure transmission can begin, both the sender and receiver need to negotiate on keys, which are defined in Security Association (SA).
AH is used for authentication and integrity, ESP is used for privacy…
Both parties exchange “secret” keys
Exchange of keys happens through protocol called Internet Key Exchange (IKE).
In summary, IKE uses Asymmetric Keys to establish a secure connection, which then exchanges a shared Symmetric Key for IPSec.

Final: VPNs:
Most medium to large sized organizations have VPNs, so it’s extremely useful to know about how they work.
VPNs are useful for working remotely, traveling, or for privacy. 
VPNs can also be used inside of another VPN to make the connection even more secure, but at the cost of network speed.


