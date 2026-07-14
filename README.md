💾 SQL Filters for Security Investigations
Using SQL queries with filters to investigate security incidents and gather information for security updates. Completed as part of the Google Cybersecurity Professional Certificate.

📖 Project Overview
Performed a series of security-focused SQL queries against an organization's databases to investigate suspicious activity and gather information required for security updates. Applied various SQL filtering techniques including AND, OR, NOT, and LIKE operators to extract precise information from log and employee tables.

🎯 Scenario
As a security analyst, I was tasked with investigating potential security incidents and identifying assets that needed security updates. Using SQL queries on two organizational tables (log_in_attempts and employees), I filtered data to answer specific security questions.

🛠️ Tools & Skills Used
SQL (Structured Query Language) — MariaDB
WHERE clause filtering
AND / OR / NOT logical operators
LIKE operator with wildcard pattern matching
Log analysis for suspicious activity
Asset identification for security updates

🔍 Investigation 1: After-Hours Failed Login Attempts

![After-hours failed logins](sql1.png)

A potential security incident occurred after business hours (after 18:00). All failed login attempts after this time needed to be investigated.

Query used: SELECT * FROM log_in_attempts WHERE login_time > '18:00' AND success = FALSE;

Explanation: Selected all columns from the log_in_attempts table. Used WHERE clause with AND to combine two conditions — login_time greater than 18:00 (after-hours attempts) and success equals FALSE (failed attempts only).

After-hours failed logins

🔍 Investigation 2: Login Attempts on Specific Dates
A suspicious event occurred on 2022-05-09. Login activity from that day AND the day before needed to be investigated.

Query used: SELECT * FROM log_in_attempts WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';

Explanation: Used WHERE clause with OR operator to filter for logins on either date. The OR operator returns rows matching either condition, helping establish activity patterns before and during suspicious events.

🔍 Investigation 3: Login Attempts Outside of Mexico

![Non-Mexico login attempts](sql2.png)

Investigate login attempts occurring outside of Mexico for potential unauthorized access.

Query used: SELECT * FROM log_in_attempts WHERE NOT country LIKE 'MEX%';

Explanation: Used NOT with LIKE and the % wildcard to exclude countries starting with "MEX". The pattern 'MEX%' matches both "MEX" and "MEXICO" in the dataset. The % symbol is a wildcard representing any number of characters.

Non-Mexico login attempts

🔍 Investigation 4: Marketing Department (East Building)

![Marketing East building](sql3.png)

The organization needed to update computers for employees in the Marketing department in the East building.

Query used: SELECT * FROM employees WHERE department = 'Marketing' AND office LIKE 'East%';

Explanation: Used WHERE with AND to combine two conditions — department equals Marketing and office matches any string starting with "East" (East-170, East-195, East-267, etc.).

Marketing East building

🔍 Investigation 5: Finance or Sales Employees
The machines for Finance and Sales employees needed a different security update. Identify all employees from both departments.

Query used: SELECT * FROM employees WHERE department = 'Finance' OR department = 'Sales';

Explanation: Used OR operator instead of AND because I want employees in either department. AND would have returned zero results (no employee is in both departments at the same time).

🔍 Investigation 6: All Non-IT Employees

![Non-IT employees](sql4.png)

Identify all employees who are NOT in the Information Technology department for a targeted security update.

Query used: SELECT * FROM employees WHERE NOT department = 'Information Technology';

Explanation: Used WHERE with NOT operator to exclude the IT department, returning all employees except those in Information Technology.

Non-IT employees

📊 Summary of SQL Techniques Used:
WHERE — filter rows based on a condition
AND — both conditions must be true
OR — either condition can be true
NOT — negates a condition
LIKE — pattern matching
% — wildcard representing any characters

💡 Key Concepts Applied
SQL Filtering — extracting specific data from large datasets
Boolean Logic — combining conditions with AND, OR, NOT
Pattern Matching — using wildcards to match variable data
Log Analysis — investigating security incidents through log queries
Asset Management — identifying systems that require security updates

🎓 Lessons Learned
SQL is essential for SOC analysts — used daily to query SIEMs and databases
The right operator matters — using AND when you should use OR returns wrong results
Wildcards are powerful — LIKE with % enables flexible pattern matching
Data-driven security — investigations are grounded in evidence pulled from logs
Query precision — well-crafted queries save hours of manual review

🛡️ Real-World Applications
These SQL skills directly translate to real SOC work:

SIEM queries (Splunk SPL, Elastic KQL — same logic)
Threat hunting — searching logs for indicators of compromise
Incident investigation — correlating events across systems
Asset inventory — identifying systems needing patches
User activity monitoring — tracking login patterns and anomalies

📚 Certificate Context
This project was completed as part of the Google Cybersecurity Professional Certificate on Coursera, demonstrating practical application of SQL for security investigations in a simulated enterprise environment.

👤 Author
Yorgo Albitar
Cybersecurity Student | Aspiring SOC Analyst
Email: Yorgobitar59@gmail.com
GitHub: https://github.com/Yorgo-Albitar
