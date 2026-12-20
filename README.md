# softwareSecurity-
# Artemis Financial - Software Security Project

## Project Overview
Artemis Financial needed to improve its application's security to ensure data integrity and secure client-server communication. This was accomplished by identifying vulnerabilities and implementing industry standard secure coding practices. 

# Security Improvements

- SHA-256 hashing to ensure data remains unchanged.
- Applied HTTPS instead of HTTP to secure data in transit. 
- Generated a self-signed certificate using Java Keytool. 
- Used OWASP Dependency-Check to identify known vulnerbilities in the application's  dependencies.
- Manually reviewed code for syntax, logical and security concerns.

# Testing 

After refactoring the code, I ran a OWASP Dependency-Check to check for known vulnerabilities. Moreover, a secure HTTPS connection was verified and recognized by my browser (Chrome). 

# Takeaways

In the future, I will continue to use the OWASP Dependency-Check Tool to indentify known vulnerabilities in the libraries used by my code and review the results for false positives.

One of the most challenging parts of securing this application was configuring HTTPS and for my browser to recognize the application as secure. My mistake was generating the certificate using "developer" as the hostname instead of "localhost", which caused a hostname mismatch.

This experience taught me how to troubleshoot issues in the process of securing applications. Moreover, I learned that small discrepancies are really security weaknesses that attackers could exploit and should never be overlooked. I hope this experience will teach me to pay more attention to the little details which are a crucial aspect of good coding practices. 
