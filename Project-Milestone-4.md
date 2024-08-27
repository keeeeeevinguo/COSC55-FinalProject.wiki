## Disclaimer
We had to change some of the services used and functionalities implemented based on what we were able to access through our AWS dashboard.

## Security Issues Addressed

In today's digital ecosystem, web applications are increasingly vulnerable to a variety of cyber threats that can compromise data integrity, confidentiality, and availability. The key security issues that this cloud security solution aims to address are:

### Common Web Application Exploits: 

Web applications are susceptible to exploits such as SQL Injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF). These vulnerabilities can be exploited to gain unauthorized access, steal data, or manipulate application behavior.

### Unauthorized Access: 
The protection of sensitive data and resources from unauthorized access is paramount. Weak access controls can lead to data breaches and unauthorized modifications.

### DDoS Attacks: 
Distributed Denial of Service (DDoS) attacks can overwhelm a web application's resources, rendering it unavailable to legitimate users and causing significant disruptions.

## Overview of the Security Solution
In our cloud security solution, we implement a multi-layered defense strategy, known as defense-in-depth, to address the security issues we've identified. We leverage cloud-native security tools and best practices to ensure robust protection, including:

### Network Security: 
We create a Virtual Private Cloud (VPC) with subnets segregated by security tiers. We configure security groups and network ACLs to control traffic flow and restrict access to critical resources.

### Application Security: 
We deploy a Web Application Firewall (WAF) to filter and monitor HTTP traffic, blocking malicious requests before they reach the application. Additionally, we incorporate secure coding practices and regularly patch software to further strengthen our defenses.

### Data Security: 
We apply encryption both at rest and in transit using AWS Key Management Service (KMS) and TLS/SSL certificates. Role-Based Access Control (RBAC) ensures that only authorized users have access to sensitive data.

### DDoS Protection: 
We implement AWS Shield Advanced to protect against large-scale DDoS attacks, coupled with auto-scaling policies to manage traffic surges.

### Security Monitoring and Incident Response: 
We conduct continuous monitoring using AWS CloudWatch and GuardDuty, with automated alerts and Lambda functions for incident response. We centralize and secure logs for audit purposes.

## Implementation Process Documentation
Timeline and Journal:

### Day 1: 
We set up the Virtual Private Cloud (VPC) and subnets, carefully configuring security groups and network ACLs to manage traffic effectively. During this process, we learned the importance of meticulous planning in subnet segmentation to avoid future reconfigurations.

### Day 2: 
We deployed the Web Application Firewall (WAF) and configured rules to block common web application exploits. We also implemented Content Security Policy (CSP) headers on the application. A key takeaway here was the necessity of regular rule updates to adapt to evolving threats.

### Day 3: 
We enabled encryption for databases and storage using AWS KMS and configured TLS/SSL certificates for secure communication. We discovered that careful management of encryption keys is critical to maintaining both security and operational efficiency.

### Day 4: 
We integrated AWS Shield Advanced for DDoS protection and set up auto-scaling policies. We realized the value of fine-tuning auto-scaling settings to ensure that our resources scale efficiently during traffic surges without unnecessary costs.

### Day 5: 
We configured AWS CloudWatch and GuardDuty for continuous monitoring, developing Lambda functions for automated incident response and centralized logging with CloudWatch Logs. A lesson learned here was the importance of customizing alerts to reduce noise and ensure focus on critical incidents.

### Day 6: 
We conducted thorough testing of the security solution, including simulated attacks to validate the effectiveness of WAF rules, encryption, and DDoS protection. This testing phase highlighted the need for regular and comprehensive testing to ensure ongoing security efficacy.

### Day 7: 
We documented the entire process, captured screenshots of the implementation, and reflected on lessons learned. This review emphasized the importance of thorough documentation, both for future reference and for sharing insights with the broader team.
