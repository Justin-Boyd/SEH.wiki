# Web Technologies

## Web Application Dynamics

Web applications operate through a constant exchange of information between a client and a server, enabling the seamless flow of data and functionality that defines our online experiences.

Client Side:
* The client side, also known as the front end, is where the web application becomes tangible to the user.
* It encompasses the User Interface (UI) and interactivity that users engage with: Everything from the typography and colors to the forms and buttons.
* This side is powered by technologies that execute on the user's device, rendering and processing information in real-time to deliver a responsive experience.

Server Side:
* On the flip side, the server side, or back end, is the powerhouse of the service, operating from a remote location.
* It is the side that performs the heavy lifting; managing databases, executing core application logic, and ensuring that the right content is delivered to the user.
* It's the control center for storing, processing, and managing the web application's data and operations, making everything on the client side possible.

## Client-Side Technologies

Client-side technologies are integral to the creation of interactive and dynamic user experiences (UX) in web applications. They run on the user's browser and handle the layout, design, and interactivity of a webpage. 
* HTML, short for HyperText Markup Language, is the foundational structure of web pages. It provides the skeletal framework that is dressed up with CSS and brought to life by JavaScript. HTML5, the latest evolution, introduces more semantic text tags and advanced features like video and audio embedding, which enrich the user experience without additional plugins.
* Cascading Style Sheets, or CSS, is the styling layer of web pages. It's responsible for the visual presentation, allowing developers to define styles, layouts, and responsive designs. CSS works hand-in-hand with HTML to give websites their unique aesthetic, controlling aspects like layouts, colors, fonts, and transitions.
* JavaScript is the scripting language that introduces interactivity to web pages. From live content updates to complex animations and user interface control, JavaScript is the dynamic pulse of the web, enabling web applications to handle user input, manipulate data, and communicate asynchronously with servers for a seamless online experience.

## Server-Side Technologies

Server-side technologies ensure the backend functionality of web applications, handling tasks like database interactions, server configuration, and client authentication.
* PHP is a server-side scripting language designed for web development but is also used as a general-purpose programming language. It is a powerful tool for making dynamic and interactive web pages swiftly.
* Node.js is an open-source, cross-platform JavaScript runtime environment that executes JavaScript code outside a web browser. Node.js lets developers use JavaScript to write command-line tools and enables server-side scripting-running scripts server-side to produce dynamic webpage content before the page is sent to the user's web browser.
* SQL (Structured Query Language) is used to manage and manipulate relational databases. Server-side scripts often interact with SQL databases to store, retrieve, and manage data dynamically based on user requests.
* ASP.NET is a developer platform made up of tools, programming languages, and libraries that is used to build many different types of applications. It has a vast ecosystem of libraries and integrates seamlessly with Microsoft's Azure cloud services.

## Web Servers

Web servers play a vital role in the internet's functionality, hosting and delivering web content to users around the world. Here's a look at some of the major web servers in use today:
* Apache HTTP Server is one of the most popular web servers. It's an open-source software that can run on almost all operating systems. Apache is known for its power, flexibility, and widespread support. It's highly customizable through a modular structure, allowing administrators to turn additional functionalities on or off as needed.
*  Nginx (pronounced "engine-x") is another open-source web server that excels at high performance and low memory usage. It's also used as a reverse proxy and load balancer. Nginx is known for its stability, rich feature set, simple configuration, and low resource consumption.
* IIS (Internet Information Services) is a web server software created by Microsoft. It's used for hosting websites and other content on the web. It's a smooth fit for Windows-based servers and is known for its security features, management console, and ability to work seamlessly with other Microsoft services.
* While AWS (Amazon Web Services) is not a web server itself, it provides a range of cloud-based web server options through its services like Amazon EC2 and AWS Elastic Beanstalk. AWS allows users to run web applications on a scalable, reliable cloud infrastructure, with the option to manage the underlying servers directly or let AWS handle the server management.

## Apache Server

Apache 2, officially known as the Apache HTTP Server, is one of the most widely-used web server softwares in the world. Developed and maintained by the Apache Software Foundation, it is a free, open-source, and cross-platform web server that features a variety of powerful capabilities, including customizable error messages, DBMS-based authentication databases, content negotiation, and support for a broad range of programming languages.

Apache 2 is available for most Linux distributions by default and it can be installed using the apt command or any package manager. To start the Apache 2 web server on Kali Linux, you can use the systemctl command which is a part of the systemd system and service manager. It is used to start, restart, and stop services, among other actions.

Here's how to manage the Apache 2 service:
1. To start the service: sudo systemctl start apache2
2. To enable Apache to start on boot: sudo systemctl enable apache2
3. To check the status of the Apache service: sudo systemctl status apache2

![Apache Server](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Apache%20Server.png)

Apache 2 Configuration:
* The core configuration for Apache 2 is found in the apache2.conf file.
* It encompasses server-wide settings that impact performance, security, and how the server processes requests.
* Administrators should secure this file and regularly review it to ensure up-to-date security policies.

![Apache Server](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Apache%20Server%202.png)

## Consider the Real World Scenario

* How do the distinct roles of client-side (HTML, CSS, JavaScript) and server-side technologies (PHP, Node.js, SQL, ASP.NET) impact the security measures needed for web applications?
* Considering the roles of web servers like Apache, Nginx, and IIS, what are the key security features and configurations that should be implemented in FinancePlus's scenario to prevent cyberthreats?

## Knowledge Check

What is the main function of the Apache HTTP Server?

A. To host and deliver web content to users.

B. To manage and manipulate relational databases.

C. To execute JavaScript code outside a web browser.

D. To style and layout web pages.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the primary role of CSS in client-side web technologies?

A. Managing database interactions.

B. Rendering server-side scripts.

C. Responsible for the visual presentation of web pages.

D. Executing core application logic.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

JavaScript is primarily used for database management in client-side technologies.

<details><summary>Answer</summary>
  <pre>
  False - JavaScript is a scripting language used to create interactive and dynamic user experiences on web pages. It is not primarily used for database management.
  </pre>
</details>

## Summary

* Web applications are divided into client-side (front end) and server-side (back end) components for dynamic online experiences.
* HTML structures web pages, CSS styles them, and JavaScript adds interactivity to client-side technologies.
* Server-side technologies like PHP, Node.js, SOL, and ASP.NET manage database interactions and application logic.
* Apache, Nginx, and IIS are key web servers for hosting and delivering web content.

# Request Methods and Headers

## HTTP Request Methods

Web requests allow clients to communicate with web servers. They are essential for fetching web pages, submitting form data, and various other internet interactions.

GET Method

The GET method requests data from a specific resource. It's simple and used for retrieving web pages. Data in GET requests is visible in the URL, which means it can be bookmarked and cached, but it isn't secure for sensitive data.

POST Method

The POST method sends data to a server to create a new resource. It's used for form submissions and file uploads. POST data isn't displayed in the URL, making it more secure for transferring sensitive information.

## Request Method Detection

To understand the behavior and security of web applications, it's critical to identify the HTTP methods (like GET, POST, PUT, DELETE) that a web server supports. Tools like Nmap and cURL can be used for this purpose.

Using Nmap for Method Identification:
* Nmap, with its scripting engine, can probe a web server to discover supported HTTP methods. The http-methods script can be used to perform this task. The command will look something like this: nmap --script http-methods [target]
* Replace [target] with the web server's domain or IP address. This script will return the list of HTTP methods the server supports.

Using cURL for Method Identification:
* cURL is a versatile command-line tool for transferring data with URLs. To check supported methods, you can use the -X option followed by the method you want to test. For example: curl -X OPTIONS [url] -i
* Replace [url] with the actual URL you wish to test. This command uses the OPTIONS method, which is designed to return the HTTP methods that the server supports for the specified URL. The -i flag includes the HTTP response header in the output, which typically lists the allowed methods.

![Request Method Detection](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Request%20Method%20Detection.png)

## HTTP Headers

HTTP headers are an integral part of HTTP requests and responses. In the context of a request made by a browser to a server, headers are used to pass additional information about the request or about the client itself. In responses from the server, headers dictate how browsers should interpret the returned content.

Header Types:
* Request Headers: Sent by the client to the server, they contain information about the resource to be fetched or about the client itself.
* Response Headers: Sent by the server to the client, they hold additional information about the response, such as its location or about the server.
* Entity Headers: Accompany the HTTP body of a request or response and contain information about the body, such as its content length or MIME type. The MIME type, part of the Multipurpose Internet Mail Extensions, specifies the format of the document or file.

## Enable and Configure Headers

Enabling Headers Module
1. Enable headers module by running: sudo a2enmod headers
2. After enabling the module, restart Apache to apply the changes: sudo systemctl restart apache

![Enable and Configure Headers](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Enable%20and%20Configure%20Headers.png)

## Editing the Configuration File

1. Open the Apache configuration file or the virtual host file where you want to apply the headers. This is typically located at /etc/apache2/apache2.conf for global settings or /etc/apache2/sites-available/000-default.conf for a specific site.
* Use a text editor like nano: sudo nano /etc/apache2/apache2.conf

2. Add your security headers within the <Directory>, <Location>, <Files>, or <VirtualHost> directives, depending on your scope of application.
* For example, to add them to the default VirtualHost:

![Editing the Configuration File](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Editing%20the%20Configuration%20File.png)

3. Save and close the file.

## Applying the Changes

1. To apply the new configurations, test the configuration for errors: sudo apache2ctl configtest You should get a Syntax OK response if there are no issues.
2. Finally, restart the Apache Server to activate the headers: sudo systemctl restart apache2

![Applying the Changes](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Applying%20the%20Changes.png)

## Enhancing Security with HTTP Headers

HTTP headers can play a crucial role in securing web applications by instructing browsers how to behave when handling a site's content. 
Here are some key security headers and their functions:

1. X-Frame-Options:
* Purpose: Prevents clickjacking attacks by controlling whether a browser should allow a page to be rendered in a <frame>, <i frame>, <embed>, or <object>.
* Example: X-Frame-Options: DENY disallows any domain to frame the content.

2. Content-Security-Policy (CSP):
* Purpose: Reduces XSS (Cross-Site Scripting) risks by defining which dynamic resources are allowed to load.
* Example: Content-Security-Policy: default-src 'self' ; only allows resource loading from the same origin as the document.

3. X-Content-Type-Options:
* Purpose: Stops the browser from trying to MIME-sniff the content type, which can prevent malicious content from being executed.
* Example: X-Content-Type-Options: nosniff directs the browser to follow the specified MIME types.

4. Strict-Transport-Security (HSTS):
* Purpose: Enforces secure connections to the server by telling browsers to only use HTTPS.
* Example: Strict-Transport-Security: max-age=31536000 enforces HTTPS for one year.

5. X-XSS-Protection:
* Purpose: Enables the cross-site scripting (XSS) filter built into most web browsers.
* Example: X-XSS-Protection: 1; mode=block enables the XSS filter and tells it to block responses if an attack is detected.

## Consider the Real World Scenario

* In the scenario where FinancePlus's web applications are vulnerable, how can understanding and managing different HTTP request methods like GET and POST contribute to enhancing security?
* Given the task of securing FinancePlus's web applications, how can configuring HTTP headers like X-Frame-Options, Content-Security-Policy, and Strict-Transport-Security help mitigate common web application attacks?

## Knowledge Check

What distinguishes the POST method in HTTP request methods from the GET method?

A. Data in a POST is visible in the URL.

B. POST is used to create a new resource.

C. It is used for requesting data from the server.

D. It is less secure than the GET method.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is the purpose of HTTP headers in web requests and responses?

A. To execute server-side scripts.

B. To style web pages.

C. To manage database interactions.

D. To pass additional information about the request or response.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

The GET method displays data in the URL, making it less secure for sensitive data.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* HTTP request methods, including GET and POST, are essential for client-server communication in web applications.
* The GET method is used to request data from a server, commonly for retrieving web pages, with data visible in the URL.
* The POST method, more secure than GET, sends data to a server to create or update resources and does not display data in the URL.
* Tools like Nmap and cURL can identify supported HTTP methods of a web server, aiding in understanding server behavior and security.
* HTTP headers in requests and responses convey additional information, playing a crucial role in web security and content interpretation.

# OWASP

The Open Web Application Security Project (OWASP) is an international, non-profit organization dedicated to improving software security. With a strong community of corporations, educational organizations, and individuals, OWASP provides free, openly available articles, methodologies, documentation, tools, and technologies in the field of web application security.

## OWASP Top 10

The OWASP Top 1 O is a standard awareness document for developers and web application security. It represents a broad consensus about the most critical security risks to web applications. Updated every few years, the list outlines the ten most common vulnerabilities that could lead to serious exploits if not addressed.

1. Broken Access Control: Restrictions regarding authenticated user permissions are often not enforced properly.
2. Cryptographic Failures: Previously known as Sensitive Data Exposure, this involves inadequate protection of sensitive data, such as credit card numbers, health records, and personal information.
3. Injection: Code injection issues like SQL, NoSQL, OS, and LDAP injection.
4. Insecure Design: A new category focusing on risks related to design and architectural flaws.
5. Security Misconfiguration: Security settings that are defined, implemented, and maintained as defaults or are incomplete. This category now absorbs the former XML External Entities (XXE) issues.
6. Vulnerable and Outdated Components: Previously titled Using Components with Known Vulnerabilities, it concerns components, such as libraries, frameworks, and other software modules, that run with the same privileges as the application.
7. Identification and Authentication Failures: Previously known as Broken Authentication, this category now includes more aspects related to identification failures.
8. Software and Data Integrity Failures: A new category that includes failures related to software updates, critical data, and Cl/CD pipelines.
9. Security Logging and Monitoring Failures: Previously known as Insufficient Logging & Monitoring, it has been expanded to include additional failure types.
10. Server-Side Request Forgery: A new addition that represents a scenario in which a web server is tricked into executing unintended actions.

## OWASP Secure Coding Cheat Sheets

OWASP maintains a vast collection of recommendations regarding how to properly code in PHP and other programming languages. Unfortunately, since not all developers follow OWASP's recommendations, they occasionally neglect or miss insecure pieces of code.

![OWASP Secure Coding Cheat Sheets](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/OWASP%20Secure%20Coding%20Cheat%20Sheets.png)

## Consider the Real World Scenario

* Given the vulnerabilities found in FinancePlus's web applications, how can the OWASP Top 10 list be used to identify and prioritize the mitigation of these vulnerabilities?
* Considering the gaps in secure coding practices at IFinancePlus, how can OWASP's Secure Coding Cheat Sheets be integrated into their development process to prevent future security issues?

## Knowledge Check

What type of security risks does the OWASP Top 10 list primarily address?

A. Hardware vulnerabilities.

B. Physical security breaches.

C. Web application security risks.

D. Network infrastructure vulnerabilities.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the purpose of the OWASP Secure Coding Cheat Sheets?

A. To provide guidelines for secure hardware configurations.

B. To offer recommendations for secure coding practices in web applications.

C. To list common network security tools.

D. To outline physical security measures for data centers.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The OWASP Top 10 includes network security as one of its main focus areas.

<details><summary>Answer</summary>
  <pre>
  False - The OWASP Top 10 specifically focuses on web application security risks, not network security.
  </pre>
</details>

## Summary

* OWASP, the Open Web Application Security Project, is a non-profit organization focused on improving software security.
* The OWASP Top 10 is a widely recognized document that outlines the ten most critical web application security risks.
* Key vulnerabilities in the 2021 OWASP Top 10 include Broken Access Control, Cryptographic Failures, Injection, and Insecure Design.
* OWASP provides Secure Coding Cheat Sheets, offering guidelines and best practices for secure coding in various programming languages.
* OWASP's resources are freely and openly available, aimed at educating developers, organizations, and individuals about web application security.

# Burp Suite

## Traffic Interception Tools

Nowadays, the traffic interception market is led by three main tools which are critical for security experts in analyzing and modifying web communications to detect vulnerabilities and conduct tests.
* Burp Suite: Burp Suite is an advanced web proxy written in Java. Although there is a free Community Edition for Burp, it is recommended to use the Professional Edition due to its additional features.
* ZAP: Zed Attack Proxy (ZAP) is an open-source web application security 􀀁 scanner written in Java. ZAP provides automated scanning, manual testing tools, and integrates with other security tools, making it a comprehensive solution for web security testing.
* Fiddler: Fiddler was developed as a web debugging proxy, enabling the examination of HTTP traffic for development purposes.

## Burp Suite Overview

Burp Suite is a graphical tool for testing web application security. It is a tool written in Java and developed by PortSwigger Web Security. It is one of the most commonly used HTTP/S interception proxies in web penetration testing and features high-level extensibility, versatility, and support for the development of independent add-ons.

![Burp Suite Overview](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Overview.png)

## Burp Suite Main Tools

* Repeater: The Repeater feature in Burp enables the repeated sending of packets to the server and allows users to monitor changes in the response. This tool is especially useful when inspecting server responses.
* Intruder: Intruder is Burp's brute-force tool. It enables pinpointing parameters and headers sent via HTTP/S requests and manipulating them using a pattern, a sequence, a rule, or a wordlist.
* Sequencer: Sequencer is similar to Intruder but instead of sending different payloads, it sends the same one and examines the randomness of generated tokens, cookies, and other identifiers to find a pattern.
* Decoder: The Decoder is not an essential tool, but it does save time by enabling data encoding/decoding from within the Burp framework.
* Comparer: The Comparer enables pieces of data to be compared from within the tool itself, without having to use external applications.

## Burp Suite Proxy

* Configuring Burp Suite as a proxy is crucial for intercepting and analyzing web traffic to identify and address security vulnerabilities in web applications.
* By default, Burp Suite starts a listening proxy on 127.0.0.1:8080.
* The web browser must be configured to use the proxy. For easier configuration, consider using the FoxyProxy browser add-on, which simplifies switching the browser's proxy settings.
* By default, only outgoing requests are intercepted.

![Burp Suite Proxy](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Proxy.png)

## Burp Suite Traffic Interception

* An important feature of Burp is its ability to intercept and modify HTTP/S requests and responses.
* Burp enables the configuration of rules that determine which messages will be marked for interception.
* Intercept options are found in the proxy tab.

![Burp Suite Traffic Interception](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Traffic%20Inspection.png)

## Burp Suite Traffic Manipulation

* The main feature· of a debugging proxy is traffic manipulation. In Burp, this can be done via the Intercept and Repeater tools.
* Interception will delay each packet if not whitelisted by the proxy's filtering rules.
* The traffic can then be inspected in Raw mode or Hex and there is also an option to only display the headers.
* Once inspected, the traffic can be edited, forwarded, or dropped.

![Burp Suite Traffic Manipulation](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Traffic%20Manipulation.png)

## Burp Suite Repeater

* The Repeater handles repetitive transmissions.
* A previously captured packet can be sent to the Repeater and then manipulated and sent again.
* The Repeater is highly effective for testing specific client-server communication.

![Burp Suite Repeater](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Repeater.png)

## Burp Suite Intruder

* The Intruder enables the brute-force of parameters and headers using various payloads.
* After capturing packets, they can be marked for substitution.
* Burp will try to automatically identify all parameters to be substituted and mark them with special symbols.
* Clearing the entire request of marked content can be done by clicking Clear.
* Once cleared, manual selection of specific content can be done by clicking Add.

![Burp Suite Intruder](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Intruder.png)

## Intruder Attack Types

Sniper
* The Sniper attack only uses one payload set, replacing one marked position at a time. It only replaces the first marked position with the payload and leaves all other positions at their original value. It then continues with the second position.

Battering Ram
* A Battering Ram attack places the same payload value in all positions. It only uses one payload set, loops through it, and replaces all positions with the payload value.

Pitchfork
* The Pitchfork attack uses one payload set for each position. The first request uses the first payload from each set, the second request uses the second payload from each set, and so on.

Cluster Bomb
* The Cluster Bomb attack tries all different payload combinations. It puts the first payload in the first position and the second payload in the second position, but when it loops through the payload sets, it tries all combinations.

## Burp Suite Sequencer

* The main functionality of the Sequencer is to test for randomness.
* If non-random values are used for tokens and cookies, they can be guessed and faked.
* The Sequencer can be configured to perform multiple tests to determine the unique bit order.

![Burp Suite Sequencer](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Burp%20Suite%20Sequencer.png)

## Consider the Real World Scenario

* How can Burp Suite be effectively used to identify and analyze security vulnerabilities in FinancePlus's web applications?
* Discuss how the Sequencer tool in Burp Suite can be utilized to analyze the randomness and security of session tokens in FinancePlus's web applications?

## Knowledge Check

What is the primary purpose of Burp Suite in web application security?

A. To serve as an advanced web proxy for security testing.

B. To design web interfaces.

C. To manage web servers.

D. To code in various programming languages.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What does the Repeater tool in Burp Suite facilitate?

A. Scanning for network vulnerabilities.

B. Managing databases.

C. Repetitive testing of specific client-server communications.

D. Styling web pages.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Burp Suite can be configured as a proxy to analyze web traffic for security vulnerabilities.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Burp Suite is an advanced web proxy tool developed by PortSwigger Web Security and is primarily used for testing the security of web applications.
* It features capabilities for intercepting and manipulating HTTP/S traffic, aiding in the identification and analysis of security vulnerabilities.
* Key components of Burp Suite include traffic interception and the Repeater, Intruder, and Sequencer tools.
* The Repeater tool is used for repetitive testing of specific client-server communications, while the Intruder tool facilitates brute-forcing parameters and headers with various payloads.
* The Sequencer tool in Burp Suite is important for testing the randomness of tokens and cookies, a critical aspect of session security.
* Burp Suite is highly regarded in the field of web penetration testing for its extensibility, versatility, and comprehensive suite of features for web application security testing.