# Introduction to Network Scanning

Network scanning is the initial step in cybersecurity assessments. It helps understand the network's structure to discover active hosts and identify their services. By analyzing service banners and default ports, one can determine the operating system and potential vulnerabilities, paving the way for targeted attacks or defenses.

## The Main Aspects of Network Scanning

There are a variety of tools used to perform different scans and to search for different kinds of data. The main aspects of network scanning include:
* Mapping the network structure.
* Collecting crucial information about the network.
* Identifying devices on the network.

The tools differ in the protocols they use for scanning and the usage of syntax.

## Network Scanning Discoveries

* Services
* Hosts
* Fingerprinting
* Open Ports

By scanning a network, an attacker can identify its structure and vulnerabilities.
* Network Layout: Understanding the network layout, IP range, and available hosts is part of the reconnaissance stage of the cyber attack cycle. Identifying the different devices on the network will help designate more significant targets.
* Services: Detecting services is useful when choosing which attack vector to use. Knowing the available services on a network will make searching for vulnerabilities much easier.
* Hosts: Finding the IPs of online hosts provides insight into how many devices are currently operating on the network. Those devices can later be inspected carefully in more detail.
* Fingerprinting: Many services and operating systems use banners and network queries that can provide information about versions and the OS being used. Analyzing this data is key to identifying potential vulnerabilities. This process is called fingerprinting.
* Ports: Most services use default ports. If a port associated with a service is open and listening for transmissions, it is a strong indication that the specific service is available on the scanned host.

## TCP 3WH and Flags

The TCP 3-way handshake is a fundamental process in establishing a TCP connection between two devices. It ensures that both the sender and receiver are ready for data transmission and it establishes the connection parameters. The flags are located in the TCP header. They serve to signify a specific state within a TCP communication. Their utility extends to troubleshooting or regulating the handling of a specific connection.

## Steps of the 3-Way Handshake

1. SYN (Synchronize): The initiating device sends a TCP segment with the SYN flag set, indicating a request to establish a connection. It also provides an initial sequence number.
2. SYN-ACK (Synchronize-Acknowledge): The receiving device responds with a TCP segment that has both the SYN and ACK flags set. This acknowledges the received sequence number and provides its own sequence number for the connection.
3. ACK (Acknowledge): The initiating device sends another TCP segment with the ACK flag set, acknowledging the received sequence number. This completes the handshake and the TCP connection is established.

![Steps of the 3-Way Handshake](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Steps%20of%20the%203-Way%20Handshake.png)

## Understanding TCP Flags

TCP flags are used to control the state and flow of a TCP connection. Each flag corresponds to a specific action or request within the TCP protocol.
1. SYN (Synchronize): Initiates a connection. Used in the first step of the 3-way handshake.
2. ACK (Acknowledge): Acknowledges receipt of data or other flags like SYN. Essential in all stages of data transfer.
3. FIN (Finish): Indicates the sender has finished sending data and requests to close the connection.
4. RST (Reset): Resets the current connection. Used to quickly terminate a connection when a packet is out of place or unexpected.
5. PSH (Push): Tells the receiver to process these packets immediately, bypassing any buffers.
6. URG (Urgent): Flags the data as urgent, requiring immediate attention.

## Consider the Real World Scenario

* Explore the ethical boundaries of performing network scanning and vulnerability identification on a client's network. What measures can be taken to ensure that the process adheres to legal and ethical guidelines?
* Analyze the importance of simulating evasion techniques in the Remediation and Fortification stage. How do these simulations contribute to refining firewall and Intrusion Detection System configurations to ensure robust defense mechanisms?

## Knowledge Check

Which of the following is a primary goal of network scanning?

A. Circumventing firewall protections.

B. Identifying active hosts and open ports.

C. Encrypting sensitive data.

D. Eradicating malware infections.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is the purpose of the SYN flag in the TCP 3-way handshake?

A. To finish the connection.

B. To acknowledge the receipt of data.

C. To initiate a connection.

D. To reset the connection.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Network scanning can help identify devices on the network.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Network scanning serves as a pivotal initial step in cybersecurity assessments, aiding in understanding the network's structure, discovering active hosts, and identifying services.
* The process encompasses mapping the network structure, collecting crucial information, and identifying devices on the network with tools like Nmap playing a significant role.
* Understanding the TCP 3-way handshake and TCP flags is essential for establishing and controlling TCP connections between devices.
* Network scanning discoveries, such as network layout, services, hosts, fingerprinting, and ports, are vital for preparing for potential attacks and fortifying the network against them.

# Nmap Basics

Nmap is a versatile and open-source tool used for network discovery and security auditing. It is employed to detect devices active on a network and to identify open ports on these devices, as well as gather other relevant information about the network's hosts.

![Nmap Overview](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Nmap%20Overview.png)

## Nmap Key Features

1. Host Discovery: Determines live hosts on a network.
2. Port Scanning: Identifies open ports on target hosts and can determine the associated services.
3. Version Detection: Determines the software and its version number associated with running services.
4. OS Detection: Determines the operating system and hardware characteristics of devices connected to the network.
5. Scriptable Interactions: Uses the Nmap Scripting Engine (NSE) for more advanced detection and automation tasks.
6. Vulnerability Detection: With appropriate scripts, Nmap can identify vulnerabilities in target hosts.

Usage: Essential for IT and cybersecurity experts, Nmap facilitates network mapping, service management, uptime monitoring, and identifies vulnerabilities effectively.

## Nmap Usage

Nmap Scanning Types
* SYN Scan (-sS): Also known as a half-open scan, sends a SYN packet and waits for a SYN-ACK response to determine if a port is open. Requires root privileges.
* TCP (Connect) Scan (- sT): Completes the TCP three-way handshake to determine if a port is open. Can be run without root privileges.

Note: There are many other scanning types, such as UDP Scan, FIN Scan, Xmas Scan, and more, each with its own use case and flag.

## Basic Command Structure & Flags

![Basic Command Structure & Flags](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Basic%20Command%20Structure%20%26%20Flags.png)

* -p: Specifies ports or port ranges to scan.
* -Pn: Skips host discovery, assumes host is up.
* -F: Fast mode, scans fewer ports than the default scan.
* -T: Sets timing template (higher is faster).
* -v: Increases verbosity level.
* -oX, -oN, -oG: Output control, allows scan results to be saved in XML, Normal, or Grepable format.

Note: Certain Nmap options or scan types necessitate root privileges for execution, ensuring the required permissions to perform more advanced network interactions.

## Nmap Fingerprinting

Nmap fingerprinting involves identifying the operating system and the services running on a target host. This is crucial information for understanding the network and preparing for any further actions. There are two main types of fingerprinting in Nmap:
* OS Fingerprinting: This is carried out using the -O flag. Nmap sends a series of TCP and UDP packets to the target and examines the responses to guess the operating system.
* ServiceNersion Fingerprinting: This is done using the -sV flag. Nmap tries to determine the service and version information of the open ports on the target host by sending crafted packets and analyzing the responses.

## Service / Version Fingerprinting - Example

In this example:
1. Flags -sV and -O enable service/version and OS fingerprinting.
2. Scan reveals versions of SSH, DNS, and HTTP services on target host 192.168.1.101.
3. OS fingerprinting shows a Linux OS with kernel version between 3.2 and 4.9.
4. sudo is used to grant root privileges, essential for OS fingerprinting.

![Service / Version Fingerprinting - Example](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Service%20Version%20Fingerprinting.png)

## TCP Scans

SYN Scan (-sS)
* Also known as a "half-open" scan. 
* Sends SYN packet and awaits SYN-ACK response to determine open ports. 
* Fast, stealthy, and the default for root users. 
* Example: sudo nmap -sS 192.168.1.101

Connect Scan (-sT)
* Completes the TCP three-way handshake. 
* More likely to be logged. 
* Default scan type for regular users. 
* Example: nmap -sT 192.168.1.101

![TCP Scans](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/TCP%20Scans.png)

## UDP Scan

UDP Scan (-sU)
* Identifies open UDP ports and services.
* Connectionless protocol; scanning can be slower and less reliable.
* Command: nmap -sU {target}
* Example: nmap -sU 192.168.1.101

## UDP Scan - Example

In this example:
* sudo is used to run the UDP scan with root privileges.
* Command nmap -sU 192.168.1.101 triggers a UDP scan on the target host.
* The scan reveals open UDP ports 53 (DNS), 67 (DHCP), and 161 (SNMP).

![UDP Scan - Example](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/UDP%20Scan%20Example.png)

## Consider the Real World Scenario

* How can identifying outdated software and misconfigurations through Nmap contribute to enhancing FinancePlus's network security?
* How can host discovery and port scanning features help identify active hosts, open ports, and services running on these ports at FinancePlus?

## Knowledge Check

Which Nmap scanning type is also known as a "half-open" scan?

A. SYN Scan

B. UDP Scan

C. TCP (Connect) Scan

D. Xmas Scan

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Which Nmap flag allows for the specification of ports or port ranges to scan?

A. -T

B. -v

C. -p

D. -F

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The -Pn flag in Nmap is used to enhance the verbosity level of the scan output.

<details><summary>Answer</summary>
  <pre>
  False - The -Pn flag is used to skip host discovery.
  </pre>
</details>

## Summary

* Nmap, an open-source tool designed for network discovery and security auditing, is pivotal for identifying active devices, open ports, and various network characteristics.
* Key features of Nmap include host discovery, port scanning, version detection, OS detection, and the ability to perform scriptable interactions for advanced detection and automation tasks.
* Different scanning types-such as SYN scan, TCP (Connect) scan, and UDP scan, along with various command flags-offer flexibility and control in network scanning endeavors.
* Fingerprinting in Nmap, entailing OS and service/version fingerprinting, provides crucial information for understanding the network and preparing for further actions, exemplifying the versatility of Nmap in cybersecurity assessments.

# Advanced Nmap Features

## Host Discovery

Host discovery is a preliminary step in network scanning that identifies live hosts in a network. It is essential to narrow down the targets for a more detailed scan, saving time and resources.

## Flags for Host Discovery

* - sn: Disables port scan, facilitating host discovery only.
* - PE: Sends an ICMP echo request to the target, a basic ping.
* - PS: Sends a TCP SYN packet to specified port(s) (default is 80) to check for responses indicating a live host.
* - PA: Sends a TCP ACK packet to specified port(s) (default is 80) to check for responses.
* - PU: Sends a UDP packet to specified port(s) (default is 40125) to check for responses indicating a live host.

## Flags for Host Discovery Example

In this example:
* The command sudo nmap -PA -PU -PS 192.168.1.0/24 is utilized for both host discovery and port scanning.
* It identifies two live hosts within the specified IP range and reports open ports on each host.
* For instance, on host 192.168.1.1, port 80 (HTTP) is open and on host 192.168.1.101, port 22 (SSH) is open.

![Flags for Host Discovery Example](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Flags%20for%20Host%20Discovery%20Example.png)

## Nmap Scripting Engine Overview

The Nmap Scripting Engine (NSE) expands Nmap's capabilities by allowing the automation of networking tasks. Scripts are written in Lua and the NSE provides a rich collection of pre-written scripts for various purposes, such as network discovery, vulnerability detection, and exploitation.

## Nmap Scripting Engine - Key Points

1. Script Categories:
* Default: Safe scripts that run without requiring explicit selection.
* Discovery: Discover more information about the network.
* Vulnerability: Identify vulnerabilities in the network.
* Exploit: Scripts that could potentially exploit identified vulnerabilities.
* Others like auth, brute, and broadcast can also be useful depending on the scenario.

2. Using Pre-written Scripts:
* Nmap provides a vast collection of pre-written scripts available in the /usr/share/nmap/scripts/directory in a typical installation.
* These scripts can be used in their current form or as a basis for custom script development.

3. Running Scripts:
* Individual scripts or script categories can be run using the --script flag, followed by the script name or category.
* Example: --script=vuln will run all scripts categorized under vulnerability.

## Nmap Scripting Engine Example

In this example:
* Command: sudo nmap -sV --script=vuln 192.168.1.101
* The --script=vuln flag instructs the NSE to run vulnerability scripts on the target host.
* Results reveal services and any identified vulnerabilities on the target host.

![Nmap Scripting Engine Example](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Nmap%20Scripting%20Engine%20Example.png)

## Firewall and IDS Evasion

Firewall and intrusion detection system (IDS) evasion is a crucial aspect of ethical hacking and penetration testing, helping to avoid detection while scanning. Nmap provides several techniques to bypass these security measures, ensuring a more accurate understanding of the network's security posture.

## Firewall and IDS Evasion - Key Points

Fragmentation:
* Breaks packets into smaller fragments to evade detection.
* Flag: -f

Decoy Scanning:
* Uses fake IP addresses along with the real address to mask the scanning source.
* Flag: -D <decoyl,decoy2,ME, ... >

Timing:
* Adjusts scan speed to reduce the chances of detection.
* Flags: -T0 to -T5

Source Port Manipulation:
* Spoofs the source port to bypass firewall rules.
* Flag: --source-port <port>

Idle Scan:
* Uses a zombie host to perform the scan, hiding the scanner's IP. 
* Flag: -sI <zombie host>

## Firewall and IDS Evasion Example

In this example:
* The command sudo nmap -f -D 192.168.1.2,192.168.1.3,ME 192.168.1.101 initiates a fragmented scan with decoy IPs to obfuscate the origin of the scan.
* Fragmentation (-f) and decoy scanning (-D) flags are used to evade potential firewall or IDS detection.
* The scan results reveal open ports on the target host 192.168.1.101, while the use of evasion techniques helps to reduce the likelihood of detection.

![Firewall and IDS Evasion Example](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%201/Firewall%20and%20IDS%20Evasion%20Example.png)

## Consider the Real World Scenario

* How can utilizing Nmap for host discovery, scripting, and evasion techniques enhance FinancePlus's long-term network security strategy?
* How would these evasion techniques contribute to a more accurate understanding of FinancePlus's network security posture?

## Knowledge Check

What is the primary objective of host discovery?

A. Identifying live hosts in a network.

B. Scanning all ports on a single host.

C. Detecting vulnerabilities on a host.

D. Evading firewall detection.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the purpose of the idle scan in Nmap?

A. To perform a faster scan.

B. To scan without pinging the host.

C. To perform a scan without requiring root privileges.

D. To use a zombie host for scanning, thereby hiding the scanner's IP.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

The Nmap Scripting Engine (NSE) allows the automation of networking tasks through scripts written in Lua.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Host discovery in Nmap serves as the initial step for network scanning, pinpointing live hosts and streamlining subsequent scans, with flags that enable various methods of host identification.
* The Nmap Scripting Engine (NSE) broadens Nmap's utility, allowing for custom automated tasks through a library of scripts that cater to discovery, vulnerability assessment, and even potential exploitation.
* Nmap's evasion techniques aid in circumventing firewalls and IDS, utilizing methods like packet fragmentation, decoy scanning, and altered timing, ensuring stealthier scans and a more nuanced security evaluation.