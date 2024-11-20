# Task 1

Initiate a full port scan on the target machine file-server using nmap, ensuring every port is checked. Include the -sV flags in the command for service detection on all identified open ports. Save the scan results in an XML format in the current working directory, naming the file netScan.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%201.png)

# Task 2

Launch the Metasploit framework console using the command msfconsole. In msfconsole, create a new workspace named metaScan to organize your project.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%202.png)

# Task 3

Import the Nmap scan from task 1 into metasploit as a database using the db_import command.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%203.png)

# Task 4

In msfconsole execute the services command and examine the output to identify the services running on the target's system.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%204.png)

# Task 5

Utilize the search command and search for exploits related to vsftpd in Metasploit, specifically targeting the backdoor vulnerability in vsftpd version 2.3.4. Once the relevant exploit is located, select it for use.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%205.png)

# Task 6

Use the show options command oin Metasploit to review the necessary settings for executing the chosen exploit. Then, configure only the required options for the exploit by running the hosts -R command, which automatically sets the target IP address.

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%206.png)

# Task 7

Set the payload to cmd/unix/interact in Metasploit, and then launch the exploit. After the exploit runs, exit the session.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%207.png)

# Task 8

Use the search command to find the ssh_login scanning tool, focusing on locating the specific auxiliary module for SSH login scanning.

![Task 8](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%208.png)

# Task 9

Review the settings needed for the ssh_login exploit with show options. Configure the following parameters:
* rhosts: hosts -R
* user_file: Documents/user.txt
* pass_file: Documents/pass.txt
* stop_on_success: true

![Task 9](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%209.png)

# Task 10

Execute the exploit, and enter the newly created session. Session IDs can be inspected using the sessions command.

![Task 10](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Common%20Metasploit%20Applications/Task%2010.png)