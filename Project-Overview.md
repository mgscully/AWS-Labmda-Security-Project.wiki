The project mimics the network environment of a hospital and implements security functions to alert relevant personnel to brute force attacks. The network environment consists of a VPC with a public and private subnets. The public subnet contains webservers for each department as well as a bastion host to allow ssh access to our private database. The focus of our security feature is the bastion host. Our security feature monitors ssh attempts into the bastion host and sends alerts upon 3 failed attempts from the same place. This feature was implemented as follows:  
- We set up cloudwatch on the bastion host to monitor ssh attempts into the instance
- We created a cloudwatch configuration in json that logs everything in /var/log/secure
- We selected an IAM that allowed us to monitor it in AWS in a log called "secure"
- We created a metric filter that found alerts for invalid ssh attempts
- We created an alarm that triggers when >= 2 logs match the filter within a minute
- We subscribed to an SNS topic that emails Jake when the alarm goes off
- Created a lambda function that triggers stopping the bastion host and sending a slack message to the hospital's administrative slack
- Attached the lambda function to the cloudwatch alarm