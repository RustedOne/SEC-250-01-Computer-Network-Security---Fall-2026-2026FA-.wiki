Recap - Network Security

Some of the items affecting CIA in Network Security are:
Network Access attacks
DoS/DDoS Attacks
Reconnaissance attacks

Closed Networks:
Historically, networks were “closed”. Access was limited to known machines.

Open Network:
“Open Networks” allow for more flexible connections via the Internet

3 Basic FW Functions:
Packet Filtering
The Firewall inspects every packet, then compares it to filtering rules.
Does not remember the network state, also known as stateless firewall.

Stateful Packet Filtering
Tracks the network state for all entries and exits.

Application Level Gateways (Proxy)
Looks at packets for almost all transport layers, where the others look only at layers 2 and 3.

Packet Filters usually permit or deny network traffic based on:
Source and destination IP addresses
Protocol such as TCP, UDP, or ICMP
Source and destination TCP or UDP port addresses
IP fragmentation flag
Direction of packet (inbound or outbound)
Physical network interface

IPv4 headers contain:
IP Source Address
IP Destination Address
IP Protocol

TCP packet headers contain:
Source port
Destination port
Flags Field

Packet Filtering Firewall Rules
How might you create the following Packet Filtering Firewall Rules?
Allow email and HTTP services, but block services formatted as TFTP and Telnet?
Block all incoming connections from outside systems except for SMTP connections?
Allow port 443 for all service destination addresses?

Packet Filtering: Pros and Cons:

Pros:
Simple rules to create individually
Allow or Deny
Strategically placed Packet Filter Firewalls can protect an entire network
Packet Filtering is widely available as Access Control Lists (ACL)

Cons:
Requires the right strategy to configure it right globally
Once configured, it’s difficult to test all rules work correctly
Doesn’t remember the network state of previous packets
Vulnerable to spoofing attacks

Inspects packets from Data Link to the App layer, then determines whether or not to let it through

App Level Gateways (App Proxy):
Pros
Denies direct connections between internal and external
User-level authentication
Inspected up to Application Layer

Cons
Takes more CPU + RAM
Slower
Doesn’t support every application protocol
New applications need new proxies

Bastion Host
Single Boundary
FW between networks
Staging Area (DMZ)
Separates trusted network from Internet
Filters DMZ traffic
Multiple Firewalls
Allows for further control and security

Firewall Best Practices:
Block…
Inbound traffic from non-authenticated systems
Inbound ICMP
Inbound SNMP
In and outbound traffic from private addresses
Traffic by default, then add services as needed
Logging and Monitoring

Test rules multiple times!

Intrusion Detection / Prevention Systems (IDS/ IPS):
Intrusion Detection & Prevention Systems complete Firewall setups by inspecting traffic.
IDS/IPS Terms
True Positives
True Negatives
False Positives
False Negatives

Types of IDS - Host Based:
Single System
Software -based
Single point of failure (SPOF) and takes up resources

Types of IDS - Network Based:
Pros:
Same set-up as Host-based
Sensor devices alert for network attacks via central IDS device
Cons:
Far larger, greater visibility
Takes more network bandwidth
Longer time to get rid of False Positives

Detection Methods:
Signature- Based:
Only detects known threats
Simplest detection method

Anomaly Based:
Based on normal network behaviour
Looks for things that break the pattern

Qualities of Effective Anomaly-Based IDS:
Include a robust baseline profile for the entire network and segments.
Example profiles include:
Web app remote logins by specific users
Specific acceptable password design
Traffic for peak and non-peak hours
Connectivity patterns; mobile, external network, etc.

Types of Anomaly:
Protocol Anomaly:
Looks for unusual, incorrect, or illegal requests and formats in protocols and RFCs. Examples include:
Corrupt Checksum
Misuse of protocol and protocol service
Unusual TCP segmentation and flags
Protocol on non-standard port
Statistical Anomaly:
Works from a baseline profile for network traffic

Responses by IPS:
Block/Deny the next packet
Terminate network session via reset
Drop packet from source
Re-configure the Firewall

Deploying IDS/IPSs:
Detective/Passive/SPAN mode
Watches via a switch SPAN port(s)
Tap Mode
Watches via Tap device
In-line Mode
Placed in front of network traffic and watches






