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
We apply encryption both at rest and in transit using AWS Key Management Service (KMS) and TLS/SSL certificates. Role-Based Access Control (RBAC) ensures that only authorized users have access to sensitive data.

### Authentication and Access Control:
We use AWS Cognito to manage user authentication and authorization, allowing us to easily add user sign-up, sign-in, and access control to our web application.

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

We begin by creating a firewall and add rules to block common web exploits, such as SQL Injection and Cross-Site Scripting (XSS).
<img width="901" alt="Screenshot 2024-08-26 at 8 52 15 PM" src="https://github.com/user-attachments/assets/05021510-86e5-4cde-b7e9-5d473dc0c266">
<img width="846" alt="Screenshot 2024-08-26 at 8 57 04 PM" src="https://github.com/user-attachments/assets/9dacb380-4d62-4d64-9a26-285339e7ce07">

### Configure CSP Headers:

We added Content Security Policy (CSP) and other security headers to our web application by modifying the HTTP headers configuration. This helped to prevent XSS attacks by specifying the sources from which content could be loaded and also clickjacking and MIME-sniffing attacks.
<img width="759" alt="Screenshot 2024-08-26 at 9 11 41 PM" src="https://github.com/user-attachments/assets/e1e59a94-a5a5-4755-86a0-19e432873c96">

## Encryption:

### Enable Encryption at Rest:
We edit our S3 bucket policy to only allow authorized users to retrieve items from the bucket.
<img width="1128" alt="Screenshot 2024-08-26 at 9 28 20 PM" src="https://github.com/user-attachments/assets/a431a693-288f-40a6-90d5-763d52d8f503">

We then create a KMS key.
<img width="863" alt="Screenshot 2024-08-26 at 9 51 28 PM" src="https://github.com/user-attachments/assets/28b798aa-b613-4e56-9986-9c8fc971b30b">
<img width="841" alt="Screenshot 2024-08-26 at 9 51 17 PM" src="https://github.com/user-attachments/assets/daa94298-e2ce-4d4f-9baa-becc00748a02">

We also enabled encryption for S3 buckets by enabling server-side encryption with the created KMS key.
<img width="899" alt="Screenshot 2024-08-26 at 9 52 43 PM" src="https://github.com/user-attachments/assets/f187780f-ce6a-4013-9915-7771fa54e5eb">

## Implement TLS/SSL Certificates:

We use DuckDNS to create a domain for our web application instance.
<img width="1306" alt="Screenshot 2024-08-26 at 9 56 23 PM" src="https://github.com/user-attachments/assets/7ee2a361-5303-4a96-823a-b4b73183a5a3">

We then use certbot to create a certificate for that domain and update the ssl configuration for our web server.
<img width="840" alt="Screenshot 2024-08-26 at 10 44 50 PM" src="https://github.com/user-attachments/assets/2676817d-b006-4978-ba7f-3555dbf46707">
<img width="894" alt="Screenshot 2024-08-26 at 10 45 24 PM" src="https://github.com/user-attachments/assets/efda7739-0b26-4555-a4fb-faef45945404">

Finally we import that domain to AWS Certificate Manager (ACM).
<img width="950" alt="Screenshot 2024-08-26 at 10 46 35 PM" src="https://github.com/user-attachments/assets/53f4f20b-b968-4b18-9ebc-f009a9f00970">


### Set up autoscaling

We set up auto-scaling for our EC2 instances by defining scaling policies. For example, we configured the auto-scaling group to add instances when CPU utilization exceeded 70%, ensuring that our application could handle increased traffic during a DDoS attack.

## Implementing Access Control with AWS Cognito
### Create a User Pool in AWS Cognito:

We create a new user pool in AWS Cognito and configure sign-up and sign-in options, and require multi-factor authentication (MFA).
<img width="761" alt="Screenshot 2024-08-26 at 11 22 41 PM" src="https://github.com/user-attachments/assets/94a09d96-89af-4cff-823f-71b8bf1f8fdb">
<img width="438" alt="Screenshot 2024-08-26 at 11 22 54 PM" src="https://github.com/user-attachments/assets/b0fb7a63-d53a-48cf-b7bd-812b598fe6f5">

### Integrate Cognito with web server:
We install AWS SDK, Amazon Cognito Identity SDK, node.js and npm. We then navigate to the Apache document root (/var/www/html). There we create an index.html for a login page.
<img width="743" alt="Screenshot 2024-08-26 at 11 36 33 PM" src="https://github.com/user-attachments/assets/579a8b85-d553-402c-b49b-83665b7156a9">
We also create an app.js to handle authentication.
<img width="749" alt="Screenshot 2024-08-26 at 11 36 06 PM" src="https://github.com/user-attachments/assets/257090f0-6d32-490e-8b1c-f319a1608b2b">

##  Monitoring and Incident Response:

### Enable AWS CloudTrail:
We create a new trail to log all API calls. We configure the trail to store the logs in an encrypted S3 bucket.
<img width="1416" alt="Screenshot 2024-08-27 at 12 15 13 AM" src="https://github.com/user-attachments/assets/f1559e14-64f7-4009-a091-c237f7ccd7c9">
<img width="964" alt="Screenshot 2024-08-27 at 12 18 11 AM" src="https://github.com/user-attachments/assets/f45c30a6-2d1a-49d4-8d8e-3734c793bb56">

### Set Up AWS Config:
We use AWS config to monitor resource configuration. We set recording to be daily to keep costs down. We picked the resources based on what we're using in this project and we picked rules that were most critical to security.
<img width="845" alt="Screenshot 2024-08-27 at 12 28 12 AM" src="https://github.com/user-attachments/assets/bd05ce44-e6a0-46c0-aaa3-76f4875d1573">
<img width="896" alt="Screenshot 2024-08-27 at 12 31 33 AM" src="https://github.com/user-attachments/assets/829a2768-21bc-4d7d-8d88-1b80c76431df">


### Set Up AWS CloudWatch and AWS GuardDuty:
We enabled AWS GuardDuty for real-time threat detection across our AWS environment. GuardDuty was configured to analyze VPC flow logs, DNS logs, and CloudTrail events for suspicious activity.

<img width="1254" alt="Screenshot 2024-08-27 at 12 39 12 AM" src="https://github.com/user-attachments/assets/06969b85-3273-4be9-a6e4-19f3b608a1da">

We then create a CloudWatch Event rule for GuardDuty findings
<img width="643" alt="Screenshot 2024-08-27 at 12 40 55 AM" src="https://github.com/user-attachments/assets/52b0a8e3-4a96-4884-a141-fef7eb22c359">

Using this rule, we trigger lambda response that will isolate an EC2 instance by removing all security groups attached to it to cut off its network access

<img width="827" alt="Screenshot 2024-08-27 at 12 44 55 AM" src="https://github.com/user-attachments/assets/c705be31-460e-4cb2-9ddb-07bc25f5291b">


<img width="1361" alt="Screenshot 2024-08-27 at 12 47 58 AM" src="https://github.com/user-attachments/assets/ff76795a-69e6-4c29-aa92-64d2e703a668">

## Testing
We first test if our solution is able to stop SQL injections and cross site script attacks by manually entering injection scripts.
<img width="1511" alt="Screenshot 2024-08-27 at 1 36 34 AM" src="https://github.com/user-attachments/assets/6fc9885d-a1bb-4218-a1b1-2be679e3fedb">
<img width="1508" alt="Screenshot 2024-08-27 at 3 43 18 AM" src="https://github.com/user-attachments/assets/963c9795-ddcd-4084-b61c-6a03044654bd">
<img width="1511" alt="Screenshot 2024-08-27 at 3 46 17 AM" src="https://github.com/user-attachments/assets/9655c4c3-1047-4a48-90e2-645953c6d1c5">
<img width="1508" alt="Screenshot 2024-08-27 at 3 43 18 AM" src="https://github.com/user-attachments/assets/a6f09a18-9d38-4d26-80cb-c4675ee8de04">
We can see that in both cases, the WAF blocked these attacks. We also check the traffic overview and logs for our WAF and we can see that it is indeed blocking attacks.
<img width="1382" alt="Screenshot 2024-08-27 at 11 03 11 PM" src="https://github.com/user-attachments/assets/d5a3510b-62e8-41f0-8b04-dd44c59082a2">
<img width="1181" alt="Screenshot 2024-08-27 at 11 05 56 PM" src="https://github.com/user-attachments/assets/69c97ad3-c4b4-4e7e-97ce-85abc6092ee2">



We then test our S3 bucket policy. When we try to download an object through AWS CLI configured with authorized credentials, we are able successful. When we try with an unauthorized user, we are denied access.
<img width="788" alt="Screenshot 2024-08-27 at 9 22 10 PM" src="https://github.com/user-attachments/assets/5242f808-7921-4410-970a-a026071ccf32">
![Screenshot 2024-08-27 at 9 38 41 PM](https://github.com/user-attachments/assets/fa8c9845-8fbb-411c-a87b-1df2f49206dc)

Now we test encryption with the KMS key. We upload a file and check its properties. We can see that server side encryption with a KMS key is used.
<img width="1209" alt="Screenshot 2024-08-27 at 9 43 28 PM" src="https://github.com/user-attachments/assets/6ba3daf8-fb34-44a0-9904-80fbdab208e6">
From the previous test with S3 bucket policy, we've verified that an account with access to the KMS key can successfully decrypt the file. Now we test with an account without access and we can see that the decryption fails.
![Screenshot 2024-08-27 at 9 50 11 PM](https://github.com/user-attachments/assets/209f2a8b-8a93-4c0d-8e5d-e771413f47d8)

Afterwards, we test the TLS/SSL certification. We visit the domain and visually check that the connection is secure and the certificate is valid.

<img width="330" alt="Screenshot 2024-08-27 at 9 57 26 PM" src="https://github.com/user-attachments/assets/4b38f059-2b4d-4323-bc97-7244e54e5633">

We also put the domain into Qualy SSL to generate a report.

<img width="1099" alt="Screenshot 2024-08-27 at 9 57 57 PM" src="https://github.com/user-attachments/assets/4231f644-93b9-4151-924a-004641fdf628">

Lastly we use AWS CLI to check that the certificate has been successfully imported into AWS Certificate Manager.
<img width="916" alt="Screenshot 2024-08-27 at 10 03 02 PM" src="https://github.com/user-attachments/assets/67916983-9f0c-47cf-8f3a-64d38af271e9">

We test AWS Cognito by creating a test user and trying to login. When we use incorrect credentials, the login fails and when we use the correct credentials, we are successful.
<img width="1512" alt="Screenshot 2024-08-27 at 10 52 55 PM" src="https://github.com/user-attachments/assets/834f733d-7fb4-4b00-ac0d-2d94f55f59ae">

<img width="1512" alt="Screenshot 2024-08-27 at 11 01 11 PM" src="https://github.com/user-attachments/assets/d6dc79dd-a9dd-4c25-82fc-5c3df8cf1de6">

We check if AWS CloudTrail is indeed logging API calls. We take a look at the CloudTrail event history and the S3 bucket where we store logs and we see that the logging is working.
<img width="1240" alt="Screenshot 2024-08-27 at 11 07 52 PM" src="https://github.com/user-attachments/assets/d135a25c-14ce-40c3-ae09-fb844b49b5f1">

<img width="1168" alt="Screenshot 2024-08-27 at 11 09 27 PM" src="https://github.com/user-attachments/assets/2fd97c74-4989-41e5-b953-d1c9be1daa12">

We check that AWS Config is working by looking at the usage metrics and the S3 bucket where we're recording configuration changes.
<img width="772" alt="Screenshot 2024-08-27 at 11 15 15 PM" src="https://github.com/user-attachments/assets/9d82e79f-c171-4d55-a8d8-754d5417e5af">

<img width="1195" alt="Screenshot 2024-08-27 at 11 15 28 PM" src="https://github.com/user-attachments/assets/f02c1ff8-2a22-41ae-ac12-a3c097622415">

We check if AWS GuardDuty is working by using AWS CLI to generate sample findings and checking the GuardDuty console.
<img width="1496" alt="Screenshot 2024-08-27 at 11 20 08 PM" src="https://github.com/user-attachments/assets/4a6b1b41-da6b-4ff1-8033-c002632b92aa">
We also check the CloudWatch console to see if our CloudWatch event rule for GuardDuty findings is working.
<img width="1268" alt="Screenshot 2024-08-27 at 11 32 00 PM" src="https://github.com/user-attachments/assets/bb9a82de-273c-49a3-a376-de3bad3cceea">

To test our AWS Lambda function, we create a test GuardDuty event and pass it into the function.
<img width="660" alt="Screenshot 2024-08-27 at 11 43 21 PM" src="https://github.com/user-attachments/assets/6bd639dd-c032-4ff2-96bd-de3b4bad0e22">

<img width="1105" alt="Screenshot 2024-08-27 at 11 42 40 PM" src="https://github.com/user-attachments/assets/d0d5f47e-d65f-4a8a-957b-5916c21c7dc4">
