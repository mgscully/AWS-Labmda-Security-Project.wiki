## Task 1: 
1. Created a VPC called "Hospital-VPC" 
<img width="629" alt="Screen Shot 2024-08-19 at 12 33 59 PM" src="https://github.com/user-attachments/assets/370dbd6e-8741-459c-9fc2-86035332581b"> '\n'
2. Created a public subnet and a private subnet of the VPC 
<img width="637" alt="Screen Shot 2024-08-19 at 12 34 46 PM" src="https://github.com/user-attachments/assets/4814a528-d06e-4329-8bed-b6f6b6773676">\n
3. Created two security groups\n
   -First was a public security group that allows HTTP and HTTPS on ports 80 and 443 and ssh access to the IT department of the hospital\
   -Second was a private security group that allows ssh access to the IT department and MYSQL access to the public security group\
<img width="618" alt="Screen Shot 2024-08-19 at 12 35 13 PM" src="https://github.com/user-attachments/assets/c27a40f7-e83a-4367-9783-ed9a06c8c929">\
<img width="631" alt="Screen Shot 2024-08-19 at 12 35 32 PM" src="https://github.com/user-attachments/assets/aa578a80-f0e5-40b3-9c16-b56456e26840">\
4. Created a key pem for the hospital\
<img width="529" alt="Screen Shot 2024-08-19 at 12 36 09 PM" src="https://github.com/user-attachments/assets/f1e0c20e-a39c-48f0-9eb4-0d75d7b4981d">\
5. Created an instance for the web server on the public subnet with the public security group. We created an instance for each department in the hospital\
<img width="612" alt="Screen Shot 2024-08-19 at 12 36 54 PM" src="https://github.com/user-attachments/assets/573478e6-2d6e-4a0b-8819-6f8022aa9c9f">\
6. Created an instance for the database on the private subnet with the private security group\
<img width="597" alt="Screen Shot 2024-08-19 at 12 37 21 PM" src="https://github.com/user-attachments/assets/7dd0bcf2-40be-49da-8d16-4e34ebbbea1b">\
7. Created a simple website for the web server (for testing)\
<img width="880" alt="Screen Shot 2024-08-19 at 12 38 22 PM" src="https://github.com/user-attachments/assets/3fa5d439-2fdf-490b-be96-9e663688ed94">\
8.Created an S3 bucket to store patient data\
<img width="1286" alt="Screen Shot 2024-08-19 at 12 49 06 PM" src="https://github.com/user-attachments/assets/ba1d5a67-3c4a-49a5-9812-a8fffd64d842">\
9. Added a rule to the bucket to archive medical data into glacier after 1 year/

## Task 2 
Test 1: shows that you can ssh into the private subnet only from the public subnet (webserver)/
<img width="1001" alt="Screen Shot 2024-08-19 at 12 55 24 PM" src="https://github.com/user-attachments/assets/ca377922-9ac7-4868-8568-03a555b3b03a">/
Test 2: accessed the website successfully associated with our main webserver/ 
<img width="880" alt="Screen Shot 2024-08-19 at 12 38 22 PM" src="https://github.com/user-attachments/assets/3fa5d439-2fdf-490b-be96-9e663688ed94">\
Test 3: Verified that all the public web servers can communicate with each other (attached screenshot shows medical pinging billing)\
<img width="1150" alt="Screen Shot 2024-08-19 at 1 04 28 PM" src="https://github.com/user-attachments/assets/b2827e1b-8ba6-4fe7-9293-e884d9332bf7">
Test 4: successfully uploaded a folder of patient data to our S3 bucket/
<img width="1109" alt="Screen Shot 2024-08-19 at 9 51 16 PM" src="https://github.com/user-attachments/assets/951c5084-89c1-45cd-b694-a3fc41990859">



 
