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
