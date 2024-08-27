## Disclaimer
We had to change some of the services used and functionalities implemented based on what we were able to access through our AWS dashboard. For example, AWS Shield Advanced requires a subscription, but AWS Shield is implemented automatically and AWS Educate accounts are unable to create IAM roles or users.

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
We deploy a Web Application Firewall (WAF) to filter and monitor HTTP traffic, blocking malicious requests before they reach the application. Additionally, we implement Content Security Policy (CSP) headers within the application to protect against Cross-Site Scripting (XSS) attacks.

### Data Security: 
We apply encryption both at rest and in transit using AWS Key Management Service (KMS) and TLS/SSL certificates. Role-Based Access Control (RBAC) ensures that only authorized users have access to sensitive data and is enforced using AWS Identity and Access Management (IAM) to grant permissions based on the principle of least privilege.

### Authentication and Access Control:
We use AWS Cognito to manage user authentication and authorization, allowing us to easily add user sign-up, sign-in, and access control to our web application. We implement IAM Roles and Policies to control access to AWS resources, ensuring that each role has the necessary permissions without exposing unnecessary access.

### DDoS Protection: 
We implement AWS Shield to protect against large-scale DDoS attacks, coupled with auto-scaling policies to manage traffic surges.

### Security Monitoring and Incident Response: 
We conduct continuous monitoring using AWS CloudWatch and GuardDuty, with automated alerts and Lambda functions for incident response. Additionally, we set up AWS CloudTrail to capture and log all API calls and activities within our AWS account and monitor and record configurations of our AWS resources using AWS Config. We centralize and secure logs for audit purposes.

## Timeline and Journal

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

## Implementation Details
### Web Application Firewall (WAF):

Deploy the WAF:

In the AWS Console, we navigated to the WAF & Shield service and created a new Web ACL.
We added rules to block common web exploits, such as SQL Injection and Cross-Site Scripting (XSS).
Configure CSP Headers:

We added Content Security Policy (CSP) headers to our web application by modifying the HTTP headers configuration. This helped to prevent XSS attacks by specifying the sources from which content could be loaded.
Encryption:

### Enable Encryption at Rest:

For RDS databases, we enabled encryption using AWS KMS during the database creation process by selecting a KMS key from the encryption options.
We also enabled encryption for S3 buckets by navigating to the S3 console, selecting the bucket, and enabling server-side encryption with the same KMS key.
Implement TLS/SSL Certificates:

We used AWS Certificate Manager (ACM) to request and provision a TLS/SSL certificate.
After verification, we attached the certificate to our application load balancer or web server to ensure secure communication between the client and server.
DDoS Protection:

### Activate AWS Shield Advanced:

We enabled AWS Shield Advanced through the WAF & Shield dashboard.
We associated it with our application load balancer and configured additional protections like anomaly detection and attack notifications.
Configure Auto-Scaling:

We set up auto-scaling for our EC2 instances by defining scaling policies. For example, we configured the auto-scaling group to add instances when CPU utilization exceeded 70%, ensuring that our application could handle increased traffic during a DDoS attack.
Monitoring and Incident Response:

### Set Up AWS CloudWatch:

We configured CloudWatch to monitor key metrics like CPU utilization, network traffic, and error rates. We set alarms to trigger when these metrics exceeded predefined thresholds.
Enable GuardDuty:

We enabled AWS GuardDuty for real-time threat detection across our AWS environment. GuardDuty was configured to analyze VPC flow logs, DNS logs, and CloudTrail events for suspicious activity.
Develop AWS Lambda Functions:

We wrote Lambda functions to automate incident responses. For example, one Lambda function would automatically quarantine a compromised EC2 instance by changing its security group, while another would send notifications to our team via SNS.
Centralize Logging:

We configured CloudWatch Logs to collect and store logs from our applications, network devices, and AWS services.
We set retention policies for the logs and ensured they were encrypted and stored securely for audit and forensic purposes.
