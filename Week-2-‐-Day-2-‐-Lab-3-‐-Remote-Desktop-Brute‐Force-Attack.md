# Task 1

Open Terminal and use Nmap to perform a network scan on the win-server-05 machine with the flag -Pn to find accessible services.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%201.png)

# Task 2

Perform a version scan to reveal the version of the previously found service port.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%202.png)

# Task 3

Use crunch to create a wordlist of potential five-character credentials, consisting of the following characters: 1, 2, a, b, c, d. Save the ooutput to a file named wordlist.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%203.png)

# Task 4

Use hydra to perform a brute-force attack on the previously found service using the wordlist created by using the default admin username Administrator and the wordlist for the potential password that was generated in the last step. Review the time estimation, and stop the attack.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%204.png)

# Task 5

Instead of using a generated wordlist for the password, use the premade wordlist of commonly used passwords called rockyou.txt, which is located on your Desktop.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%205.png)

# Task 6

Open a new tab in Terminal and connect to win-server-05 using the remote desktop tool remmina and the credentials that hydra found in the previous step.

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%206.png)

# Task 7

Via the RDP connection, create a new folder named hacked on the user's dekstop.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%207.png)

# Task 8

Add the new hacker user to the Remote Desktop Users group to allow it to be used for RDP access and add it to the Administrators to provide the user with local administrator permissions.

![Task 8](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%208.png)

# Task 9

Close the RDP connection from the Linux machine and reconnect with the new user hacker.

![Task 9](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Remote%20Desktop%20Brute%E2%80%90Force%20Attack/Task%209.png)