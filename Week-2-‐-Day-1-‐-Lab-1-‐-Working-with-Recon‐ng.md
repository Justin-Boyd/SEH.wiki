# Task 1

Open Terminal and start Recon-ng by executing the recon-ng command.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%201.png)

# Task 2

Create a new workspace called owasp_analysis in Recon-ng and use it to add the domain owasp.org to the workspace database.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%202.png)

# Task 3

Search for recon modules for download via the Recon-ng marketplace, and copy the full path for the brute_hosts module for use in the next task.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%203.png)

# Task 4

Discover the subdomains of owasp.org domain by using Recon-ng brute_hosts module.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%204.png)

# Task 5

Discover interesting files that are hosted by the websites that were found in the previous step by using module discovery/info_disclosure/interesting_files.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%205.png)

# Task 6

Open a new tab in Terminal and use nmap on the domain owasp.org and outpu an XML file named owasp_scan.xml, which contains the results of the scan for use by Recon-ng in the following tasks.

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%206.png)

# Task 7

Go back to the tab with Recon-ng, install and load the module import/nmap, which is used to load a Nmap scan result.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%207.png)

# Task 8

Import the owasp_scan.xml file by using the import/nmap module, review the results, and verify that the ports found in the scan are saved to the work space.

![Task 8](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Working%20with%20Recon-ng/Task%208.png)