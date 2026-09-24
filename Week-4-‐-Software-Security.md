Why do we need software security?:
Increased use of software and web-based applications and Internet of Things (IoT) devices gaining popularity. Most are not using the best/updated practices.
Imagine what could go wrong for software programs that use or access information relating to areas such as Aviation or in the Medical field. Why might updated security policies be necessary?

Counter Mesures:
Completeness of Inputs:
Ensures nothing important is missing.
Data in Transmission:
Ensures data was not lost or altered.
Data in Storage:
Ensures that data remains accurate, unaltered, and consistent overtime. 
Correctness of Updates:
Ensures update(s) applied the correct values.
Correctness of Inputs:
Ensures present data is valid and safe.
Completeness in Processing:
Ensures the system performed all the steps.
Correctness in Processing:
Ensures the system performed steps correctly.
Completeness of Updates:
Ensures all updates occurred everywhere they should.

Vunribulites:
Misconfiguration
Invalid Input(s)
Not Patching Known Vulnerabilities
Permissions
Downloads
Login/Logout Issues

Vunribilites:
Bad Configurations
Unnecessary and/or Not Trusted Add-Ons
Extensions; Puzzle Piece Icon on Browser
Pop-Ups
Ads or icons that cover the screen, preventing the user from the using the web page until they interact with it.
Scripts
Malware/Executables can be Run

Vunribilites, but web severs:
Default Users/Permissions not Changed
Sample Files/Scripts not deleted
Default Configurations not Changed
Directory Permissions
Defaults and Bad Set-Ups
No Patches
No Firewall Configurations

SQL injection attacks:
SQL = Structured Query Language, a very common 
		 language for databases.
Examples of SQL:
SELECT ROLE from USERS where login=’jones’ and password=’123456’
UPDATE USERS SET phone=’1-234-567-8910’ where name=’smith’
DELETE from USERS where name=’smith’

Used to:
Understand database structure and contents
Getting data from database
Adding / Modifying / Dropping Data
Bypassing Authentication
Executing Commands Remotely

Most web apps have a form for data entry and are associated with a database.
SQL injection can be used to retrieve information from a database or update a customer record.

Command Injection prompts:
Command Injection Attacks: An unsanitized input field allows for user data to enter into the system shell along with a legitimate prompt.
Example:
Ping 168.12.0.28 && dir
	Lists all directory contents
Example: (Linux)
	Ping 168.12.0.28; cat /etc/passwd
Lists the contents of the passwd file (system account info)

Normal Program Operations:

Computer  programs take inputs & does computations on them. Modern programs call functions to perform common tasks.

Inputs, such as a return address for a function call, are stored in a stack.

Buffer Overflow attacks:
Buffer overflow attacks occur when an application writes more data to a memory location than what it can hold, overlapping data into the next adjacent memory space.

Cross site scripting:
When inputs are not validated, attackers can embed a script into an input field.

It can be stored by the server and then passed to another user that then has it execute in their browser. 
Javascript was one of the first languages providing interactive web functionality.

Security was not a major concern at the time of implementation.

XSS Injections can perform many actions.

<script>alert(‘hi’)</script>
is a basic javascript
popup alert. 

What happens
when someone does this
to a web form?

Cookies:
Cookies are small files stored to maintain your data:
Settings / Preferences
Session Utilization
Authentications
The peaple that made this had alot of forsight
Web applications would be more secure without Javascript & cookies; but would people want that?

Good prevention:
Validate all inputs:
Memory bounds, acceptable values, etc.
Configure Web Applications appropriately 
Patch EVERYTHING!
Web Server, App Server, Database Server, Browsers, etc.
Don’t save your credentials in a web browser
Log off once done with a Web Application

Authentication:
To further protect data, we can take steps to ensure the site we connect to is legitimate and data is not readable by people who should not be able to see it.

Week 4
Fake money is very bad

The only way to own a farm is to inherit one

Check the links to the lessons for malware. Not very smart. Hm.

Pop-up malware might not even be sophisticated enough to harm a computer or survive a restart; interesting. 

Compare Wireshark to a 3-year-old asking constant questions

Plausible deniability, a good friend to have (What are? Politicians now?)

Each packet has a few different fields, like Russian dolls

Top layer holds the important information; bottom layer holds the raw data.

Cut the network connection if you believe that the network or what came over the network was malicious. 

If you try to connect to a web server and it does not have anything available, you will most likely get an error message.

Getting the name of a website is a very useful tool to have, as it allows you to see what's going on. 

Http = No security/Encryption

Https = Secure/encrypted

