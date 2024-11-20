# Task 1

Open Terminal, start the Apache2 server using the command: sudo /etc/init.d/apache2 start, and verify its status to ensure it is running properly with the command: sudo /etc/init.d/apache2 status.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%201.png)

# Task 2

Launch Firefox and navigate to http://127.0.0.1 to view the default Apache2 landing page, confirming that the server is serving pages correctly.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%202.png)

# Task 3

In terminal use the curl command to check the server token and signature. The server token is the value of the Server: header in the response, and the signature is located at the bottom of the response. Next use sudo nano to open /etc/apache2/apache2.conf, add ServerTokens Prod and ServerSignature Off at the bottom, restart the service with the command: sudo /etc/init.d/apache2 restart, and run the curl command again.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%203.png)

# Task 4

Execute the curl command with the --head flag to check the headers sent by the Apache2 server.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%204.png)

# Task 5

Use sudo nano /etc/apache2/sites-available/000-default.conf and add AllowOverride All within the <Directory /var/www/html> section, to allow .htaccess files to override server settings.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%205.png)

# Task 6

Enable the headers module in Apache2 with the command: sudo a2enmod headers. Create a .htaccess file located at /var/www/html and add the following security headers: Header add Content-Security-Policy "default-src 'self';" and Header set X-XSS-PROTECTION "1; mode=block". Finally restart the Apache2 service to apply these new settings.

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%206.png)

# Task 7

Use the curl command from task 4 again to verify that the new security headers have been added by the Apache2 server.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Secure%20Apache2%20Configuration/Task%207.png)