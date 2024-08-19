## Task 1: 
1. Created a VPC called "Hospital-VPC" 
<img width="629" alt="Screen Shot 2024-08-19 at 12 33 59 PM" src="https://github.com/user-attachments/assets/370dbd6e-8741-459c-9fc2-86035332581b">
2. Created a public subnet and a private subnet of the VPC 
3. Created two security groups 
   - First was a public security group that allows HTTP and HTTPS on ports 80 and 443 and ssh access to the IT department of the hospital 
   - Second was a private security group that allows ssh access to the IT department and MYSQL access to the public security group 
4. Created a key pem for the hospital 
5. Created an instance for the web server on the public subnet with the public security group 
6. Created an instance for the database on the private subnet with the private security group 
7. Created a simple website for the web server 
 
