# Ethical Issues

- Identify any ethical concerns related to your software.
  - User’s Personal and Sensitive information
  - Bias: Machine Learning models can potentially favor certain skill levels and body types
  - Dependency: We want users to use Pathfinder as a tool to enhance one's climbing ability; we don't want users to depend on the app.
- Does your software meet users' privacy expectations?
  - Pathfinder is designed to meet user’s privacy expectations. We will do this by limiting the amount of personal/sensitive data that is used. The app will ensure that only necessary user data is collected. The app will also provide a method of opting out of the data sharing that is clear and has the users privacy in mind.
- Could your software result in discrimination based on race, gender, religion, or other factors? How does your software address these concerns?
  - Pathfinder could potentially discriminate if our machine learning models do not use diverse data sets. We plan on addressing this issue by regularly checking our data so it has representation among a variety of demographics.
Can your software be misused by some users to harm others or the public? How do you prevent this?
Despite Pathfinder being designed as a tool to help climbers, misuse is a possibility. The misuse can come in the form of bias/errors in the models. We plan on preventing this by regularly checking our models to make sure everything is working accurately and there is minimal bias. Another issue that may occur is users can become dependent on Pathfinder. Although this isn’t harmful in the sense of injury, being dependent on the app can limit a climber's critical thinking when solving routes. Pathfinder plans on preventing this by providing disclaimers that Pathfinder is a tool to enhance one's climbing ability but it should not be relied on.


# Legal Issues
- Identify any legal concerns related to your software
  - Consent from users to use their video recording and have access to their storage
  - User Privacy and Data Protection
  - Misidentification of Routes Leading to Incorrect Guidance
  - Ensuring that the software does not infringe on intellectual property rights
  - End-user Agreements and Disclaimers
- Is your software complying with all licensing agreements? List all third-party software you plan to use and ensure you have the right to use them as intended.
  - TensorFlow
    - The Apache 2.0 License allows users to use, modify, and distribute TensorFlow for commercial and non-commercial purposes.
  - OpenCV
    - The Apache 2.0 License allows users to use, modify, and distribute OpenCV for commercial and non-commercial purposes.
  - YOLO
    - The MIT License does not impose any restrictions on commercial use, and companies can use YOLO in their products and services without needing to obtain additional licenses or pay royalties.
  - Google Cloud API
    - No special license necessary, access is granted through the Google Cloud APIs Terms of Service agreement.
  - OpenAI API
    - The MIT License does not impose any restrictions on commercial use, and companies can use OpenAI API in their products and services without needing to obtain additional licenses or pay royalties.
- Are there any intellectual property constraints from your client or the owner of some dataset you need to use? List them.
  - N/A
- Can your users use your app to break the law, post copyrighted works on your web app, steal information, etc.?
  - N/A


# Security Issues
- Identify any security concerns related to your software.
  - Data Protection
  - Application Security 
  - Cloud Security 
- Identify sensitive information stored by your software and explain how you plan to protect it.
  - User Profiles
  - User Videos
  - We plan on encrypting all of the users data. This also includes all traffic between the user and the app
- Identify possible attack vectors—ways malicious users could try to exploit your software to gain unauthorized access. This includes root access to your server, access to other users' sensitive information (e.g., via XSS attacks), root access to your database, etc. Explain your protection plan.
  - Cross-Site Scripting (XSS): Attackers inject malicious scripts into the app
    - Protection: Implement a strong Content Security Policy (CSP) to prevent the execution of unauthorized scripts. All input data will be sanitized and validated to block malicious scripts.
  - Man in the Middle (MITM): Data transmitted between users and the app could be intercepted
    - Protection: Enforce HTTPS for all connections to secure communication channels.
  - Database Access: Attackers could try getting access to the user database
    - Protection: Secure coding practices, such as using parameterized queries, and regular security audits and penetration testing will be implemented. A Web Application Firewall (WAF) will protect against SQL injection and other common web vulnerabilities.
  - Server Root Access: Attackers could try to gain access to the cloud servers 
    - Protection: Use Virtual Private Clouds (VPCs) to isolate network environments and restrict server access. Implement least privilege access principles, ensuring that only authorized personnel can access critical resources.
  - App Tampering: Attackers can try to modify the machine learning algorithms and try gaining access to sensitive data
    - Protection: App integrity checks will be implemented to detect and prevent tampering. Regular updates and secure distribution channels will ensure that users are using a legitimate version of the app
