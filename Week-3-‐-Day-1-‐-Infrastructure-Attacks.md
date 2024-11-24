# Enumeration

Enumeration in cybersecurity involves the detailed gathering of information about target systems or networks. This process is crucial for identifying potential vulnerabilities and security gaps. It's a key step in both offensive and defensive security, enabling a deeper understanding of the target's infrastructure. This segment focuses on the significance and methodology of enumeration in the cybersecurity landscape.

## Terminology

Vulnerability:
* A weakness or flaw in a system, software, or hardware which can be exploited to cause harm or unauthorized access.
* Example: A bug in software that allows unauthorized data access.

Exploit:
* A piece of software, set of commands, or sequence of data that takes advantage of a vulnerability to cause unintended behavior.
* Example: Code that uses a software bug to bypass security measures.

Payload:
* The part of the malicious software that performs the harmful action on the target system or network.
* Example: A code that encrypts files in a ransomware attack.

## Common Vulnerabilities and Exposures

* Common Vulnerabilities and Exposures (CVE) is a list of publicly known cybersecurity vulnerabilities and exposures, each assigned a unique identifier (e.g., CVE-2021-12345) for standardized reference, aiding security professionals in identifying and discussing specific vulnerabilities in a common framework.
* The standardization provided by CVE facilitates the sharing of data across different vulnerability databases and security tools, which is crucial for coordinated security efforts, responses, and the evaluation of security tool coverage.

## Search Engines

[https://www.cvedetails.com/](CVE Details) - An excellent website that documents various CVEs, including the severity and practicality, as well as an overview of affected products.
[https://www.exploit-db.com/](Exploit-DB) - A vast archive that gathers exploits, shellcodes, security papers, and other security related information including the Google Hacking Database. Exploit-DB has an offline search tool called SearchSploit.
[https://nvd.nist.gov/](NIST NVD) - The National Vulnerability Database (NVD) is a U.S. government repository that provides data on software vulnerabilities, misconfigurations, and impact metrics.

![Search Engines](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Search%20Engines.png)

## SearchSploit

* SearchSploit is a tool that provides portability to Exploit-DB, excluding the Google Hacking Database.
* SearchSploit is pre-installed oin Kali Linux, but it can also be downloaded for Mac and Windows.
* To update the SearchSploit database, use searchsploi t -u.
* To search for exploits, use searchsploi t [term].
* To download the script, run: searchsploit -m [full path].
* Change the script permissions and run the code.

![SearchSploit](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/SearchSploit.png)

## Consider the Real World Scenario

* Discuss the effectiveness of advanced enumeration techniques in identifying vulnerabilities in FinancePlus's infrastructure. Explore the role of tools like SearchSploit in this context.
* Examine how the use of CVE and exploit databases like Exploit-DB can aid in understanding the exploits used against FinancePlus. Consider strategies for mitigating these exploits to prevent future attacks.

## Knowledge Check

What is a vulnerability in the context of cybersecurity?

A. A type of exploit designed to take advantage of system weaknesses.

B. A strength or feature in a system, software, or hardware that enhances security.

C. A weakness or flaw in a system, software, or hardware, which can be exploited to cause harm or unauthorized access.

D. A payload delivered to a target system to gain unauthorized access.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the main purpose of Exploit-DB?

A. To catalogue a large number of CVEs with detailed exploitations.

B. To provide a bidirectional, interactive, text-oriented communication facility.

C. To provide a secure channel over an unsecured network in a client-server architecture.

D. To gather exploits, shellcodes, security papers, and other security-related information.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

SearchSploit is not included in Kali Linux and does not allow for offline exploit searches.

<details><summary>Answer</summary>
  <pre>
  False -  SearchSploit is actually pre-installed on Kali Linux and it does enable offline exploit searches from Exploit-DB, contrary to the claim in the question.
  </pre>
</details>

## Summary

* Enumeration in cybersecurity involves identifying vulnerabilities within systems that could potentially be exploited to cause harm or unauthorized access.
* Tools and databases like Exploit-DB, CVE Details, and SearchSploit are instrumental in collating and identifying known vulnerabilities and exploits.
* SearchSploit, pre-installed on Kali Linux, enables offline exploit searches, facilitating the process of vulnerability identification and mitigation.
* Understanding terminology like vulnerability, payload, and exploit, and utilizing databases to discuss vulnerabilities within a common framework like CVE, is crucial for cybersecurity professionals to effectively discuss, analyze, and mitigate security risks.

# Metasploit Framework

## Intro & Tools

* Metasploit is a framework developed to aid penetration testers in finding and exploiting vulnerabilities.
* MSFconsole is the Metasploit framework's integrated interface. It is a built-in feature on Kali Linux.
* Metasploit is divided into modules that render it extensible and dynamic.
* To prevent database-related problems, run the systemctl commands first. Then, the cache can be rebuilt via db_rebuild_cache.

![Intro & Tools](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Intro%20%26%20Tools.png)

## Metasploit Module Types

Exploits:
* Exploits are pieces of code that take advantage of vulnerabilities in systems to alter or gain unauthorized access. They are the main components that drive the attack forward by compromising the targeted system or application.

Payloads:
* Payloads are scripts or sets of instructions that run after an exploit successfully compromises a system. They define the actions taken on the compromised system, like creating a backdoor, exfiltrating data, or providing a reverse shell for further access.

Auxiliaries:
* Auxiliaries are supportive modules that provide various functionalities like scanning, fuzzing, or sniffing without exploiting any vulnerabilities. They help collect information, identify vulnerabilities, or set up the conditions required for successful exploitation.

Post:
* Post modules run after successful exploitation and are used for further exploitation, data collection, or system manipulation.
* They help in maintaining access and pilfering the system for valuable information.

Encoders:
* Encoders are used to obfuscate payloads to evade detection by security systems.
* They alter the appearance of the payload data while ensuring it remains executable once it reaches the target system.

## Metasploit Commands

* ? - Displays all Metasploit commands.
* show options - Displays module settings.
* show info - Displays documentation.
* show targets - Displays vulnerable targets.

![Metasploit Commands](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Metasploit%20Commands.png)

## Metasploit Module Configurations

| Method | Explanation |
| :--- |  :--- |
| use [name] | Sets the module to be used. |
| RHOST [IP] | Sets the remote target IP. |
| RPORT [port] | Sets the remote target Port. |
| LHOST [IP] | Sets the local IP host. |
| LPORT [port] | Sets the local Port number. |
| exploit | Runs the exploit. |

![Metasploit Module Configurations](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Metasploit%20Module%20Configurations.png)

## Metasploit Scan and Search

Metasploit Scanning
* Scanning involves running nmap from MSFconsole.
* MSFconsole has a large variety of scanners.
* All scans are saved to build the database.

![Metasploit Scan and Search](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Metasploit%20Scan%20and%20Search.png)

Metasploit Searching
* search option will search in all the modules.
* use is a generic handler for an exploit.
* use [name] specifies the module in use.

![Metasploit Scan and Search](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Metasploit%20Scan%20and%20Search%202.png)

## Consider the Real World Scenario

* Explore the use of Metasploit's exploits and payload modules for analyzing and mitigating attacks against FinancePlus. Discuss steps for thorough analysis within Metasploit.
* Discuss using Metasploit's auxiliary and post-exploitation modules to strengthen FinancePlus's infrastructure against future attacks. Identify specific modules or commands to enhance their security posture.

## Knowledge Check

What is the primary purpose of the Metasploit framework?

A. To provide encrypted communication channels.

B. To find and exploit vulnerabilities.

C. To create firewalls and other security barriers.

D. To monitor network traffic in real time.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which of the following Metasploit modules is used for further exploitation, data collection, or system manipulation after successful exploitation?

A. Post

B. Encoders

C. Auxiliaries

D. Payloads

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Encoders in Metasploit are used to obfuscate payloads to evade detection by security systems.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* The Metasploit framework is a potent tool used for penetration testing, specifically for discovering and exploiting vulnerabilities in systems.
* Comprising various modules like exploits, payloads, auxiliaries, post modules, and encoders, Metasploit provides a structured and extensible platform for penetration testers.
* Key commands within Metasploit, such as 'show options', 'use [name]', and 'exploit', are crucial for navigating and utilizing the framework efficiently.
* Metasploit facilitates both exploitation and post-exploitation activities, aiding in data collection and further system manipulation through various interactive shells and encoders.
* With its ability to create and handle multiple connections through payloads and listeners, Metasploit stands as a comprehensive framework for ethical hacking and cybersecurity assessments.

# Bind and Reverse Shells

Shell Definition:
* A shell is a user interface that is used to access an operating system's services. In cybersecurity, it often refers to a remote command interface that allows control over a compromised machine.

Bind Shell:
* A bind shell listens on a specific port on the victim's machine and awaits connections. Once the attacker connects to the specified port, they receive a shell and can execute commands on the victim machine.

Reverse Shell:
* Unlike a bind shell, a reverse shell makes the compromised machine connect back to the attacker's machine. The attacker's machine listens on a specified port and once the connection is established, the attacker gains command execution on the victim machine.

![Bind and Reverse Shells](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Bind%20vs%20Reverse%20Shell.png)

Note: Reverse shells are often preferred as they bypass common firewall rules by initiating the connection from the victim machine to the attacker.

## Common Shells

Telnet
* Telnet (Telecommunication Network) is a protocol used on the internet or local area networks to provide a bidirectional, interactive, text-oriented communication facility using a virtual terminal connection.
* However, it's not commonly used for secure communications as it lacks encryption and can expose sensitive data to eavesdropping.

SSH (Secure Shell)
* SSH is a cryptographic network protocol for operating network services securely over an unsecured network.
* It provides a secure channel over an unsecured network in a client-server architecture, connecting an SSH client application with an SSH server, which is widely used for secure remote administration, file transfers, and other secure network services.

![Common Shells](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Common%20Shells.png)

Netcat
* Netcat is a versatile networking utility that reads and writes data across network connections, using the TCP/IP protocol.
* It's often dubbed the "Swiss Army knife" of TCP/IP due to its functionality, which includes port scanning, transferring files, and port listening, and it can be used to create both outbound and inbound connections, either cleartext or encrypted.

## Metasploit Shells

Metasploit enables the creation of various interactive shells for engaging with compromised systems. Shell types include Command Shell, Meterpreter Shell, Bash Shell, Python Shell, and PHP Shell, each offering unique interaction capabilities. Meterpreter, a robust shell, provides extensive functionalities, such as file system interaction and system data harvesting for post-exploitation activities.

![Metasploit Shells](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Metasploit%20Shells.png)

## Consider the Real World Scenario

* Discuss the use of bind and reverse shells in the FinancePlus attack for maintaining control over compromised systems. Evaluate the risks and benefits of each shell type in this scenario.
* Explore detection and mitigation strategies for bind and reverse shells in the FinancePlus infrastructure. Consider how understanding these shells aids in neutralizing threats and preventing unauthorized access.

## Knowledge Check

What is a bind shell?

A. A shell that binds to a specific port on the attacker's machine and awaits connections.

B. A shell that binds to a specific port on the victim's machine and awaits connections.

C. A shell that connects back to the attacker's machine upon execution.

D. A shell that encrypts communication between machines.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Why are reverse shells often preferred over bind shells?

A. Because they encrypt the communication channel.

B. Because they are easier to set up.

C. Because they initiate the connection from the victim machine, bypassing common firewall rules.

D. Because they listen on a specific port on the attacker's machine.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

SSH (Secure Shell) provides a secure channel over an unsecured network in a client-server architecture.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Bind and reverse shells are methodologies that establish a command-line interface on a victim machine, with bind shells listening on a specific port on the victim's machine and reverse shells initiating the connection from the victim machine to the attacker.
* Common shells include Telnet, SSH, and Netcat, each with distinct functionalities and security levels; SSH is secure while Telnet is not and Netcat is a versatile utility for various network-related tasks.
* Metasploit's various interactive shell types, such as Command Shell, Meterpreter Shell, Bash Shell, Python Shell, and PHP Shell, offer different interaction capabilities, enabling extensive post-exploitation activities.
* Understanding the operational differences and use cases between bind and reverse shells, as well as the functionalities of different shell types, is crucial for effective engagement in penetration testing and post-exploitation activities.

# Payload Creation and Usage

## Payload Creation

MSFvenom is a command-line utility within the Metasploit framework that is used to generate and output all of the various types of shellcode available in Metasploit. It combines the functionalities of the former tools, MSFpayload and MSFencode, allowing for the creation and encoding of payloads in one utility, simplifying the payload creation process for exploit development.
* Payload Selection: -p <payload> specifies the type of payload to generate.
* Local Host & Port: LHOST=<local IP> and LPORT=<local port> designate the IP and port where the connection will be received.
* File Type: -f <file type> sets the format of the payload.
* Output File: -o <output file> sets the name of the output file.

![Payload Creation](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Payload%20Creation.png)

MSFvenom reverse shell payload creation

![Payload Creation](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Payload%20Creation%202.png)

* Payload Selection (-p): Specifies the payload to be used, which in this case is a reverse TCP Meterpreter Shell targeting a Windows system.
* Local Host (LHOST): Specifies the IP address where Metasploit listens for incoming connections from the target, set to 192.168.1.102.
* Local Port (LPORT): Specifies the port number on which Metasploit listens for incoming connections, set to 1337.
* File Type (-f): Specifies the format of the output file, in this case, an executable (.exe) file.
* Output File (-o): Specifies the name of the output file, in this case, reverse.exe.
* Overall: This command creates an executable file named reverse.exe that establishes a reverse TCP connection back to the attacker's machine at IP address 192.168.1.102 on port 1337 when run on the target Windows system.

## Meterpreter Listener

* Once a malicious payload is crafted and delivered to the target system, a listener is crucial to establish the communication channel back to the attacker.
* The MSFconsole provides an efficient way to set up a listener for various payloads, including Meterpreter, a potent Metasploit payload.
* A listener waits for connections from the delivered payload, enabling the attacker to interact with the compromised system.
* It's the counterpart to the generated payload, ensuring that the back-connect functionality works as intended.
* The listener can handle multiple connections, allowing for possible control over multiple compromised systems.

Establishing a Meterpreter listener via MSFconsole

![Meterpreter Listener](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Meterpreter%20Listener.png)

* MSFconsole: Launches the Metasploit framework console.
* use exploit/multi/handler: Selects the generic handler exploit module to handle connections from payloads.
* set payload windows/meterpreter/reverse_tcp: Specifies the type of payload that the handler listens for, in this case, a reverse TCP shell for Windows.
* set LH0ST 192.168.1.102:Sets the lP address where Metasploit will listen for incoming connections from the target.
* set LP0RT 1337: Sets the port number where Metasploit listens for incoming connections.
* run: Initiates the listener and waits for connections from the payload once it's executed on the target system.
* Overall: This demonstration shows how to set up a listener in MSFconsole to intercept a reverse TCP shell from a Windows target system using the payload created by MSFvenom.

## Meterpreter Post-Exploitation

* getuid: Fetches and displays the user identity under which the Meterpreter session is running on the compromised system.
* sysinfo: Retrieves and shows basic information about the compromised system, including its OS and architecture.
* ipconfig: Executes the ipconfig command on the compromised system to display its network configuration.

![Meterpreter Post-Exploitation](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Meterpreter%20Post-Exploitation.png)

![Meterpreter Post-Exploitation](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Meterpreter%20Post-Exploitation%202.png)

* upload: Transfers a specified file from the local machine to the compromised system.
* download: Transfers a specified file from the compromised system to the local machine.
* shell: Initiates a system command shell on the compromised host, allowing for native system command execution.

## Pros vs Cons of Metasploit

| Pros | Cons |
| :--- | :--- |
| Supports automated tasks. | If used on an incompatible system, it will most likely cause it to crash. |
| Contains a large variety of exploits and payloads. | Some modules work partially. There is no guarantee that an exploit will operate on a target system. |
| It can be modular and customized, allowing the creation and import of personal scripts. | Several tasks require manual editing. |
| Has both CLI and GUI interfaces. | The encoders have been overused and are now easily detected by endpoints. |

## Countermeasures

Update Everything
* Constantly updating the system enables users to protect it from automated tools. Automated tools tend to appear after a vulnerability is found. Therefore, keeping the system up to date is recommended.

Endpoint Protection
* Due to their user-friendly nature, automated tools are frequently utilized by many low and mid-level hackers, leading to their rapid identification by antivirus software. Having active endpoint security measures and a firewall in place can prevent attacks.

Being Aware
* Detecting malicious activity cannot undo what has already been done, but it can prevent further deterioration. Detecting an attack in its early stages can prevent huge losses that may occur later.

## Consider the Real World Scenario

* Explore the use of MSFvenom in creating custom payloads to exploit vulnerabilities in FinancePlus. Discuss potential exploitation methods and the effectiveness of different payload types like bind/reverse shells and Meterpreter sessions.
* Discuss detection strategies for MSFvenom-generated payloads in FinancePlus. Evaluate the roles of endpoint protection, system updates, and early detection in preventing payload delivery and execution, as well as in mitigating potential damage.

## Knowledge Check

What is the purpose of establishing a listener after delivering a malicious payload to a target system?

A. To establish a communication channel back to the attacker.

B. To generate additional payloads.

C. To create a firewall rule to block outgoing connections from the target.

D. To encrypt the communication between the attacker and the target.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the primary purpose of MSFvenom in the Metasploit framework?

A. Scanning network ports.

B. Establishing a listener for incoming connections.

C. Executing exploits on a target system.

D. Generating and encoding various types of shellcode.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Endpoint protection measures, such as active security software and firewalls, cannot prevent attacks from automated tools.

<details><summary>Answer</summary>
  <pre>
  False - Active endpoint security measures and firewalls play a crucial role in stopping attacks, particularly from automated tools that are often recognized by antivirus software.
  </pre>
</details>

## Summary

* MSFvenom combines the functionalities of the former tools MSFpayload and MSFencode and is a crucial utility within the Metasploit framework that is used to generate and output various types of shellcode.
* Payload creation involves specifying the type of payload, the local host and port for receiving connections, the format, and the name of the output file, using various flags like -p, LHOST, LPORT, -f, and -o.
* Once a malicious payload is delivered to a target system, establishing a listener is essential for creating a communication channel back to the attacker, with the run command in MSFconsole initiating the listener.
* The Meterpreter payload and listener setup in Metasploit are vital for successful post-exploitation activities, enabling file system interaction, system data harvesting, and further exploitation.
* Awareness and endpoint protection measures are crucial to mitigate the risks associated with payload-based attacks, preventing the success of automated tools and preserving system integrity.