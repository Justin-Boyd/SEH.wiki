# Task 1

Open the Firefox browser and navigate to [https://whatismyip.com](https://whatismyip.com).

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%201.png)

# Task 2

Explore the functionality of a web proxy in this task.
* Open a new tab and navigate to [https://plainproxies.com/resources/free-web-proxy](https://plainproxies.com/resources/free-web-proxy).
* Use the proxy service to visit [https://whatismyip.com](https://whatismyip.com).
* Acknowledge and accept any cookie acceptance popups that may appear.
* Note any changes in the displayed public IP address.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%202.png)

# Task 3

Open the terminal and install OpenVPN with the command: sudo apt update && sudo apt install openvpn -y

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%203.png)

# Task 4

Open a new tab in Firefox and go to [https://www.vpnbook.com/freevpn](https://www.vpnbook.com/freevpn). Locate and download any available US OpenVPN Bundle and save it to the Downloads folder. Scroll down and note the listed username and password.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%204.png)

# Task 5

In the terminal window navigate to the downloads directory and extract the contents of the downloaded archive by executing: unzip <Name-of-vpnbook-openvpn>.zip.

![Task 5](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%205.png)

# Task 6

Use the nano editor to modify the extracted file ending with udp25000.ovpn and follow the steps below to make the necessary changes.
* Locate and comment out the setting: redirect-gateway.
* Add the route-nopull setting at the bottom of the configuration file.
* Finally, save the file and exit nano.

![Task 6](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%206.png)

# Task 7

Set OpenVPN via the terminal to connect to a VPN server vis UDP port 2500, using the command: sudo openvpn --config <filename-udp25000>.ovpn. When prompted, enter the credentials from the vpnbook website.

![Task 7](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%207.png)

# Task 8

Compare your public IP address before and after establishing a VPN network.
* Use curl --interface ens5 checkip.amazonaws.com to determine your original public IP address.
* Use curl --interface tun2 checkip.amazonaws.com to find out your new public IP address through the VPN tunnel.

![Task 8](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/Web%20Proxy%20and%20VPN%20Usage/Task%208.png)