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

## Step 11: Edit application data bucket policy
<img width="1409" alt="Screenshot 2024-08-22 at 12 12 49 AM" src="https://github.com/user-attachments/assets/6d70c836-d7e5-41b6-8a38-60aa8d42fb57">

## Step 12: Create S3 bucket for backups
<img width="1381" alt="Screenshot 2024-08-22 at 12 14 38 AM" src="https://github.com/user-attachments/assets/0dae4299-6b8d-418b-992a-d57aee97d38b">

## Step 12: Enable versioning and lifecycle policies
<img width="1350" alt="Screenshot 2024-08-22 at 12 14 23 AM" src="https://github.com/user-attachments/assets/ee5567eb-2841-47bd-adb9-5902ee08e6ef">
<img width="1424" alt="Screenshot 2024-08-22 at 12 17 23 AM" src="https://github.com/user-attachments/assets/ecd916cb-7da7-4950-bfbe-58a405494084">

## Step 13: Create WAF
<img width="852" alt="Screenshot 2024-08-22 at 12 24 12 AM" src="https://github.com/user-attachments/assets/230b8291-faba-4681-8e9d-da8e7ba659f8">
<img width="932" alt="Screenshot 2024-08-22 at 12 27 16 AM" src="https://github.com/user-attachments/assets/072c3f03-bea0-4acf-b329-cfc8a308c4f4">

## Step 14: Create Cloudwatch alarms
<img width="1307" alt="Screenshot 2024-08-22 at 12 47 58 AM" src="https://github.com/user-attachments/assets/02ce8e58-5d20-43d1-aece-565d0b8cf1ad">

## Step 15: Enable GuardDuty
<img width="1477" alt="Screenshot 2024-08-22 at 12 49 56 AM" src="https://github.com/user-attachments/assets/a8234d88-8e73-402a-a45e-01f28f89def8">

## Step 16: Enable CloudTrail
<img width="1435" alt="Screenshot 2024-08-22 at 12 51 18 AM" src="https://github.com/user-attachments/assets/32949763-079f-456a-9d03-12d8d789bc18">

## Step 17: Configure AWS Config
<img width="1496" alt="Screenshot 2024-08-22 at 12 52 47 AM" src="https://github.com/user-attachments/assets/cc7f682d-73d5-4914-b13b-4de8d4c88180">

## Step 18: Deploy AWS Lambda
<img width="1399" alt="Screenshot 2024-08-22 at 1 00 03 AM" src="https://github.com/user-attachments/assets/1eed4608-6005-4534-a4f6-3771f97da328">

