# CS-305-Software-Security
SNHU CS 305 Software Security Portfolio – Artemis Financial Project
Client and Software Requirements:

Artemis Financial is a financial services company that wanted to improve the security of its software application and protect sensitive customer information. My responsibility was to identify existing security vulnerabilities, recommend mitigation techniques, and implement security enhancements. This included checksum verification and secure communication between the client and server.

Identifying Software Vulnerabilities:

One thing I did well was identifying vulnerable dependencies and understanding how they could affect the overall security of the application. I used both automated testing and manual code reviews rather than relying on a single method. Coding securely is important because even a small vulnerability can lead to serious consequences. From my experience in industrial maintenance, I understand how addressing a small problem early can prevent a much larger problem later. Software security works much the same way. It helps protect company assets, customer information, financial stability, and the company's reputation.

Challenges and Learning Experiences:

One of the more challenging parts of the vulnerability assessment was working with the OWASP Dependency-Check tool. Configuring the plugin, resolving API key issues, and understanding the vulnerability reports took some troubleshooting. However, this was also one of the most helpful parts of the course because it gave me experience using an automated security assessment tool and interpreting its results.

Increasing Layers of Security:

I increased the layers of security by implementing SHA-256 checksum verification, generating a self-signed digital certificate, enabling HTTPS communication, and using an environment variable to protect the keystore password. In the future, I would continue using OWASP Dependency-Check, manual code reviews, and the National Vulnerability Database to identify vulnerabilities. I would consider the severity, likelihood, and potential impact of each vulnerability when deciding which mitigation techniques to implement.

Functional and Security Testing:

To make certain the application remained functional, I compiled and executed the refactored code and tested the checksum verification through a secure HTTPS connection. I also manually reviewed the code for syntactical, logical, and security issues. After refactoring the application, I performed another dependency assessment and compared the results against the original assessment. The reported vulnerability totals did not increase, and the application continued to function as expected. The existing dependency vulnerabilities would still need to be addressed before production deployment.

Resources, Tools, and Coding Practices:

Several tools and resources from this course will be useful in future assignments and professional projects. These include Eclipse, Maven, OWASP Dependency-Check, Java Keytool, Java's MessageDigest class, and browser developer tools. I also learned the importance of using established cryptographic libraries, protecting credentials, reviewing dependencies, and performing security testing throughout the development process rather than waiting until the application is finished.

Demonstrating My Skills to Future Employers:

I would show future employers my completed Artemis Financial Practices for Secure Software Report because it demonstrates my ability to identify security concerns, implement security enhancements, troubleshoot problems, and verify that an application remains functional after changes are made. It also demonstrates my ability to document technical processes and communicate findings. These skills complement my previous experience in industrial maintenance, where troubleshooting, preventive maintenance, safety, and documentation were important parts of my daily responsibilities.
