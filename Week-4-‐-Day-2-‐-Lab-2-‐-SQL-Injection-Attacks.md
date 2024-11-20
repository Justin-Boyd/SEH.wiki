# Task 1

Start by opening Firefox from the Desktop and navigating to the website admin.internal.

![Task 1](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/SQL%20Injection%20Attacks/Task%201.png)

# Task 2

Familiarize yourself with the website's standard authentication process. Use random credentials to test the normal login behavior.

![Task 2](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/SQL%20Injection%20Attacks/Task%202.png)

# Task 3

Attempt a basic Boolean-based SQL injection attack (' or 1=1-- - ) to bypass the website's authentication. Use the SQL injection string in either the username or password field to manipulate the SQL query.

![Task 3](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/SQL%20Injection%20Attacks/Task%203.png)

# Task 4

Advance to a more precise SQL injection technique (' or 1=1 and id=2-- - ) aimed at accessing a specific user account. Use a targeted payload in the login field to attempt access based on the user IDs in the SQL database.

![Task 4](https://github.com/Justin-Boyd/SEH/blob/main/Images/Labs/SQL%20Injection%20Attacks/Task%204.png)