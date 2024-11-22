# XSS

Cross-site scripting, commonly known as XSS, is a prevalent security vulnerability within web applications. It occurs when an attacker injects malicious scripts into the content of otherwise trusted websites. These scripts execute on the client's browser, leading to a variety of malicious activities, such as stealing session cookies, defacing websites, or redirecting users to fraudulent sites. XSS attacks often exploit weaknesses in web applications that fail to properly validate or encode user input. JavaScript is frequently used in these attacks due to its ubiquitous support across modern browsers and its ability to dynamically manipulate client-side content.

Key Points:
* XSS is a client-side code injection vulnerability.
* It exploit a vulnerable fields or parameters and may affect other users.
* Malicious scripts are stored or reflected in web content, executing in the user's browser.
* Commonly associated with JavaScript, XSS can compromise user sessions and data security.

## JavaScript

JavaScript is a versatile scripting language that powers interactive web content. It enables dynamic updates, controls multimedia, animates images, and much more, enhancing user experience in web applications. As a client-side language, JavaScript runs in the user's web browser, allowing web developers to implement complex features and responsive interfaces.

Key Attributes:
* Interactivity: Enriches web pages with interactive elements.
* Client-Side Execution: Runs directly in the browser, reducing server load.
* Universality: Supported by all modern web browsers.

## Implementing JavaScript in HTML

* JavaScript can be integrated into HTML pages in three ways, each serving different needs:
1. In-Line JavaScript: Directly places JavaScript code within HTML elements, typically used for quick functions tied to user actions like onclick.
2. In-File JavaScript: Embeds JavaScript within <script> tags in the HTML file, keeping the code and content in a single file for simplicity.
3. External JavaScript File: Links to a separate .js file, promoting reusability and separation of concerns, ideal for larger projects and appear as references, such as <script src="[js file]">, where the file can be local or remote.

![Implementing JavaScript in HTML](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Implementing%20JavaScript%20in%20HTML.png)

## XSS Types

Cross-site scripting (XSS) attacks are categorized into three primary types, each exploiting different web application vulnerabilities:
* Stored XSS (Persistent XSS): Malicious script is permanently stored on the target server, such as in a database, and is executed every time the user accesses the infected page or feature.
* Reflected XSS (Non-Persistent XSS): The malicious script is part of the request sent to the server and is immediately reflected back in the server's response, typically executed through a URL or an immediate server response.
* DOM-Based XSS: The attack payload is executed as a result of modifying the application's DOM (Document Object Model) in the client's browser. The payload won't be sent to the server.

## Stored XSS

Stored cross-site scripting, or stored XSS, is an attack in which a malicious script is inserted into a web application's server, persistently executing whenever the compromised resource is accessed. This script, stored on the server, can affect multiple users over time.

Characteristics:
* Permanence: Malicious scripts are stored on the server and persist across sessions.
* Wide Impact: Can affect multiple users, not just the one who triggers the script.
* Common Targets: Comment sections, forums, and message boards are frequent targets.

![Stored XSS](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Stored%20XSS.png)

## Reflected XSS

Reflected cross-site scripting, or reflected XSS, occurs when an attacker crafts a malicious URL containing a script, which is then executed on the victim's browser upon clicking or visiting. Unlike stored XSS, reflected XSS doesn't store the script on the server; instead, it bounces off the web server back to the user's browser.

Characteristics:
* User-Triggered: Execution relies on individual user actions, such as clicking a link.
* Non-Persistent: The script is not saved on the server and only runs in the current session.
* Delivery Method: Often distributed via emails or other messages that require user interaction.

![Reflected XSS](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Reflected%20XSS.png)

## DOM-Based XSS

DOM-based XSS attacks exploit the client-side scripting of a web application by manipulating the Document Object Model (DOM) in the browser. This attack occurs when the web application's client-side scripts write data provided by the user to the DOM without proper sanitization.

Characteristics:
* Client-Side Execution: The malicious payload is executed in the user's browser without sending the payload to the server.
* DOM Manipulation: Relies on altering the environment of the webpage's DOM using JavaScript.
* User Interaction: Often triggered by user actions like mouse clicks or form submissions.

![DOM-Based XSS](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/DOM-Based%20XSS.png)

## XSS Attack Goals

* Session Hijacking: To seize control of a user's active session with a web service.
* Data Theft: To harvest sensitive personal and financial information from users.
* Malware Spreading: To distribute malicious software such as Trojans to users' devices.
* Defacement: To maliciously alter a website's content or appearance.
* Phishing: To deceive users into divulging their credentials or other confidential data.
* Clickjacking: To trick users into clicking on something different from what they perceive, often to take control of their actions on a website.

## XSS Mitigation Strategies

Effective XSS mitigation involves a combination of secure coding practices and the implementation of protective HTTP headers. These measures are crucial to ensure data integrity and user safety.

1. Secure Coding Practices:
* Input Validation with Regular Expressions (RegEx): Employ RegEx to validate user inputs, ensuring they conform to expected formats and do not contain malicious scripts.
* Encoding Functions:
> * htmlspecialchars: Use this function to convert special characters to HTML entities. This is particularly effective against XSS in contexts where HTML is interpreted.
> * htmlentities: Convert all applicable characters to HTML entities. This function is more comprehensive than htmlspecialchars and is useful when the entire input string should be treated as text, not executable HTML.

2. Protection Headers:
* Content-Security-Policy (CSP): Implement CSP headers to control the resources that the browser is allowed to load, preventing the execution of inline scripts or loading of external resources from unauthorized sources.
* X-Frame-Options: Set this header to SAMEORIGIN or DENY to prevent clickjacking attacks by controlling whether a browser should allow a page to be rendered in a frame or iframe.
* HttpOnly Cookies: Use the HttpOnly flag in cookies to prevent client-side scripts from accessing sensitive cookie data, thereby reducing the risk of stolen session tokens through XSS.

In the Example:
1. HTTP headers like X-Frame-Options and Content-Security-Policy are set at the top of the PHP script to add an additional layer of security against XSS and clickjacking attacks.
2. htmlenti ties () is used within a PHP script to convert characters to HTML entities, rendering the user input safe to display.

![XSS Mitigation Strategies](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/XSS%20Mitigation%20Strategies.png)

## Consider the Real World Scenario

* Discuss the unique challenges posed by stored, reflected, and DOM-based XSS vulnerabilities in the context of FinancePlus. Consider their potential impacts on user data and system integrity.
* What measures can FinancePlus implement to safeguard against XSS threats like session hijacking and data theft, focusing on both technical defenses and user-awareness strategies?
* How can FinancePlus effectively apply XSS mitigation strategies like input validation with RegEx and Content-Security-Policy in their web environment?

## Knowledge Check

What type of attack is cross-site scripting (XSS)?

A. A server-side code injection attack.

B. A data encryption method.

C. A client-side code injection vulnerability.

D. A network scanning technique.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What allows XSS attacks to dynamically manipulate client-side content?

A. PHP

B. JavaScript

C. SQL

D. HTML

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

DOM-based XSS attacks involve malicious scripts stored on a web server.

<details><summary>Answer</summary>
  <pre>
  False - DOM-based XSS attacks involve manipulating the Document Object Model in the browser, not scripts stored on a server.
  </pre>
</details>

## Summary

* XSS (Cross-Site Scripting) is a common vulnerability in web applications characterized by attackers injecting malicious scripts into trusted websites.
* These attacks exploit weaknesses in web applications that do not properly validate or encode user inputs.
* JavaScript is often used in XSS attacks for its ability to dynamically manipulate client-side content.
* XSS attacks are categorized into stored XSS, reflected XSS, and DOM-based XSS.
* Stored XSS involves the permanent storage of malicious scripts on the server, affecting multiple users.
* Reflected XSS occurs when a malicious script in a URL or request is immediately reflected back to the user's browser.
* DOM-based XSS exploits the client-side scripting of a web application by manipulating the DOM with JavaScript.
* Common goals of XSS attacks include session hijacking, data theft, malware spreading, defacement, phishing, and clickjacking.
* Mitigation strategies for XSS include input validation using regular expressions (RegEx), using encoding functions like htmlspecialchars and htmlentities, and implementing protective HTTP headers like Content-Security-Policy and X-Frame-Options.
* The HttpOnly flag in cookies is used to prevent client-side scripts from accessing sensitive cookie data.

# SQL Injection

SQL injection (SQLi) is a critical vulnerability in web applications that affects their data handling. It arises when user inputs are improperly sanitized, enabling attackers to inject malicious SQL queries. This vulnerability allows unauthorized access data modification, or control over database functions. The actual attack, known as SQLi, exploits this flaw, leveraging weak input validation to manipulate database interactions.

Key Points:
* Data Compromise: SQL injection can lead to unauthorized viewing, alteration, or deletion of sensitive data.
* Security Bypass: Attackers can use SQL injection to bypass authentication and authorization mechanisms.
* Potential for Extensive Damage: Depending on permissions, SQL injection can lead to a complete takeover of the database and associated applications.

## Database Types

Databases are essential for storing, managing, and retrieving data, and they come in two main types: Relational and non-relational.

1. Relational Databases:
* Structure: Organized into tables with rows and columns.
* Data Integrity: Uses structured query language (SQL) for access, ensuring strict data integrity and relationships.
* Examples: MySQL, PostgreSQL, Oracle, and SQL Server.
* Use Cases: Best for complex queries and where data integrity is paramount.

2. Non-Relational Databases (NoSQL):
* Flexible Schema: Allows storage of unstructured data like documents, key-value pairs, wide-column stores, or graphs.
* Scalability: Often preferred for their ability to handle large volumes of data and horizontal scaling.
* Examples: MongoDB, Apache Cassandra, Redis, and CouchDB.
* Use Cases: Ideal for big data applications, real-time web applications, and when rapid development is required.

## SQL Database Structure

SQL databases, known for their structured organization, use a specific schema to arrange data. This structure is fundamental for ensuring data integrity and facilitating complex data manipulation.

Key Elements:
* Entities (Tables): The core of SQL databases, where data is stored in rows and columns. Each table represents a different entity (e.g., customers, orders, etc.).
* Attributes (Columns): Define the data type and nature of the information stored (e.g., name, price, date).
* Records (Rows): Each row represents a single record with unique data corresponding to the columns.
* Primary Key: A unique identifier for each row in a table, ensuring that no two rows have the same value.
* Indexes: Improve the speed of data retrieval operations by creating an internal structure to quickly locate data without scanning the entire table.

## Information Schema

The information schema, known as information schema, is a critical feature in SQL databases that provides an essential view into the database's metadata, crucial for both database management and cybersecurity.

Core Aspects:
* Standardized Structure: Offers a uniform set of read-only views that provide information about database objects, such as tables, columns, and stored procedures.
* Data Accessibility: Enables the querying of metadata, including data types, constraints, default values, and relationships between tables.
* Cross-DBMS Compatibility: information schema remains consistent across various SQL database systems, making it a versatile tool for database administrators and security professionals.

Cybersecurity Perspective:
* Reconnaissance Tool in SQL Injection: Attackers can exploit the information_schema in SQL injection attacks to understand the database layout and to target specific data.
* Privilege Management: Protecting access to the information schema is vital as it contains detailed information about the database's structure and schema.
* Audit and Monitoring: Regularly monitoring access to the information_schema can help detect unusual activities that might indicate a security breach or an ongoing attack.

![Information Schema](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Information%20Schema.png)

## SQL Queries in MySQL

In MySQL, SQL queries are the primary means of interacting with and manipulating data stored in relational databases. They allow for a diverse range of operations, from data retrieval and filtering to complex data manipulation. Understanding the structure and application of these queries is essential for effectively managing and querying your MySQL database.

1. SELECT Statement: Used to select data from a database.
* Syntax: SELECT columnl, column2 FROM table name;
* Retrieves specific columns from a table.

2. ORDER BY Clause: Sorts the result set in ascending or descending order.
* Syntax: SELECT columnl, column2 FROM table name ORDER BY columnl ASCIDESC;
* Sorts the retrieved data based on specified column(s).

3. UNION SELECT Statement: Combines the result sets of two or more SELECT statements.
* Syntax: SELECT column1 FROM tablel UNION SELECT columnl FROM table2;
* Each SELECT statement within UNION must have the same number of columns in the result sets with similar data types.

4. Using OR in SELECT: Selects records matching either of two conditions.
* Syntax: SELECT columnl FROM table name WHERE conditionl OR condition2;
* Retrieves data that meets either of the specified conditions.

5. WHERE Clause: Filters records based on specified conditions.
* Syntax: SELECT columnl, column2 FROM table name WHERE condition;
* Only includes rows that meet the condition in the result set.

6. FROM Clause: Specifies the table from which data is selected or deleted.
* Syntax: SELECT columnl FROM table_name;
* Indicates the source of the data.

7. LIKE Operator: Used in a WHERE clause to search for a specified pattern.
* Syntax: SELECT columnl FROM table name WHERE columnl LIKE pattern;
* Finds records where data in a column matches the given pattern (use'%' as a wildcard).

## SQLi Types

SQL injection attacks can be categorized into several types, each exploiting different vulnerabilities in a web application's interaction with its database.

1. In-Band SQLi (Classic):
* Characteristics: Relies on the same communication channel for both the attack and to gather results.
* Error-Based SQLi: Utilizes error messages from the database to learn about its structure. Attackers intentionally provoke errors to reveal database details.
* Union-Based SQLi: Employs the UNION SQL operator to merge results from multiple SELECT queries, extracting data from other tables.

2. Inferential SQLi (Blind SQLi):
* Characteristics: No data is transferred via the web application and the attacker reconstructs the database structure by observing responses.
* Boolean-Based Blind SQLi: Involves sending queries that return true or false outcomes. Depending on the response (e.g., page content changes or remains the same), the attacker infers the data.
* Time-Based Blind SQLi: Queries cause a delay in the database response. Based on the time taken to respond, the attacker can infer if the condition in the SQL query was true or false.

3. Out-of-Band SQLi:
* Characteristics: Relies on a different channel (other than the web application) to receive the SOL query results.
* Usage: Employed when an attacker cannot use the same channel to send the attack and gather information or when server responses aren't visible to the attacker.
* Mechanism: The data is retrieved using DNS or HTTP requests from the database server to a machine controlled by the attacker.

## Bypassing Login Authentication

SQL injection can be exploited to bypass login pages, particularly if user inputs are not properly sanitized. Attackers manipulate SQL queries via input fields to gain unauthorized access. 

Example: Bypassing Login Page
* Scenario: A login form with 'username' and 'password' fields. 
* Standard Query: SELECT * FROM users WHERE username = '$username' AND password= '$password';
* Injection Payload: Entering admin' OR '1' = '1' - - - in the username field. 
* Manipulated Query: SELECT * FROM users WHERE username = 'admin' OR '1'='1' -- -' AND password = '';
* Result: The '1 ' = '1' is always true, and -- comments out the rest of the query, bypassing the password check.

How it Works:
1. Input Handling: The input admin' OR '1 '='1' -- - is injected into the query.
2. Query Alteration: The injected code modifies the query logic, causing it to always return true.
3. Bypassing Authentication: The altered query ignores the password check, allowing access without valid credentials.

![Bypassing Login Authentication](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/Bypassing%20Login%20Authentication.png)

## SQLi Attack Flow

1. Cause an error by using '
2. Study the error
3. Modify the query using -- -
4. Inject the customized query
5. Enumeration is achieved

## SQLi Enumeration Vectors

Enumeration vectors are crucial in SQL injection attacks for gathering specific information about the database. They focus on extracting details about the version, users, and the structure of the database, which can be pivotal for further exploitation. 

Version Enumeration:
* To identify the database version, attackers use the version () function. This function returns the version details of the database server, which can be critical in identifying potential vulnerabilities.
* Example Query: SELECT version();
* This information helps tailor attacks to exploit version-specific vulnerabilities.

User Enumeration:
* The user() function is commonly employed to retrieve the current database user. Knowing which user the database is operating under can reveal potential privilege levels and targets for exploitation.
* Example Query: SELECT user();
* Understanding the user context is essential for planning subsequent attack stages, such as privilege escalation.

Structure Enumeration:
* The information schema database is a focal point for understanding the structure of the target database. It contains metadata about all the other databases, tables, and columns in the SQL server.
* By querying the information_schema, attackers can map out the database architecture, uncovering table names, column data types, and their relationships, which are vital for the formulation of more precise SQL injection attacks.

## SQLi Automation

SQL injection automation tools significantly streamline the process of detecting and exploiting SQL injection vulnerabilities. SQLMap stands out as a prominent tool in this category, offering a comprehensive solution for automating the detection and exploitation of SQL injection flaws.

SQLMap: A Premier SQL Injection Tool
* Functionality: Automates the process of detecting and exploiting SQL injection vulnerabilities in web applications.
* Versatility: Capable of performing a wide array of SQL injection techniques, including boolean-based blind, time-based blind, error-based, UNION query-based, and stacked queries.
* Database Support: Compatible with a vast range of database management systems, such as MySQL, Oracle, PostgreSQL, Microsoft SQL Server, SQLite, and more.
* Features:
> * Database fingerprinting, data retrieval, and remote code execution capabilities.
> * Supports direct connection to the database without passing via an SQL injection by providing; DBMS credentials, IP address, port, and database name.
> * Automatic recognition of password hash formats and support for cracking them using a dictionary-based attack.

The sqlmap -r req. txt command runs sqlmap on a captured web request, which is stored in the file req.txt. This request was captured using Burp Suite and exported for analysis. Sqlmap will assess this request for SQL injection vulnerabilities, leveraging its capabilities to detect and potentially exploit any weaknesses found within the web application targeted by the request.

![SQLi Automation](https://github.com/Justin-Boyd/SEH/blob/main/Images/Weeks/Week%204/SQLi%20Automation.png)

## SQLi Goals

* Access and Exfiltration: Gain unauthorized access to sensitive data, including user credentials and personal information, and exfiltrate this data for misuse or sale.
* Database Control and Manipulation: Acquire administrative control over the database to modify, delete, or insert data, compromising data integrity and application functionality.
* Authentication Bypass: Circumvent security mechanisms to access restricted areas of the application without proper credentials, potentially exploiting further vulnerabilities.
* Launchpad for Additional Attacks: Use the compromised system as a base for launching further attacks, either within the same network or against other targets.
* Service Disruption: Disrupt the normal functioning of the application or service, either through data corruption or by overwhelming the system with malicious queries.

## Main SQLi Mitigation Strategies

1. Input Validation and Sanitization:
* Enforce strict input validation to ensure that only expected data types are processed.
* Sanitize user inputs to remove or neutralize potentially harmful data before it's processed by the application.

2. Use of Prepared Statements with Parameterized Queries:
* Crucial for preventing SQLi as they separate SQL code from data.
* Works by precompiling the SQL statement, allowing the database to distinguish between code and data regardless of user input.
* Example: In PHP, using PDO (PHP Data Objects) or MySQLi to prepare statements ensures that user input is treated as data.

3. Implementing Web Application Firewalls (WAF):
* WAFs act as a shield between the web application and the internet, scrutinizing incoming traffic for malicious data.
* They use predefined or custom rules to identify and block SQL injection attempts.
* WAFs are effective in protecting against known attack patterns and can be regularly updated for emerging threat.

## Consider the Real World Scenario

* How did the SQLi attack compromise FinancePlus's employee database and which key vulnerabilities were exploited?
* How can the use of prepared statements and parameterized queries strengthen FinancePlus's defense against SQLi?
* What is the significance of setting up web application firewalls (WAFs) in guarding against future SQLi threats at FinancePlus?

## Knowledge Check

What is one of the main goals of SQL injection {SQLi)?

A. To manipulate a database by injecting malicious SQL queries.

B. To create new databases.

C. To manage user permissions in a database.

D. To enhance database performance.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What does the 'information schema' in SQL databases provide?

A. Encryption algorithms for data security.

B. An interface for SQL query optimization.

C. A tool for database backup.

D. A view into the database's metadata.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

The UNION SELECT statement in SQL is used to merge the result sets of two or more SELECT statements.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* SQL injection is a critical security vulnerability that allows attackers to manipulate databases by injecting malicious SQL queries.
* It can lead to unauthorized viewing, alteration, or deletion of sensitive data and can bypass authentication and authorization mechanisms.
* Relational databases, organized into tables with rows and columns, use SQL for data integrity and relationships, while non-relational databases are more flexible and scalable.
* SQL databases use a structured schema with tables, columns, rows, primary keys, and indexes for data organization and integrity.
* The information schema in SQL databases provides metadata about database objects and is essential for both database management and cybersecurity.
* SQL queries in MySQL, including SELECT statements and WHERE, LIKE, and UNION clauses, allow for data manipulation and retrieval.
* SQL injection can be categorized into in-band, inferential (Blind), and out-of-band types, each exploiting different vulnerabilities.
* Attackers can use SQL injection to bypass login authentication, manipulate database queries, and gain unauthorized access.
* Enumeration vectors in SQL injection attacks help gather information about the database's version, users, and structure.
* SQL injection automation tools like SQLMap streamline the process of detecting and exploiting SQL injection vulnerabilities.
* The goals of SQLi attacks include accessing and exfiltrating sensitive data, controlling the database, bypassing authentication, launching additional attacks, and disrupting services.
* Mitigating SQLi includes input validation and sanitization, using prepared statements with parameterized queries, and implementing web application firewalls.