# Task 1

Open Terminal and create a new NTLM hash of a password of your choice and add it to the ntlm_hashes file. Use the following command: echo -n '[YourPassword]' | iconv -t utf16le | openssl md4 | cut -d ' ' -f 2 >> ntlm_hashes. Then insert the password you chose into the rockyou.txt file at line 80 using the following command: sed -i '80i[YourPassword]' rockyou.txt.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Offline%20Brute-Foce%20Attacks%20on%20Hashes/Task%201.png)

# Task 2

Utilize the john binary using both the --format=nt to set the hash type as NTLM and --wordlist=rockyou.txt as the wordlist file to use to crack the hases found in ntlm_hashes file and uncover the original password.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Offline%20Brute-Foce%20Attacks%20on%20Hashes/Task%202.png)

# Task 3

Open a new tab in Terminal and create a new MD5 hash of a secret of your choice and add it to the md5_hashes file. Use the following command: echo -n '[YourSecret]' | md5sum | cut -d ' ' -f 1 >> md5_hashes. Then insert the password you chose into the rockyou.txt file at line 80 using the following command: sed -i '140i[YourSecret]' rockyou.txt.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Offline%20Brute-Foce%20Attacks%20on%20Hashes/Task%203.png)

# Task 4

Execute hashcat -m 0 -a 0 md5_hashes rockyou.txt --force to crack the hashes found in md5_hashes and uncover the original password.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Offline%20Brute-Foce%20Attacks%20on%20Hashes/Task%204.png)