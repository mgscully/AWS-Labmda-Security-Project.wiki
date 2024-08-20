## Task 1:
1. Created a VPC called "Hospital-VPC"  
   ![VPC Screenshot](https://github.com/user-attachments/assets/370dbd6e-8741-459c-9fc2-86035332581b)  
2. Created a public subnet and a private subnet of the VPC  
   ![Subnet Screenshot](https://github.com/user-attachments/assets/4814a528-d06e-4329-8bed-b6f6b6773676)  
3. Created two security groups  
   - First was a public security group that allows HTTP and HTTPS on ports 80 and 443 and SSH access to the IT department of the hospital  
   - Second was a private security group that allows SSH access to the IT department and MYSQL access to the public security group  
   ![Security Groups Screenshot 1](https://github.com/user-attachments/assets/c27a40f7-e83a-4367-9783-ed9a06c8c929)  
   ![Security Groups Screenshot 2](https://github.com/user-attachments/assets/aa578a80-f0e5-40b3-9c16-b56456e26840)  
4. Created a key PEM for the hospital  
   ![Key PEM Screenshot](https://github.com/user-attachments/assets/f1e0c20e-a39c-48f0-9eb4-0d75d7b4981d)  
5. Created an instance for the web server on the public subnet with the public security group. We created an instance for each department in the hospital  
   ![Web Server Screenshot](https://github.com/user-attachments/assets/573478e6-2d6e-4a0b-8819-6f8022aa9c9f)  
6. Created an instance for the database on the private subnet with the private security group  
   ![Database Screenshot](https://github.com/user-attachments/assets/7dd0bcf2-40be-49da-8d16-4e34ebbbea1b)  
7. Created a simple website for the web server (for testing)  
   ![Website Screenshot](https://github.com/user-attachments/assets/3fa5d439-2fdf-490b-be96-9e663688ed94)  
8. Created an S3 bucket to store patient data  
   ![S3 Bucket Screenshot](https://github.com/user-attachments/assets/ba1d5a67-3c4a-49a5-9812-a8fffd64d842)  
9. Added a rule to the bucket to archive medical data into Glacier after 1 year

## Task 2:
- **Test 1:** Shows that you can SSH into the private subnet only from the public subnet (webserver)  
  ![SSH Test Screenshot](https://github.com/user-attachments/assets/ca377922-9ac7-4868-8568-03a555b3b03a)  
- **Test 2:** Accessed the website successfully associated with our main webserver  
  ![Website Access Screenshot](https://github.com/user-attachments/assets/3fa5d439-2fdf-490b-be96-9e663688ed94)  
- **Test 3:** Verified that all the public web servers can communicate with each other (attached screenshot shows medical pinging billing)  
  ![Ping Test Screenshot](https://github.com/user-attachments/assets/b2827e1b-8ba6-4fe7-9293-e884d9332bf7)  
- **Test 4:** Successfully uploaded a folder of patient data to our S3 bucket  
  ![S3 Upload Screenshot](https://github.com/user-attachments/assets/951c5084-89c1-45cd-b694-a3fc41990859)



 
