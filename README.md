# CS 305 - Software Security

## Artemis Financial

Artemis Financial is a financial consulting company that helps its customers with savings, retirement, investments, and insurance. The company wanted to improve the security of its software application and protect sensitive financial information. My responsibility was to identify security vulnerabilities and implement security measures to protect data during communication.

## Vulnerability Assessment

One thing I did well was identifying security issues through both manual code review and dependency scanning. Secure coding is important because even a small vulnerability could expose sensitive customer information. Improving software security helps companies maintain customer trust, prevent financial losses, and protect their reputation.

## Challenges

The most challenging part was reviewing the dependency-check report because it contained hundreds of vulnerability findings. I had to understand which libraries were affected and determine whether the findings applied to how the application was being used. This helped me understand why manually reviewing vulnerability reports is important.

## Layers of Security

I increased the layers of security by implementing HTTPS, generating a self-signed certificate, and using SHA-256 for checksum verification. In future projects, I would continue using OWASP Dependency-Check alongside manual code reviews. I would also consider the severity of each vulnerability and how it could affect the application before deciding how to address it.

## Functional and Security Testing

I tested the application by running it in Eclipse, checking the HTTPS connection, and verifying the checksum. All four of my tests passed, including a test that checked whether changing the original data would produce a mismatch. I also compared the dependency-check results before and after refactoring and found no new vulnerability findings among the dependencies tested.

## Resources and Tools

Eclipse, Java Keytool, Maven, and OWASP Dependency-Check were helpful throughout this course. OWASP (n.d.) recommends having "security actions built into each phase" of the software development lifecycle. I plan to apply this practice to future projects, including my personal software and game development projects.

## Skills Demonstrated

I would show future employers my Practices for Secure Software Report because it demonstrates my experience with identifying vulnerabilities, implementing security measures, and testing a Java application. The screenshots also provide evidence that the application was successfully tested. This project helped me better understand how software security can be integrated into the development process.

## Reference

OWASP Foundation. (n.d.). [Secure development and integration](https://devguide.owasp.org/en/02-foundations/02-secure-development/).
