# Two-Tier Web Application Deployment
## What It Does  
This project demonstrates a **two-tier architecture** where a web server (Apache + PHP hosting WordPress) connects securely to a backend database (Amazon RDS MySQL).  
It shows my ability to design, configure, and deploy **scalable cloud infrastructure** using AWS services.  
## Introduction  
Cloud applications often need to separate the **presentation layer (frontend)** from the **data layer (backend)** for better scalability and security.  
In this project, I:  
- Launched an **EC2 instance** to host WordPress with Apache + PHP.  
- Configured an **RDS MySQL instance** for the database.  
- Connected both tiers securely using **VPC security groups**.  
- Applied **permissions, ownership, and wp-config.php** to link the application to the database.  
## Architecture Diagram  
<img width="1137" height="1029" alt="two-tier drawio" src="https://github.com/user-attachments/assets/b2f43815-35be-45d1-8455-6703c9a79c38" />
<img width="1366" height="768" alt="2025-09-16" src="https://github.com/user-attachments/assets/142d78bb-d97d-46d9-9a68-8e7552fb0181" />
<img width="1366" height="768" alt="2025-09-16 (1)" src="https://github.com/user-attachments/assets/5ea3c97b-b368-44be-9792-0dde8a63c602" />
<img width="1366" height="768" alt="2025-09-16 (2)" src="https://github.com/user-attachments/assets/c03aa814-4f39-4178-bc0d-bbd2566309d7" />
<img width="1366" height="768" alt="2025-09-16 (4)" src="https://github.com/user-attachments/assets/7e9d2858-ea31-4c5e-ba48-f1990f725a60" />
<img width="1366" height="768" alt="2025-09-16 (5)" src="https://github.com/user-attachments/assets/6eb30a4c-e72f-487b-a263-2e0c986747c7" />

## User Instructions  
1. Visit the application in your browser using the public IP or domain of the EC2 instance  
2. Complete the WordPress setup.  
3. Start creating and publishing blog posts!  

## My Deployment Steps  
- Updated and installed dependencies (`yum update`, `httpd`, `php`).  
- Downloaded and configured **WordPress**.  
- Set up **wp-config.php** with database endpoint, username, and password.  
- Adjusted **file permissions** and ownership.  
- Linked **EC2 to RDS** through security groups.  
- Verified connection by visiting the public IP in the browser.  

## Contributors’ Expectations  
If you want to extend this project, you can:  
- Add **SSL for HTTPS.  
- Integrate **Elastic Load Balancer** for high availability.  
- Use **Auto Scaling Group** for fault tolerance.  
- Add **CloudWatch monitoring** for logs and alarms.  

## Known Issues  
- SSL is not yet configured (currently HTTP only).  
- Needs a domain name for professional hosting.  

## Hire Me  
I have hands-on experience in AWS (EC2, RDS, VPC, Security Groups, Apache, PHP).  
I enjoy learning by building real-world projects. 

## Connect with me here:   
- LinkedIn: [www.linkedin.com/in/maryam-suara-31191b293]  
- X (Twitter): [https://x.com/Maryamsuara]  


