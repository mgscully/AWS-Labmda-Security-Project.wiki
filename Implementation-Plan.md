# Flow Chart
<img width="777" alt="Screen Shot 2024-08-12 at 1 45 47 PM" src="https://github.com/user-attachments/assets/94e823d4-3e16-4952-9ecd-5d872d6de57d">

https://app.diagrams.net/#G1P-vHQw137SZcOcu3pXr8ZSMMizVZ4F0J#%7B%22pageId%22%3A%22rh-fjxZDgzutszICA8K5%22%7D

# System Plan

1. Create a VPC with one public and one private subnet. 
2. Create security groups limiting access to particular ports such as port 22 for SSH access for our IT department.
3. Launch an EC2 instance in the public subnet for the web server and another in the private subnet for the database server, ensuring it is encrypted and has no direct internet access
4. Create S3 Buckets for backup and file storage
5. Enable server side encryption using AWS KMS
6. Create AWS Lambda functions to update security if breaches are detected in the VPC
7. Configure SNS to send alerts triggered by the Lambda functions to the different departments
8. Set up cloudwatch to monitor our different systems
9. Link cloudwatch to our lambda functions
10. Test security by storing real data in our private database and making a mock website for the public instance and seeing the different ways an intruder might try to breach our systems, noting how the Lambda function responds to these
11. Ensure our systems work under regulatory constraints such as HIPAA, and check that alerts work for incident response
