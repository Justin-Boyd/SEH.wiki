# Task 1

Use Nmap to scan the targeted machine named "Client-04" with the 1,000 most common ports.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%201.png)

# Task 2

Use Nmap to scan the machine Client-04 with the 1,000 most common ports and their versions, and save the output to a file named "nmap-results.txt". Once the scan is completed, display the output using the cat command.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%202.png)

# Task 3

Try to detect an RDP connection using Nmap on Client-04, and use the flag -Pn to avoid a ping scan.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%203.png)

# Task 4

Execute Nmap and scan ports 1 to 50 and their versions without a ping scan. Set the target as Client-04.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%204.png)

# Task 5

Execute a fast Nmap scan on the targeted machine.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%205.png)

# Task 6

Use Nmap to scan port 5900 and its version. Detect which service the port is associated with.

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%206.png)

# Task 7

Use Nmap to scan port 53 using a UDP scan and save it to the file UDP.txt.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%207.png)

# Task 8

Scan ports 1 through 100, 1433 TCP, and save the results in a file named tcp-scan.txt.

![Task 8](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%208.png)

# Task 9

Execute Nmap's slower scan using the flag -T1 and port 22. Send the output to a file named slow-scan.txt.

![Task 9](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%209.png)

# Task 10

Execute Nmap TCP SYN scan on port 80 using the -sS flag.

![Task 10](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%2010.png)

# Task 11

Execute Nmap TCP connect scan on port 25 using the -sT flag. Also use the -v flag which will show you more output about the scan progess including the why the port is shown as open.

![Task 11](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%2011.png)

# Task 12

Use the Nmap flag --script=ftp-anon with the flag -p 21 to scan the target machine for FTP anonymous login vulnerability on the FTP server.

![Task 12](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Nmap%20Port%20Scanning/Task%2012.png)