Access to info by unauthorized persons/programs/devices
Modification to info by unauthorized persons/programs/devices
Destruction of info by unauthorized persons/programs/devices

This means any type of access to info needs to be protected

AC can be implemented in various ways:
Locking your stuff
Logins and passwords
Encryption
Digital signatures

Data ownership:
Data Owner - 
Owns the data.
Data Administrator - 
Maintains the storage of data and who has access to data.
Data Architect -
 Design the methods in which the data is stored and accessed.
Vendor(s) - 
Sellers of data.

How does this function with AI:
Confidentiality
Making sure only those who are intended to see that data, can.
Integrity
For data administrators, this means ensuring that the data being entered is accurate and consistent.
For a vendor, this means accuracy and consistency of the stored data.

Some basic protections:
Checksums or hashes are the results of a hashing algorithm being used
If a hash of a file being transmitted is the same on origin and destination, then the file hasn’t been modified in transit.
Hashes like MD5 and SHA1 are often available to users to check that a download was successful 
You can also set alerts on files using monitoring software
Encryption can be used to prevent people from accessing files, and therefore modifying them

Access Control:
Network Access
Must be restricted, protected, and monitored
System Access
Servers, printers, or any other shared device on the network
Data Access
Accessing and modifying files, documents, and databases
Data should be restricted, protected, and monitored

AAC:
Main driver for AC in an organization
Ensured through policies and procedures
Requires appropriate and accurate description of roles and responsibilities
Separation of duties is necessary
Various AC strategies support this

Access rights:
Certain info must be read-only, so it can be seen but not changed
Some people may need the ability to change or modify content
Others may need to create new files or delete current ones
Individual and group policies can be used

Policy Examples: 
Hiring
Disipline
Termination
AccountSetup

Some tech controls:
Passwords
Smart Cards
Encryption
Network Access
Routers, Switches, and Cables
System Access
Operating Systems, Applications, Services, Data

Network Segregation:
Let's say you’re working as an IT service provider organization and you work for two competing banks. Its crucial that the info pertaining to one bank is not accidentally or intentionally accessed by the personnel who work for the other bank.

Perimeter Security
Some of the important controls to note are electric fences, microwave barriers, CCTV camera, and sensor-based intrusion detection systems. 
Security Guards
Badges, IDs
Biometrics

AC strats:

DAC
Discretionary Access Control
“You specifically”
MAC
Mandatory Access Control
“Government said so”
RBAC
Role Based Access Control
“All of these jobs”
ABAC
Attribute Based Access Control
“Anyone doing this”

Implimentation:
Access Control List (ACL)
Determines which users and process are allowed access
File System Permissions operate as an ACL
Read, Write, modify/eXecute

Network ACl:
Acts as a network filter to filter out undesired traffic
Not as sophisticated as a firewall or other network security devices
As simple as permitting or denying hosts inside the organizational network
Normally configured on routers or switches
When network packet arrives, router checks the ACL
ACL is implemented at the network layer of the TCP/IP

AAA:
Authentication:
Process of verifying users by their profile
Name
Passwords
Phone numbers
Digital signatures and certificates

Authorization:
Process of enforcing policies and access
Time restrictions
Resource access
Restrictions
Multiple or single access

Accounting:
Measures resources users consume
Amount of system time
Amount of data sent/received
Logged usage info
Uses protocols like RADIUS, TACACS+, and Kerberos*

IDAM is a framework containing processes, technologies and policies for managing digital identities & providing authentication and authorization controls ensuring data integrity
Enabling single ID across organizations & networks
Helps protect resources from unauthorized access & comply with security regulations
Comprised of People, Processes & Tech to manage user ID & access
Provides correct info to the right user at the right time