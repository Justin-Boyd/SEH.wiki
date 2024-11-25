# Scenario:

## Securing the Network Frontier

You are an ambitious Cybersecurity Analyst at Guardian Digital, a cybersecurity solutions firm. Your new mission is to enhance the network security of FinancePlus, a client experiencing operational disruptions due to undetected network vulnerabilities.

Upon initial assessment, you identify that a thorough network scanning is imperative to discover and rectify these vulnerabilities. The unknown is the real threat and the first step to mitigation is a deep understanding of the network landscape.

Your immediate goals are outlined as follows:

* Network Mapping: Utilize network scanning tools like Nmap to create a comprehensive map of the network, identifying all active hosts, open ports, and services running on these ports. This will lay the groundwork for a more in-depth vulnerability assessment.
* Vulnerability Identification: Leverage the network map to identify potential vulnerabilities, such as outdated software, misconfigurations, and unauthorized devices that could serve as entry points for attackers.
* Remediation and Fortification: Prioritize and address the identified vulnerabilities, fortifying the network against potential intrusions. Simulate evasion techniques to test the effectiveness of the firewall and intrusion detection systems, refining configurations to ensure robust defense mechanisms.

By meticulously scanning and securing the network, you aim to significantly uplift FinancePlus's resilience against cyberthreats, ensuring continuous operations and safeguarding critical financial data. Through this endeavor, you aim to demonstrate the pivotal role of proactive network scanning in establishing a robust cybersecurity infrastructure.

## Task 1: Define the Dependencies

* What external factors can affect the outcome of the scenario?
* What are the potential risks and challenges associated with the scenario?
* What are the resources needed to successfully navigate the scenario?
* What skills or knowledge must be acquired before tackling the scenario?

## Task 2: Assess the Needs

* What are the potential risks or consequences of not addressing the needs of the scenario and how can they be mitigated?
* What ethical considerations must be taken into account when addressing the needs of the scenario?
* How can the scenario be evaluated to determine whether the identified needs have been effectively addressed?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What resources (e.g., materials, personnel, time, budget) are needed to implement the solution?
* How can the solution be broken down into smaller, manageable tasks?
* What priority should be given to tasks required to implement the solution?

# Lesson Companion

## Network Scanning

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Introduction to Network Scanning

1. What is the primary purpose of network scanning in cybersecurity assessments?
2. How does analyzing service banners and default ports contribute to cybersecurity assessments?
3. What are the main aspects of network scanning?
4. What discoveries can be made through network scanning?
5. Explain why identifying the network layout and available hosts is considered a crucial stage in preparing an attack.
6. How does knowledge of the available services on a network aid in searching for vulnerabilities?
7. What information can be obtained by finding the IPs of online hosts during network scanning?
8. In what way do fingerprints assist in identifying vulnerabilities in the network?
9. What is the purpose of the TCP 3-way handshake in establishing a connection between two devices?
10. List the steps involved in the TCP 3-way handshake and briefly explain each step.
11. What role does the SYN flag play in the TCP 3-way handshake and when is it used?
12. Briefly describe the functions of the TCP flags: ACK, FIN, RST, PSH, and URG.

## Nmap Basics

1. What is the primary purpose of Nmap?
2. List three key features of Nmap.
3. Who are typical Nmap users? What is Nmap commonly used to achieve?
4. Name two types of Nmap scans mentioned in the text and briefly describe how they work.
5. Explain the significance of root privileges in certain Nmap scans and interactions.
6. What does the -F flag do in Nmap and how does it differ from the default scan?
7. What is the purpose of Nmap fingerprinting and what are the two main fingerprinting types?
8. Describe the process of OS fingerprinting using Nmap, including the flag associated with it.
9. How does Nmap perform service/version fingerprinting and which flag is used to execute the process?
10. In the example of service/version fingerprinting, what information is revealed about the target host?
11. Explain the SYN scan (-sS) in Nmap, including its characteristics and benefits.
12. What is the purpose of the connect scan (-sT) in Nmap and how does it differ from the SYN scan?
13. What does the UDP scan (-sU) identify and how does its scanning process differ from TCP scans?
14. In the UDP scan example, which open UDP ports are revealed on the target host 192.168.1.101?

## Advanced Nmap Features

1. Why is host discovery considered a crucial preliminary step in network scanning?
2. What is the purpose of the -sn flag in Nmap's host discovery and how does it affect the scanning process?
3. Explain the significance of using the -PE, -PS, -PA, and -PU flags in the context of host discovery.
4. In the example, which command is used for both host discovery and port scanning and what information does it reveal about the identified hosts?
5. What is the Nmap Scripting Engine (NSE) and how does it enhance Nmap's functionality?
6. List three categories of scripts available in the NSE and briefly describe their purposes.
7. Where can pre-written scripts be found in a typical Nmap installation and how can they be used?
8. In the example provided, which command is used to run vulnerability scripts on the target host and what information does it provide?
9. Why is the evasion of firewalls and intrusion detection systems (IDS) considered crucial in ethical hacking and penetration testing?
10. Explain the purpose of the -f flag in Nmap's evasion techniques and how it contributes to avoiding detection.
11. What is decoy scanning and how does it help obfuscate the origin of a scan?
12. How does source port manipulation in Nmap contribute to bypassing firewall rules?
13. Describe the idle scan technique in Nmap and how it helps avoid detection by hiding the scanner's IP.
14. In the example, which command is used to initiate a fragmented scan with decoy IPs and what is the intended outcome of using these evasion techniques?