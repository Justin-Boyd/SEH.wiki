# Scenario:

## Brute-Force Attack on FinancePlus's User Account System

As your journey at Guardian Digital continues, you find yourself facing a new challenge at FinancePlus. The alarm system triggers an alert indicating a potential brute-force attack on the user account system. This type of attack is an attempt by malicious actors to guess passwords by systematically checking every possible combination until the correct one is found. The urgency to address this issue is paramount as a successful brute-force attack could lead to significant financial losses and further tarnish FinancePlus's reputation.

Your preliminary investigation confirms the brute-force attack, revealing that attackers are utilizing both online and offline methods. In the online method, they are attempting to breach the active system by making multiple login attempts. In the offline method, they have obtained a database of hashed passwords which they are attempting to crack externally.

Your immediate goals are:

* Password Security Reinforcement: Review and upgrade the existing password policies to enforce the use of complex passwords, reducing the likelihood of successful brute-force attacks.
* Online Attack Mitigation: Implement account lockout policies to thwart continuous, online brute-force attempts and deploy CAPTCHA mechanisms on login pages to disrupt automated login attempts.
* Offline Attack Mitigation: Ensure that passwords are stored using robust, salted hashing methods to mitigate the risks associated with offline brute-force attacks.
* Monitoring and Alerting Enhancement: Enhance monitoring systems to detect and alert on abnormal login attempts or other unusual activities indicative of brute-force attacks, ensuring a swift response to potential threats.

Through these measures, you aim to thwart the ongoing brute-force attack and significantly enhance the resilience of FinancePlus against such attacks in the future, thereby safeguarding both its financial assets and its reputation.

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

## Brute-Force

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Brute-Force Attack Fundamentals

1. What is the primary method used in a brute-force attack to discover information like passwords?
2. Why are passwords considered a fundamental aspect of cybersecurity?
3. How does password reuse across multiple platforms increase security risks?
4. What is the primary goal of the hashing process?
5. Why is hashing considered unidirectional and how does it differ from reversible encryption?
6. Briefly describe one vulnerability of the MD5 cryptographic hash.
7. What is the primary goal of a phishing attack and how does it complement brute-force attacks?
8. How does a pure brute-force attack differ from a dictionary attack?
9. How does a rainbow table expedite the password-cracking process compared to traditional brute-force methods?

## Offline Brute-Force Attacks

1. What is an offline brute-force attack and how does it differ from an online attack?
2. How does John the Ripper leverage multiple processor cores to enhance password cracking speed?
3. What are some key components used in the demonstration of John the Ripper for a basic wordlist password cracking attack?
4. Name three sub-tools of John the Ripper and briefly describe the purpose of each.
5. Which hashing algorithms does hashcat support?
6. How does hashcat accelerate the password cracking process?
7. Which customization features does hashcat offer for extending attacks?
8. Name three online hash cracking services.
9. How can enforcing strong password policies mitigate the threat of offline brute-force attacks?
10. Briefly explain the concept of hashing and salting in the context of password security.

## Online Brute-Force Attacks

1. How do online brute-force attacks differ from offline attacks and what are the challenges they face?
2. List a few defense mechanisms that are crucial in mitigating the risks of online brute-force attacks.
3. What is Hydra and what are its notable features?
4. What is Ncrack and what are some of its notable features?
5. Explain the key components used in the demonstration of Ncrack. What does the output demonstrate?
6. Why are account lockout policies considered a key mitigation strategy against online brute-force attacks?
7. How does implementing CAPTCHA mechanisms enhance security against automated login attempts?
8. What is multi-factor authentication (MFA) and how does it contribute to thwarting brute-force attacks?
9. In the context of mitigation, why is it important to implement robust defensive measures against online brute-force attacks?