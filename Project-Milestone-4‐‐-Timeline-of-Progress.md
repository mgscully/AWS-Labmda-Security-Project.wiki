1. Created wiki pages to document different aspects of milestone 4
2. Added a bucket policy to the s3 bucket storing archived patient data. 
   **currently struggling because I am getting an error that I do not have permission to create IAM roles. 
   **decided that rather than using an S3 bucket, we should use a MYSQL database on our private database server
3. Created a bastion host to allow our specific departments to ssh into the public subnet and from the bastion they can edit the database using SQL. (the database's security group allows traffic from the bastion only on port 3306).  (eventually decided this is 
4. Created a mariadb database attached to the database server  (we had to delete our amazon linux database and create a redhat instance and use mariadb) 

5. Created a database called "patient_records" and in that database created two tables: "medical_data" which stores patient IDS and relevant medical information about the patient like height, weight, allergies, etc.. and "billing_information" which stores patient IDS and information related to their billing. 
<img width="994" alt="create_databases" src="https://github.com/user-attachments/assets/2b133018-92e3-4728-85de-13425fe19232">

6. granted appropriate privileges on the database for each department (medical has all privileges on "medical_data", billing has all privileges on "billing_information", admin has view privileges on "billing_information", records has view privileges on "billing_information" and "mediclal_data", were are saying IT is us-- the root user). 
<img width="836" alt="create_users" src="https://github.com/user-attachments/assets/f73848ef-539f-4008-a0cc-3355734673b0">

<img width="685" alt="show_privileges_work" src="https://github.com/user-attachments/assets/35478682-626d-427e-9042-060c26669c9d">
(image above shows that medical account can only see medical records, not billing records)

7. downloaded cloudwatch onto the bastion instance and started running it 

8. Used the cloudwatch agent configuration wizard to create the following config.json and validated it and began running it as seen below
<img width="1440" alt="Cloudwatch configuration wizard" src="https://github.com/user-attachments/assets/6d2ae3c2-5741-4dd5-9334-8df0fd1d487e">
<img width="783" alt="ValidConfig" src="https://github.com/user-attachments/assets/21149e0a-694d-4c3b-9ab2-ed1075bc5200">

9. Changed IAM permission on our bastion host so that the cloudwatch configuration effectively logs ssh attempt to AWS management console. 
<img width="1102" alt="secure log group" src="https://github.com/user-attachments/assets/1f6e224f-8bd6-4793-964f-4df51cc17377">


10. Created an SNS Topic "AlarmTopicNotification" and subscribed to it with Jake's email
<img width="1437" alt="SNS_subscription" src="https://github.com/user-attachments/assets/ca216904-d6ad-42b8-86b0-c3a336b37ff8">
<img width="967" alt="Screen Shot 2024-08-26 at 5 35 45 PM" src="https://github.com/user-attachments/assets/18d4b705-98d8-4b24-b9ae-6ff367522f40">
