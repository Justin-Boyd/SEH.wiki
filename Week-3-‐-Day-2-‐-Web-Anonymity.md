# Web Layers

The internet is structured in layers, each with its own level of accessibility and type of content. These layers range from openly accessible web pages to hidden, encrypted networks, showcasing the breadth and depth of content available online.

![Introduction](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Introduction.png)

## Surface Web

* Constitutes about 4 % of the total internet.
* Easily accessible via standard web browsers.
* Indexed by search engines, making content easily discoverable.
* Encompasses everything that can be found through search engines.
* Examples include everyday websites such as news outlets, online shopping sites like Amazon, and social media platforms like Facebook.

![Surface Web](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Surface%20Web.png)

## Deep Web

* Estimated to be around 96% of the total internet including dark web.
* Not indexed by standard search engines, hence not directly accessible.
* Requires authorization or special tools to access.
* Contains data such as personal emails, electronic health records, and confidential corporate information.
* Examples include online banking, subscription services, legal documents, and academic databases.

![Deep Web](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Deep%20Web.png)

## Dark Web

* Estimated to be a small fraction of the total internet.
* Requires special tools like Tor or I2P to access.
* Not indexed by traditional search engines, deliberately hidden.
* Often associated with illegal activities, though not exclusively so.
* Examples include black markets, forums for dissidents, and encrypted chat services.

![Dark Web](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Dark%20Web.png)

## Consider the Real World Scenario

* Identify the most suitable web layer (Surface Web, Deep Web, Dark Web) for "Shadow" to establish secure and anonymous communication.
* How might the different web layers impact the effectiveness and security of the anonymous digital drop point for "Shadow" to upload evidence?
* Reflect on how the knowledge of web layers could be leveraged by the cybersecurity team at Guardian Digital to trace the digital footprints of the alleged insider traders within the FinancePlus network without compromising the anonymity of "Shadow"?

## Knowledge Check

Which layer of the internet is easily accessible via standard web browsers and is indexed by search engines?

A. Deep Web

B. Dark Web

C. Surface Web

D. None of the above

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which layer of the internet contains data like personal emails, electronic health records, and confidential corporate information?

A. Deep Web

B. Dark Web

C. Surface Web

D. None of the above

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Accessing the dark web requires special tools and is not indexed by traditional search engines.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* The surface web is easily accessible via standard web browsers and is indexed by search engines, encompassing everyday websites.
* The deep web contains unindexed data such as personal emails and electronic health records and is not directly accessible by standard search engines.
* The dark web, a small fraction of the total internet, is often associated with illegal activities and requires special tools like Tor or I2P for access.
* Tor is a primary tool used to access the dark web.

# Proxy

A proxy serves as an intermediary between a client and a server, managing requests on the client's behalf. It offers varying levels of functionality, security, and privacy, allowing for services like content filtering, data compression, or privacy enhancements, such as hiding the user's real IP address. Through proxies, users can optimize web performance, enhance security, and ensure privacy online.

## Proxy Types

Caching Proxy:
* Speeds up web access by storing copies of frequently accessed web pages and serving them from its cache.
* Reduces bandwidth usage and server load.
* Popular in organizational and educational settings to improve efficiency and performance.

Anonymizing Proxy:
* Conceals the user's IP address, providing anonymity online.
* Can be used to bypass geo-blocks or network restrictions.
* Protects user identity and enhances privacy.
* However, it doesn't offer encryption or secure the data being transmitted.

Filtering Proxy:
* Blocks or filters specified websites or content based on predefined criteria.
* Commonly used in educational or corporate settings to enforce internet usage policies.
* Can also provide some level of malware protection by blocking known malicious sites.

Interception Proxy (also known as Transparent Proxy):
* Automatically intercepts communications between the client and the server without any configuration on the client side.
* Commonly used in corporate networks and public Wi-Fi spots to enforce policy compliance and caching.
* Can also be used for content filtering and monitoring, although users are generally unaware of its presence.

## Web Proxy

Process:
* A proxy server receives requests from the client, then processes and forwards these requests to the designated web server, masking the client's IP address.
* The web server responds to the proxy server, which then passes the data back to the client, maintaining a level of anonymity as the web server only interacts with the proxy.
* By doing so, the proxy server conceals the client's identity (IP address) from the web server, providing a level of anonymity online.

![Web Proxy](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Web%20Proxy.png)

## Web Proxy Advantages and Features

Anonymity:
* By using a web proxy, the client's IP address is hidden from the web servers they interact with. The servers see the proxy server's address instead, providing the user with a level of anonymity.

Content Filtering:
* Web proxies can be configured to block access to certain websites or to specific content, which is useful for enforcing network policies in organizational or educational settings.

Caching:
* Commonly requested data can be cached by the proxy, saving bandwidth and speeding up client access.

Bypass Restrictions:
* If certain websites or services are blocked in a user's region, a web proxy can be used to bypass these restrictions.

Monitoring and Logging:
* Web proxies can log web requests, which helps monitor network usage and can be an important tool for network administrators to understand network traffic and troubleshoot issues.

Security:
* Some web proxies provide security features like malware scanning, URL filtering, and the ability to encrypt data, offering an additional layer of protection.

Bandwidth Saving and Improved Speed:
* By caching popular content, web proxies can reduce bandwidth usage and improve loading times.

Web proxies are versatile tools that can be tailored to meet various network security, privacy, and performance requirements.

## Free Web Proxy Services

1. HMA:
* A user-friendly interface.
* Offers basic, online anonymity.
* Provides various server locations to choose from.

2. ProxySite:
* Simple to use with a clean interface.
* Allows for basic web browsing anonymity.
* Offers several server locations.

3. KProxy:
* Provides anonymity for browsing and other basic internet activities.
* Offers an extension for easier access.
* Has a limit on the amount of data that can be transferred for free.

4. Hide.me:
* Offers free proxy services with a user-friendly interface.
* Provides basic online anonymity.
* Has a clear no-logging policy.

## Paid Web Proxy Services

1. Oxylabs:
* Known for its large pool of over 100 million residential proxies.
* Provides data center proxies and rotating residential proxies.
* Suitable for large-scale web scraping and data extraction operations.

2. Bright Data:
* Offers a vast network of residential, mobile, and data center proxies.
* Known for its high-speed datacenter proxies and extensive geotargeting options.
* Provides an easy-to-use proxy manager interface.

3. Smartproxy:
* Offers both residential and data center proxies with a pool of over 40 million rotating residential IPs.
* Provides browser extensions for Chrome and Firefox for easier proxy selection.
* Known for its high connection success rate and quick rotation policy.

4. NetNut:
* Provides an impressive pool of over 52 million rotating residential proxies.
* Offers a range of proxy options, including static residential IPs, mobile IPs, and datacenter proxies.
* Known for its nearly perfect success rate and lightning-fast response time.

## Consider the Real World Scenario

* Discuss using an anonymizing proxy for "Shadow" to maintain anonymity in communication with Guardian Digital, including its limitations.
* As Guardian Digital aims to establish a secure communication channel for "Shadow," how might the different types of proxies (Caching, Anonymizing, Filtering, Interception) be utilized or combined to enhance the security, efficiency, and anonymity of the interactions?

## Knowledge Check

What is the primary function of a caching proxy?

A. Concealing the user's IP address.

B. Storing copies of frequently accessed web pages to speed up web access.

C. Blocking specific websites or content.

D. Intercepting communications between the client and the server.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which type of proxy is commonly used to bypass geo-restrictions?

A. Caching Proxy

B. Anonymizing Proxy

C. Filtering Proxy

D. Interception Proxy

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Interception proxies require configuration on the client side to operate.

<details><summary>Answer</summary>
  <pre>
  False - Interception proxies automatically intercept communications between the client and the server without any configuration on the client side; therefore, they are also known as transparent proxies.
  </pre>
</details>

## Summary

* Proxies serve as intermediaries between a client and a server, managing requests on behalf of the client and providing varying levels of functionality, security, and privacy.
* Caching proxies store copies of frequently accessed web pages, improving efficiency and reducing bandwidth usage.
* Anonymizing proxies mask the user's IP address, aiding in bypassing geo-blocks or network restrictions, while filtering proxies block specific content, commonly used in educational or corporate settings to enforce internet usage policies.
* Interception (Transparent) proxies automatically intercept communications without client-side configuration, often used in corporate networks for policy compliance, caching, and content filtering.
* Web proxies process and forward client requests to web servers, passing data back to the client while maintaining a level of anonymity by masking the client's IP address.
* Web proxy services provide both free and paid options, offering varying levels of anonymity, security features, and data handling capabilities to meet diverse user needs, from basic browsing to advanced data extraction.

# VPN

A virtual private network (VPN) establishes a secure connection over a less secure network (like the internet) by masking your IP address and rerouting traffic through a remote server. Initially designed for secure access to corporate resources, VPNs now also enable user anonymity and access to region-restricted content, using protocols like OpenVPN and L2TP/IPsec to ensure data security and privacy.

## Basic VPN Types

Site-to-Site VPN:
* Primarily used in corporate settings to connect branch offices to the main office network.
* Facilitates secure communication over the internet between offices in different geographic locations.
* Operates at the router level, with each router acting as a VPN gateway to establish a secure tunnel.

Remote Access VPN:
* Enables users to remotely access a private network, often used by employees to access corporate resources from outside the office.
* Client-to-site configuration where users need VPN client software to establish a secure connection.
* Popular for its ability to ensure secure remote access with user authentication and data encryption.

Anonymity VPN:
* Mainly used by individuals to maintain anonymity and bypass geographic restrictions on the internet.
* Masks user IP address and routes traffic through servers in different locations, thus hiding user identity and location.
* Often utilized for secure browsing, accessing region-blocked content, and maintaining privacy online.

## Anonymity with VPN

Process:
1. The VPN client on the user's device initiates a secure tunnel to the VPN server, encrypting the data.
2. Through the ISP, the encrypted data is forwarded to the VPN server. The ISP can only view the connection to the VPN server, not the data content or its final destination.
3. At the VPN server, the data is decrypted and sent to the internet with a new IP address provided by the VPN server, masking the user's original IP address.
4. The response from the internet follows the same path back, undergoing re-encryption at the VPN server before reaching the user's device via the ISP, where it's decrypted for the user to access.

![Anonymity with VPN](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Anonymity%20with%20VPN.png)

## Anonymity with VPN Advantages and Features

IP Masking:
* Anonymity VPNs mask your real IP address, making it appear as though your traffic is coming from a different location. This is crucial for maintaining anonymity online.

Secure Encryption:
* They employ robust encryption standards to secure your data. This encryption makes it extremely difficult for eavesdroppers to understand the data, even if intercepted.

No Logs Policy:
* Many anonymity VPN providers have a strict no-logs policy, ensuring that your online activities are not recorded or stored.

Bypass Geo-Restrictions:
* By changing your apparent location, anonymity VPNs allow you to bypass geo-restrictions, granting access to content and websites unavailable in your region.

Prevent ISP Tracking:
* Your internet service provider (ISP) can track and log your online activities. Anonymity VPNs prevent this tracking, keeping your online actions private.

Secure Wi-Fi Connections:
* They provide a secure connection on public Wi-Fi networks, protecting your data from potential hackers and data thieves on unsecured networks.

Access to Restricted Networks:
* Anonymity VPNs can bypass network restrictions, making it possible to access blocked websites and services in strict regimes or institutional networks.

Online Anonymity:
* By masking your IP address and encrypting your internet connection, anonymity VPNs provide a higher level of online anonymity compared to other types of VPNs or proxies.

## VPN vs Proxy

| Feature | VPN | Proxy |
| :--- | :--- | :--- |
| Anonymity Level | High, masks IP and encrypts all data traffic. | Moderate, masks IP but doesn't encrypt traffic. |
| Security | High, utilizes robust encryption standards. | Low to moderate, lacks end-to-end encryption. |
| Geo-Restrictions | Can effectively bypass gee-restrictions. | May or may not effectively bypass gee-restrictions. |
| Speed | May be slower due to encryption overhead. | Generally faster as there's no encryption overhead. |
| Data Encryption | Encrypts data traffic from your device. | Does not encrypt data traffic. |
| Cost | Often requires a subscription, but free options exist. | Free options are available, but paid versions offer more features. |

## VPN Protocols

1. OpenVPN:
* Open-source protocol, known for its robustness and security.
* Supports various encryption algorithms. 
* Highly configurable and works on various port numbers. 
* Known for bypassing network firewalls.

2. IPsec (Internet Protocol Security):
* Commonly used in conjunction with other protocols to add encryption, such as with L2TP or IKEv2.
* Operates at the IP layer, securing data between a series of networked devices.

3. L2TP (Layer 2 Tunneling Protocol):
* Creates a tunnel between two L2TP connection points. IPSec protocol encrypts the data and handles secure communication between the tunnel.
* Commonly paired with IPsec for encryption for a secure VPN connection.

4. PPTP (Point-to-Point Tunneling Protocol):
* One of the oldest VPN protocols developed by Microsoft.
* Faster but less secure than newer protocols.
* Easy to set up but not recommended for sensitive data transmission due to known security vulnerabilities.

## Consider the Real World Scenario

* In the scenario, "Shadow" requires a secure and anonymous method of communication with Guardian Digital. How can utilizing an anonymity VPN enhance the security and anonymity of their interactions?
* Discuss the benefits of a site-to-site VPN for Guardian Digital in protecting sensitive data shared between their main office and team working remotely.
* Compare VPNs and proxies for "Shadow" and Guardian Digital's clandestine operations, considering if a combination of both would enhance secure and anonymous communication.

## Knowledge Check

Which VPN type is typically used to connect branch offices to a company's main office network?

A. Remote Access VPN

B. Anonymity VPN

C. Site-to-Site VPN

D. Personal VPN

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is a significant advantage of anonymity VPNs?

A. They allow for data storage.

B. They mask the user's real IP address, maintaining online anonymity.

C. They speed up the internet connection.

D. They block malicious websites.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

A VPN encrypts the data traffic from your device, providing a secure connection.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* VPNs (Virtual Private Networks) provide a secure connection over less secure networks by encrypting the communication.
* Site-to-site VPNs are used in corporate settings to securely connect branch offices to the main office network, while remote access VPNs enable secure remote access to a private network.
* Anonymity VPNs are used to maintain online anonymity and bypass geographic restrictions on the internet by masking the user's IP address.
* Unlike proxies, VPNs offer a higher level of security through robust data encryption, ensuring a secure connection even unsecure networks.
* VPN protocols like OpenVPN, IPSec, L2TP, and PPTP each contribute uniquely to VPN security and functionality. OpenVPN offers robust security, IPSec, and L2TP combined to enhance encryption, while PPTP provides speed with some security trade-offs.

# Tor and Darknet

* Tor, short for The Onion Router, is free software maintained by the non-profit Tor Project, aiming at enhancing online privacy and freedom by protecting against traffic analysis and network surveillance.
* Utilizes Onion Routing: Data is encrypted in layers and transmitted through a network of volunteer-operated servers, masking users' identities.
* Popular among activists, journalists, and those in restrictive internet regions for anonymous browsing. Also known for enabling access to illegal activities due to the anonymity it provides.
* Provides a platform known as 'onion services', formerly referred to as 'hidden services', extending anonymity to both users and service providers.

## Three Layers of Tor Network

The Process:
* Traffic traversing through Tor is enveloped in three layers of encryption.
* The client selects three random nodes and establishes key exchanges with them. These keys are utilized to encrypt the data in multiple layers.
* As the data passes through each node, a layer of encryption is peeled off, transitioning to the next node.
* This mechanism accentuates the significance of the entry and exit nodes, ensuring a robust anonymity framework.

![Three Layers of Tor Network](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Three%20Layers%20of%20Tor%20Network.png)

## Nodes in Tor Network

The Tor network relies on volunteers to donate bandwidth and operate nodes. This collective contribution is what keeps Tor operational and accessible to users worldwide. 

Entry (Guard) Node:
* The first point of contact between the user and the Tor network.
* Knows the user's IP address but not the final destination of the data.
* Only sees the encrypted data, maintaining user anonymity.

Middle (Relay) Node:
* Adds an additional layer of anonymity by forwarding data between the entry and exit nodes.
* Neither knows the user's IP address nor the final internet destination of the data.
* Its function is to relay encrypted data within the network.

Exit Node:
* The final node the data passes through before reaching its destination on the internet.
* It decrypts the final layer of encryption and sends the data to the destination.
* Knows the final internet destination of the data but not the user's IP address.

Bridge Node:
* Acts as the initial connection point to the Tor network, especially useful in regions where Tor is blocked.
* Similar to an entry node but isn't listed in the public Tor directory, making it harder for network censors to identify and block it.
* Provides an alternative for users facing network censorship to connect to Tor.

## Tor Browser

* Tor Browser, a modi1fied version of Mozilla Firefox, enables anonymous browsing via the Tor network.
* Pre-configured with security features to maintain anonymity.
* Includes built-in tools to manage proxy chains and an add-on to block malicious scripts.
* Blocks certain browser plugins to prevent IP address leakage.
* Available for download on [torproject.org](torproject.org), with a portable version for use on public computers.

![Tor Browser](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Tor%20Browser.png)

## Onion Services

* Onion services are exclusive to the Tor network, requiring the Tor Browser for access.
* They ensure complete anonymity as both the user and the service remain unknown to each other.
* Unlike traditional websites, onion services have ".onion" domain extensions, promoting an added layer of privacy.
* They often serve as platforms for secure communication, whistleblowing, and other privacy-sensitive activities.
* The identity and location of the server hosting a hidden service remain concealed, adding a robust layer of privacy and security.

## Onion Addresses

* Unique domain names ending in ".onion" created for accessing onion services on the Tor network.
* Generated based on a public key, not registered like traditional domains.
* Enable anonymous access to services, protecting identities of both users and service providers.
* Example: "http://3g2upl4pg6kufc4m.onion" (not a real site).

## Hidden Wiki

* The Hidden Wiki serves as a gateway or directory to a variety of websites and services hosted on the dark web, only accessible via the Tor Browser.
* It provides links to diverse content, such as forums, marketplaces, specialized communities, and other resources not indexed by traditional search engines like Google.
* The URLs listed on the Hidden Wiki include links for malicious purposes, such as money laundering, contract killing, and cyberattacks.
* Some of the links provided on the Hidden Wiki may lead to scam onion sites, adding a level of risk to its use.
* Being an index for various types of onion services, the Hidden Wiki plays a role in helping users navigate the otherwise obscure and complex landscape of the dark web.

![Hidden Wiki](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%203/Hidden%20Wiki.png)

## Consider the Real World Scenario

* Considering the clandestine nature of the engagement between "Shadow" and Guardian Digital, how might utilizing Tor and accessing the dark web provide a more secure and anonymous platform for their interactions?
* Discuss the role of the Tor network's three-layer encryption in preserving "Shadow"'s anonymity and the confidentiality of their communications with Guardian Digital.

## Knowledge Check

What is the primary function of Tor?

A. Speeding up internet connection.

B. Enhancing online privacy and freedom.

C. Blocking websites.

D. Data storage.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

In the Tor network, which node knows the user's IP address but not the final destination of the data?

A. Middle (Relay) Node

B. Exit Node

C. Entry (Guard) Node

D. Directory Node

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

All activities and services available on the dark web are illegal.

<details><summary>Answer</summary>
  <pre>
  False - While the dark web is known for hosting illegal activities, it also serves as a platform for privacy-focused individuals, activists, journalists, and others in restrictive internet regions for anonymous browsing and communication.
  </pre>
</details>

## Summary

* Tor, The Onion Router, is designed to enhance online privacy and freedom by protecting users against traffic analysis and network surveillance.
* The Tor network utilizes Onion Routing, where data is encrypted in layers and transmitted through a network of volunteer-operated servers, which include the entry (Guard) node, middle (Relay) node, exit node, and bridge node.
* Onion services within the Tor network provide a platform for secure communication, whistleblowing, and other privacy-sensitive activities, with unique ".onion" domain extensions.
* The Hidden Wiki serves as a directory of various websites and services on the dark web, providing links to a wide range of content, both legal and illegal.
* Tor Browser, a modified version of Mozilla Firefox, facilitates anonymous browsing on the Tor network, ensuring user privacy and security.