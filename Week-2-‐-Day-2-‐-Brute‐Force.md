# Brute-Force Attack Fundamentals

A brute-force attack employs a trial-and-error method to discover targeted information such as passwords. In offline brute-force attacks, adversaries attempt to crack stored data, while in online brute-force attacks, they try to breach active systems or networks. Automated software generates numerous guesses in both scenarios. The effectiveness of brute-force attacks hinges on time and the complexity of the targeted value, underscoring the importance of strong security measures to thwart such attempts.

## Terminology

Passwords:
* Passwords are secret phrases or strings of characters used to authenticate users and gain access to systems or data.
* They are a fundamental aspect of cybersecurity, acting as the first line of defense against unauthorized access.

Hashes:
* A hash is a string of fixed size, produced by a hash function applying a mathematical algorithm to data, like a password.
* Hashing transforms a password into a hash value, which is stored instead of the actual password for enhanced security.
* When a user attempts to log in, the entered password is hashed and the hash is compared to the stored hash to authenticate.

## Password Weaknesses

* Simple Composition: Passwords lacking complexity (e.g., "password 123") are easier to guess or crack using common attack methods like brute-force or dictionary attacks.
* Reuse: Reusing passwords across multiple platforms increases risk; if one account is compromised, others may follow.
* Lack of Updates: Infrequently changed passwords provide a longer window for attackers to crack or misuse them, especially if they are part of a known breach.
* Inadequate Length: Short passwords are more susceptible to attacks as they have fewer possible combinations, making them quicker to crack.

## Hashing

Hashing Fundamentals:
* Hashing is the process of converting input data, often referred to as a 'message', of any size into a fixed-size hash value using a hash function. This hash value is also known as a 'message digest', underscoring its role in representing the original message in a secure and condensed form.
* The primary goal is to ensure data integrity, quick data retrieval, and authentication.

Hash Function:
* A hash function operates deterministically, ensuring identical hash values for identical inputs.
* Notable hash algorithms like SHA-256 and MOS are designed to execute swiftly and exhibit a low probability of collisions (distinct inputs yielding identical hash values).

![Hashing](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%202/Hashing.png)

## Hashing vs Encryption

* Unlike reversible encryption processes, hashing is unidirectional; once data is hashed, it cannot be reverted back to its original form.
* In authentication scenarios, a user's password is hashed and compared to a stored hash value.
* A match grants access, thus validating data integrity without revealing or storing the original password.

## Hash Types

The primary distinctions among hash functions lie in the length of the resulting hash value and the specifics of the underlying algorithm.

| Hash Name | Description |
| :--- | :--- |
| MD5 | A 128-bit cryptographic hash known for its speed but criticized for its vulnerabilities, notably susceptible to collision attacks. Length = 32 chars. |
| SHA-1 | A 160-bit cryptographic hash. The first practical collision for SHA-1 was found in 2017, showcasing its weakening security. Length = 40 chars. |
| SHA-256 | A 256-bit cryptographic hash widely used in various security protocols and systems, including SSL/TLS and cryptocurrency. Length = 64 chars. |
| NTLM | Utilizes an MD4 cryptographic hash of the user's password. The hash length is 128 bits, represented as 32 hexadecimal characters. |
| NTLMv2 | An enhanced version of NTLM that employs the HMAC-MDS algorithm for better security. The hash length can vary based on the input and system configurations. |

## Attack Methodologies

Guessing Passwords:
* Manual or automated attempts to guess passwords based on user information, common passwords, or systematic combinations.

Default Passwords:
* Exploiting unchanged, default passwords that come with systems, devices, or software, which are often well-known or easily accessible.

Cracking:
* Utilizing software tools to systematically attempt all possible password combinations until the correct password is found.

Phishing:
* Though not a brute-force method, phishing often complements brute-force attacks. Attackers trick users into revealing their credentials through deceptive emails or websites.

## Attack Vectors

Dictionary Attack:
* Utilizes a pre-compiled list of likely passwords, often sourced from real-world data or common password lists, to attempt unauthorized access.

Pure Brute-Force:
* Employs a methodical approach to try every possible combination of characters until the correct password is found, which can be time-consuming and 
resource-intensive.

Mutated Dictionary:
* Enhances a dictionary attack by applying various mutations to dictionary words, such as letter substitution, appending numbers, or changing case, to increase the chance of cracking passwords.

Rainbow Table:
* Utilizes pre-computed hash values for a wide range of potential passwords. By comparing stored hash values against this table, attackers can reverse-engineer original passwords, bypassing the need for time-consuming hash calculations during the attack.

## Consider the Real World Scenario

* Analyze the impacts of the brute-force attack on FinancePlus, focusing on financial, reputational, and regulatory consequences. Consider how client trust and the company's standing in the financial sector might be affected.
* Evaluate the mitigation strategies in the scenario for their immediate and long-term effectiveness. Discuss their role in preventing future brute-force attacks and strengthening FinancePlus's cybersecurity posture.

## Knowledge Check

What is the primary goal of hashing?

A. Data encryption

B. Data integrity and authentication

C. Data storage

D. Data analysis

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which type of brute-force attack employs a methodical approach to try every possible combination of characters?

A. Dictionary Attack

B. Mutated Dictionary

C. Rainbow Table

D. Pure Brute-Force

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Hashing and encryption are both reversible processes.

<details><summary>Answer</summary>
  <pre>
  False - Unlike reversible encryption processes, hashing is unidirectional and cannot be reverted to its original form.
  </pre>
</details>

## Summary

* Brute-force attacks systematically attempt to guess passwords using trial-and-error, categorized into online against active systems or offline against stored data.
* Key terminology includes passwords for user authentication and hashes for data representation, critical in maintaining data security.
* Common password weaknesses, such as simple composition, reuse, infrequent updates, and inadequate length, make systems more susceptible to brute-force and other types of attacks.
* Hashing transforms data into a fixed-size value, ensuring data integrity and authentication without revealing or storing original passwords, unlike reversible encryption processes.
* Hash algorithms, such as MD5, SHA-1, and SHA-256, differ in hash value length and algorithm specifics, with notable distinctions in security and collision susceptibility.
* Attack methodologies include guessing passwords, exploiting default passwords, systematic cracking, and phishing, showcasing a range of tactics employed by attackers.
* Attack vectors, such as dictionary, pure brute-force, mutated dictionary, and rainbow table attacks, employ different strategies to crack passwords, each with varying degrees of complexity and effectiveness.

# Offline Brute-Force Attacks

Offline brute-force attacks occur when attackers obtain authentication data-like password hashes-from a system and attempt to crack the credentials externally. Unlike online attacks, these are conducted without system interaction, allowing for numerous attempts with reduced detection risk. The initial data acquisition often arises from system breaches or leaks, presenting a significant cybersecurity challenge.

## John the Ripper (JTR)

* John the Ripper (JTR) is adept at cracking various password hash types across different systems and applications, making it a versatile tool for password auditing and recovery tasks among cybersecurity professionals.
* With optimization for speed at its core, JTR efficiently leverages multiple processor cores to conduct parallel password cracking. This significantly shortens the time required to crack passwords, even in environments with a vast number of hashed passwords.
* JTR is well-equipped for wordlist and rule-based attacks, allowing users to employ customized or precompiled wordlists along with rule sets for targeted password cracking. This feature enhances the efficiency and success rate of cracking attempts.

![John the Ripper (JTR)](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%202/John%20the%20Ripper%20Example.png)

The key components in this Example:
* --wordlist=/usr/share/wordlists/rockyou.txt: Specifies the path to the dictionary file (wordlist) to be used for the attack.
* --format=NT: This sets the hash format to NT, indicating the use of the NT hash algorithm typically employed in Windows NT and later versions.
* hashes.txt: The file containing the list of hashes to be cracked.

The output shows the loading of the password hashes, provides a mechanism to abort the operation, and displays the cracked passwords alongside the corresponding user accounts.

## John the Ripper Sub-Tools

zip2john:
* Utilized to extract password hashes from encrypted ZIP archives which can then be cracked using John the Ripper.

pdf2john:
* Extracts password hashes from encrypted PDF files, enabling John to attempt cracking the passwords.

ssh2john:
* This sub-tool is designed to extract password hashes from SSH private key files.
* By processing the private key files with ssh2john, users can obtain hashes that are ready for cracking with John the Ripper .

## Hashcat

* Hashcat is recognized as the world's fastest and most advanced password recovery tool. It supports a wide array of hashing algorithms, including MD5, MD4, SHA1, and NTLM, as well as specific hash formats used by various systems, such as those found in MySQL databases. This versatility enables hashcat to effectively tackle a diverse range of password hashing scenarios.
* A notable aspect of hashcat is its ability to harness the computational power of both CPUs and GPUs to accelerate the password cracking process, thus significantly boosting its speed and efficiency in recovering passwords.
* With hashcat, users can extend attacks through specialized rules, offering a layer of customization that can be pivotal in complex password cracking scenarios. Additionally, hashcat comes with built-in performance tuning and benchmarking systems, making it a user-friendly tool for both novices and seasoned professionals.

![Hashcat](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%202/Hashcat%20Example.png)

The key components in this example:
* -a 0: Specifies the attack mode as a dictionary attack.
* -m 1000: Indicates the hash type to be NTLM (Windows NT LAN Manager).
* hashes.txt: The file containing the list of hashes to be cracked.
* /usr/share/wordlists/rockyou.txt: The path to the dictionary file (wordlist) to be used for the attack.

The output details the status of the attack, the hash type, and the mode of input alongside the progress of the attack. It culminates with a list of recovered passwords, showcasing the effectiveness of hashcat in utilizing a dictionary of known or common passwords to crack the hashes.

## Online Services

Online hash cracking services provide platforms to decrypt or crack hashes through various methods, including brute-force attacks. These services often have extensive computational resources, making the process faster and more efficient compared to personal setups. Here's a glimpse into some of these services:

![Online Services](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%202/Online%20Services.png)

CrackStation:
* A well-regarded service that cracks hashes like MD5, SHA 1, and SHA2, among others. CrackStation boasts a highly effective 
hash-cracking service.

Hashes.com:
* Offers free online services to match various hash types, such as MD5, SHA 1, SHA256, and NTLM. It uses rainbow tables to find potential plaintext matches for hash values.

Fast Hash Cat:
* Known for its quick and easy password recovery process, Fast Hash Cat is an automated cracking service that also handles WiFi handshakes. It provides a simple interface for users to crack hashes online.

## Mitigation

Offline brute-force attacks pose a significant threat as attackers can make unlimited attempts to crack credentials without direct system interaction. Employing a robust defense strategy is imperative to mitigate this threat.

Strong Password Policies:
* Enforcing complex passwords that are long, random, and include a mix of characters reduces the chances of successful brute-force attacks.

Hashing and Salting:
* Storing passwords as hashes and using unique salts for each password can significantly increase the time and resources required to crack the passwords.

Regularly Updating Credentials:
* Encouraging users to regularly change their passwords can potentially invalidate any cracked passwords obtained by attackers.

## Consider the Real World Scenario

* Consider the importance of cybersecurity education at FinancePlus, especially regarding password security and user awareness of brute-force attack risks.
* Examine the challenges of monitoring and responding to offline brute-force attacks at FinancePlus. Discuss detection gaps and additional measures needed for effective mitigation.

## Knowledge Check

What is the primary aim of offline brute-force attacks?

A. Causing a denial-of-service.

B. Cracking externally obtained authentication data.

C. Infecting systems with malware.

D. Phishing attacks.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

In the example of John the Ripper, what does the flag '--wordlist=/usr/share/wordlists/rockyou.txt' specify?

A. The attack mode.

B. The format of hashes.

C. The dictionary file to be used for the attack.

D. The file containing the list of hashes to be cracked.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Hashcat only utilizes CPU power for password cracking.

<details><summary>Answer</summary>
  <pre>
  False - Hashcat harnesses the computational power of both CPUs and GPUs to accelerate the password cracking process.
  </pre>
</details>

## Summary

* Offline brute-force attacks represent a significant cybersecurity challenge as they allow attackers to make numerous password-cracking attempts externally, with reduced detection risk, often utilizing authentication data obtained from system breaches or leaks.
* Tools like John the Ripper and hashcat provide versatile and efficient means for cracking various password hash types, with features like parallel password cracking and wordlist and rule-based attacks, harnessing both CPU and GPU resources.
* Online hash cracking services like CrackStation, Hashes.com, and Fast Hash Cat offer platforms with extensive computational resources to crack hashes quickly and efficiently.
* Mitigation against offline brute-force attacks necessitates robust defense strategies, including enforcing strong password policies, employing hashing and salting of passwords, and encouraging regular credential updates to invalidate any cracked passwords obtained by attackers.

# Online Brute-Force Attacks

Online brute-force attacks involve direct interaction with a targeted system to guess credentials through repetitive trials. Unlike offline attacks, these face system security measures which may detect and thwart the attempts. Attackers use automated tools, scripts or bots to generate and try various password combinations. Online brute-force attacks are a significant cybersecurity concern. Implementing defense mechanisms such as CAPTCHA, account lockout policies, and two-factor authentication are essential in mitigating the risks posed by these attack types.

## Hydra

THC-Hydra, often referred to as Hydra, is a highly proficient, parallelized password cracker that facilitates the conduct of brute-force attacks across various protocols. It's recognized for its speed, flexibility, and the ease with which new modules can be incorporated.

![Hydra](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%202/Hydra%20Example.png)

The following are some of Hydra's most notable features:
* Multi-Protocol Support: Supports numerous protocols for conducting brute-force attacks, making it a versatile tool for different environments.
* Modular Architecture: Easy addition of new modules to extend functionality, ensuring that Hydra stays relevant with evolving security landscapes.
* Parallelized Operations: Executes multiple login attempts concurrently, significantly expediting the brute-force process.
* Pre-installed on Kali Linux: Comes pre-installed on Kali Linux, a favored operating environment for penetration testing and cybersecurity assessments.

The key components in this example:
* -l username: Specifies the target username for the password cracking attempt.
* -P passwordlist.txt: Points to the file passwordlist.txt, which contains a list of passwords to try.
* 192.168.1.101: The IP address of the target SSH server.
* -t 4: Instructs Hydra to use four threads, allowing for concurrent attempts and speeding up the cracking process.
* ssh: Specifies the protocol to be targeted, which is SSH in this case.
* -v: Enables verbose mode, which provides a detailed output of each attempt made during the attack.

The output shows the verbose details of each login attempt, along with the identification of a valid password (secret123) for the specified username on the target SSH server.

## Ncrack

Ncrack is designed for high-speed network authentication cracking, helping to ensure robust password policies. Here are some of its notable features:
* Modular Architecture: Allows for the easy addition and modification of new modules to extend functionality.
* Versatile Targeting: Supports a wide range of protocols, including SSH, FTP, HTTP, HTTP S, Telnet, and more.
* High-Speed Operation: Engineered for fast, efficient credential testing across network services.
* Pairwise Cracking: Option for pairwise combinations of usernames and passwords for targeted attacks.

![Ncrack](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%202/Ncrack%20Example.png)

The key components in this example:
* -p ssh: Specifies the protocol to be targeted, which is SSH in this case.
* -u username: Specifies the target username for the password cracking attempt.
* -P passwordlist.txt: Points to the file passwordlist.txt which contains a list of passwords to try.
* -T5: Sets the timing template to aggressive, which speeds up the attack but may increase network load.
* 192.168.1.101: The IP address of the target SSH server.
* -f: Instructs Ncrack to exit after the first found credential.
* -v: Enables verbose mode, which provides a detailed output of each attempt made during the attack.

The output demonstrates that the command successfully discovered the password secret123 for the specified username on the target SSH server.

## Mitigations

Online brute-force attacks expose systems to unauthorized access attempts over the network, aiming to crack credentials. Implementing robust defensive measures is crucial to thwart such threats. The following are key mitigation strategies:
* Account Lockout Policies: Initiating a lockout when recognizing automated login attempts on login pages.
* CAPTCHA Mechanisms: Incorporating CAPTCHA challenges on login pages disrupts automated login attempts, adding a layer of protection.
* Multi-Factor Authentication (MFA): Implementing MFA necessitates multiple forms of identification, creating a substantial barrier to brute-force attacks.

## Consider the Real World Scenario

* Discuss the impact of online brute-force attacks on FinancePlus, focusing on financial risks, customer trust, and regulatory compliance. Consider the consequences of unauthorized access to sensitive data.
* Evaluate the challenge tools like Hydra and Ncrack pose to security, given their advanced features and ease of access. Discuss the escalating threat landscape for FinancePlus.
* Analyze the effectiveness of mitigation measures like CAPTCHA, account lockouts, and multi-factor authentication. Consider additional steps for enhancing FinancePlus's defenses against online brute-force attacks.

## Knowledge Check

Which of the following mitigation strategies requires multiple forms of identification?

A. Multi-Factor Authentication (MFA)

B. CAPTCHA Mechanisms

C. Account Lockout Policies

D. Pairwise Cracking

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

In the context of online brute-force attacks, what is the primary role of account lockout policies?

A. To generate and try various password combinations.

B. To disrupt automated login attempts on login pages.

C. To record the malicious activity to a log file for further analysis.

D. To perform high-speed network authentication cracking.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

CAPTCHA mechanisms can be used to disrupt automated login attempts in online brute-force attacks.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Online brute-force attacks pose a significant threat by attempting repetitive credential trials on a targeted system with automated tools expediting the process.
* Tools like Hydra and Ncrack facilitate these attacks through features like multi-protocol support, modular architecture, and high-speed, parallelized operations, emphasizing the need for robust defensive measures.
* Mitigating online brute-force attacks necessitates implementing account lockout policies, CAPTCHA mechanisms, and multi-factor authentication to deter unauthorized access attempts and protect sensitive systems and data.