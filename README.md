<div align="center">

# Artemis Financial Secure Software Project

**CS 305 Software Security Portfolio Reflection**

</div>



## Project Overview

Artemis Financial was the client for this project. The company provides financial consulting services and develops individualized plans for customers, including savings, retirement, investment, and insurance planning. Because Artemis Financial handles sensitive customer and financial data, the company needed its application reviewed and refactored to improve secure communication, reduce vulnerabilities, and support safer software practices.



## Security Assessment

During the vulnerability assessment, I reviewed the application’s source code and dependency report to identify security concerns. Some of the main issues included hardcoded database credentials, use of the root database account, missing input validation, lack of visible authentication and authorization controls, insecure error handling, large upload limits, and outdated dependencies.

Secure coding is important because it helps protect customer data, business operations, and company reputation. For a financial services company, software security adds value by reducing risk, increasing customer trust, and helping prevent avoidable security incidents.



## Security Improvements

For the secure software portion of the project, I refactored the Spring Boot application to add stronger security features. I configured HTTPS communication on port `8443`, generated a self-signed certificate with Java Keytool, and added a `/hash` endpoint that uses SHA-256 checksum verification.

Key improvements included:

* Configured HTTPS using SSL/TLS settings
* Generated and exported a self-signed certificate
* Added SHA-256 checksum verification
* Used Java’s built-in `MessageDigest` class
* Verified the secure webpage at `https://localhost:8443/hash`
* Ran OWASP Dependency-Check for secondary static testing
* Manually reviewed the refactored code for syntax, logic, and security concerns



## Challenges and Lessons Learned

The most challenging part of the project was reviewing the dependency-check results and deciding which vulnerabilities should be prioritized. The report included many findings across frameworks and libraries such as Spring Boot, Tomcat, Jackson, SnakeYAML, Bouncy Castle, and logging dependencies.

Another challenge was configuring HTTPS correctly after generating the certificate. When I created and updated the self-signed certificate, I had to troubleshoot build failures, keystore issues, certificate trust settings, and the connection between the keystore.p12 file and the Spring Boot application.properties configuration. This helped me better understand how certificate aliases, passwords, keystore paths, and browser trust settings all work together when securing a local web application.

This process taught me that secure software development involves more than writing functional code. It also requires careful configuration, testing, dependency review, documentation, and troubleshooting to make sure the application remains both functional and secure.


## Tools and Practices Used

| Category             | Tools / Practices                    |
| -------------------- | ------------------------------------ |
| Language & Framework | Java, Spring Boot                    |
| Build Tool           | Maven                                |
| Security Tools       | OWASP Dependency-Check, Java Keytool |
| Cryptography         | SHA-256, HTTPS/SSL                   |
| Review Methods       | Manual code review, static testing   |
| Research             | CVE/NVD records, OWASP guidance      |



## Portfolio Reflection

This project shows my ability to assess software security risks, document vulnerabilities, recommend mitigation strategies, and apply secure coding practices in a Java Spring Boot application. It also demonstrates experience with HTTPS configuration, certificate generation, checksum verification, dependency scanning, and technical documentation.

Future employers could review this project as an example of my ability to identify security weaknesses, improve an application’s security posture, and validate that refactored code remains functional and secure.



<div align="center">


**Key Takeaway:** Secure software development requires continuous review, testing, documentation, and responsible coding practices throughout the software development lifecycle.

</div>
