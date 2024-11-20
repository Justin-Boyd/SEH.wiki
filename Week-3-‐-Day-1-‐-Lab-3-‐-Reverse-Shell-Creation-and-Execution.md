# Task 1

Begin by generating the reverse TCP payload windows/meterpreter/reverse_tcp as an exe file named payload.exe by using Metasploit's msfvenom tool that will connect to this machine's IP address on TCP port 1337.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Reverse%20Shell%20Creation%20and%20Execution/Task%201.png)

# Task 2

In the same terminal window, launch a Python3 HTTP server to host the payload.exe file for downloading by the target Windows machine by using the command python3 -m http.server 8000.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Reverse%20Shell%20Creation%20and%20Execution/Task%202.png)

# Task 3

In a new terminal window, setup msfconsole to listen for incoming connections from the reverse TCP shell payload listening on port 1337.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Reverse%20Shell%20Creation%20and%20Execution/Task%203.png)

# Task 4

Switch to the Windows machine, start Firefox and access the HTTP server from task 2, and finally download and execute the file payload.exe.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Reverse%20Shell%20Creation%20and%20Execution/Task%204.png)

# Task 5

Go back to the Linux machine and look at the terminal running msfconsole to check for a successful connection from the reverse shell and execute the command getuid to verify which user executed the payload.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Reverse%20Shell%20Creation%20and%20Execution/Task%205.png)