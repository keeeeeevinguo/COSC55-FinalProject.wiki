# Task 1: Deploy a functional Cloud environment for your example organization
## Step 1: Create the VPC
<img width="1325" alt="Screenshot 2024-08-21 at 11 44 13 PM" src="https://github.com/user-attachments/assets/c568de9f-ddb9-46c2-bf1c-4825359b6829">

## Step 2: Create Internet Gateway
<img width="1233" alt="Screenshot 2024-08-21 at 11 44 35 PM" src="https://github.com/user-attachments/assets/57d08821-6979-4113-89ef-ef97561070d3">

## Step 3: Update the route table for the public subnet to route 0.0.0.0/0 traffic through the Internet Gateway.
<img width="1468" alt="Screenshot 2024-08-21 at 11 45 23 PM" src="https://github.com/user-attachments/assets/f2ad29dc-ebb5-4216-a60d-1f1810da8fb2">

## Step 4: Launch EC2 Instance in public subnet for web server
<img width="1266" alt="Screenshot 2024-08-21 at 11 50 19 PM" src="https://github.com/user-attachments/assets/79f508e4-3d3e-403b-bd42-acd84b8ec1f5">

## Step 5: Launch EC2 Instance in private subnet for database server
<img width="1214" alt="Screenshot 2024-08-21 at 11 51 24 PM" src="https://github.com/user-attachments/assets/185d0e9b-a249-4037-8d94-135e937d15e8">

## Step 6: Launch EC2 Instance in private subnet for internal services
<img width="1189" alt="Screenshot 2024-08-21 at 11 52 22 PM" src="https://github.com/user-attachments/assets/1da3d357-b204-4ede-9797-846a37c4f71e">

## Step 7: Edit security rules for web server instance
<img width="1445" alt="Screenshot 2024-08-21 at 11 55 43 PM" src="https://github.com/user-attachments/assets/61ecb011-bd41-468a-a669-9640b9cb817b">
<img width="1194" alt="Screenshot 2024-08-21 at 11 56 03 PM" src="https://github.com/user-attachments/assets/a34348ba-62f5-4254-858b-f0778def3e13">

## Step 8: Edit security rules for database instance
<img width="1446" alt="Screenshot 2024-08-21 at 11 59 42 PM" src="https://github.com/user-attachments/assets/7934ea2c-d969-4624-86ab-b25ac99a81d5">
<img width="1162" alt="Screenshot 2024-08-22 at 12 00 00 AM" src="https://github.com/user-attachments/assets/1746ea78-5a67-4ba1-b0a0-2dbb4535e51c">

## Step 9: Edit security rules for internal services instance
<img width="1437" alt="Screenshot 2024-08-22 at 12 02 16 AM" src="https://github.com/user-attachments/assets/99b524ff-5055-4cb6-85d2-3a65ec5d8449">
<img width="1156" alt="Screenshot 2024-08-22 at 12 02 26 AM" src="https://github.com/user-attachments/assets/e6c8fe8d-cc07-4a63-a3d3-3a606908f6a1">

## Step 10: Create S3 bucket for application data
<img width="1348" alt="Screenshot 2024-08-22 at 12 06 55 AM" src="https://github.com/user-attachments/assets/379d0596-dc1b-4784-b914-157bd2676a5a">

# Task 2: Test the Functionality of your Test Environment

## Step 1: SSH into Public EC2 instance
<img width="818" alt="Screenshot 2024-08-22 at 4 54 35 PM" src="https://github.com/user-attachments/assets/1d39454a-bd56-45cf-bcfd-615d22b48299">

## Step 2: Install httpd
<img width="821" alt="Screenshot 2024-08-22 at 4 55 06 PM" src="https://github.com/user-attachments/assets/d9c4a78f-e3ec-4db7-b413-8b159f4ca2d5">

## Step 3: Check to see if Server is up and running
<img width="1512" alt="Screenshot 2024-08-22 at 4 55 16 PM" src="https://github.com/user-attachments/assets/526e338c-a7e3-4dda-8854-831ff0875d13">

## Step 4: SSH into private EC2
<img width="832" alt="Screenshot 2024-08-22 at 5 02 45 PM" src="https://github.com/user-attachments/assets/95ffc3b1-a8a9-4688-b094-23d3481ce461">

## Step 5: 
<img width="978" alt="Screenshot 2024-08-22 at 5 23 04 PM" src="https://github.com/user-attachments/assets/d874d8ca-0384-447b-848d-a24ee8844e64">
