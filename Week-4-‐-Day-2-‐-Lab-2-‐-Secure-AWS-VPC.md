# Task 1

Log in to your AWS account and navigate to the VPC Dashboard from the AWS Management Console.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%201.png)

# Task 2

Create a VPC my-vpc-01 in the VPC Dashboard using the following IPv4 CIDR block 10.0.0.0/16.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%202.png)

# Task 3

In the VPC Dashboard, selectr Subnets and setup the following two subnets within your newly created VPC:
* Subnet 1: my-subnet-01 with CIDR block 10.0.1.0/24
* Subnet 2: my-subnet-02 with CIDR block 10.0.2.0/24

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%203.png)

# Task 4

Go back to the VPC Dashboard or via the left menu, select Network ACLs to create a new network ACL named my-acl-01.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%204.png)

# Task 5

Configure the new network ACL in your VPC to allow only SSH and HTTPS traffic from any source.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%205.png)

# Task 6

Create an S3 bucket name3d <your-full-name>-my-vpc-01-logs, that will be used for storing VPC Flow Logs.

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%206.png)

# Task 7

Go back to the VPC Dashboard and set up VPC Flow Logs named my-flow-log-01 to monitor network traffic for VPC my-vpc-01 and store the logs in the S3 bucket that was created in the previous step. After configuring, verify if the AWSLogs/ path has been created in the S3 bucket.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Secure%20AWS%20VPC/Task%207.png)