# Task 1

Set up a temporary project by launching Burp Suite from the desktop and following the steps to initiate the project.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%201.png)

# Task 2

Configure Firefox to use Burp Suite's proxy server by setting up a manual proxy to the localhost address. This setup allows Burp Suite to intercept and monitor web traffic.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%202.png)

# Task 3

Ensure that Burp Suite intercepts web traffic, then visit [http://www.apache.org](http://www.apache.org) to verify that Burp Suite captures the request.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%203.png)

# Task 4

Enable Burp Suite to capture HTTPS traffic by exporting and saving Burp Suite's CA certificate to the system.
* In Burp Suite, go to Proxy > Options to export the Burp Suite CA certificate.
* Save this certificate as burp.cer on the desktop.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%204.png)

# Task 5

Now integrate the certificate into Firefox.
* In Firefox, access settings and go to the Privacy & Security section.
* Locate the Certificate settings and import the previously exported Burp Suite CA certificate.
* Ensure the certificate is trusted for identifying websites and email users during import.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%205.png)

# Task 6

Deactivate Burp Suite's Intercept feature to navigate the web freely. Once turned off, visit the website [https://heron-yoga.com](https://heron-yoga.com).

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%206.png)

# Task 7

Explore how Burp Suite can capture a login request.
* Reactivate the intercept feature in Burp Suite.
* On the website's login page, input a random password and submit the form.
* Check the Burp Suite Intercept tab to see if the request, including your entered password, is visible.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%207.png)

# Task 8

Utilize Burp Suite's Intruder module to perform a Brute-Force attack on the login password. Send the request packet, intercepted in the previous task, to the Intruder.

![Task 8](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%208.png)

# Task 9

Set up Burp Suite's Intruder for a Sniper attack. You'll need to clear pre-selected payloads and manually choose the specific values for the attack.

![Task 9](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%209.png)

# Task 10

Identify the key representing the password in the request and use its value to target the Intruder's attack scope.

![Task 10](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%2010.png)

# Task 11

Load a specific password wordlist into Burp Suite's Intruder to conduct a Brute-Force attack. You aim to uncover the login password by testing various combinations from the wordlist located at /home/student/Desktop/Wordlist/passwords.txt.

![Task 11](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%2011.png)

# Task 12

Analyzer the results of the Intruder attack to identify the correct password and then manually log in to verify access to the admin panel.

![Task 12](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Intercept%20and%20Access%20with%20Burp%20Suite/Task%2012.png)