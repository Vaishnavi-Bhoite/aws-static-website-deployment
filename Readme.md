# Codomax Internship – Task 1
## Week 1: Deploy a Website Using AWS

### Project Overview

As part of my Codomax internship, I completed the first-week task of deploying a basic web application using Amazon Web Services (AWS).

The objective of this project was to understand basic cloud infrastructure, configure AWS services securely, upload website files to Amazon S3, and deploy the application on an EC2 instance.

I performed the deployment using the AWS Management Console, Ubuntu, AWS CLI, VS Code, and Nginx.

### Technologies and AWS Services Used

- **Amazon EC2:** Launched an Ubuntu virtual server to host the website.
- **Amazon S3:** Stored the HTML and CSS website files.
- **AWS IAM:** Created an IAM Policy and IAM Role to manage permissions securely.
- **Security Groups:** Configured inbound network access for SSH and HTTP.
- **AWS CLI:** Used command-line tools to interact with AWS services.
- **Nginx:** Installed and configured the web server.
- **VS Code:** Created and edited the website files.

### Project Implementation

#### 1. Created Website Files

Developed a basic static website using HTML and CSS.

Files created:
- `index.html`
- `style.css`

Tested the website locally before deploying it to AWS.

#### 2. Configured Amazon S3

- Created an S3 bucket to store website files.
- Uploaded the HTML and CSS files.
- Kept the S3 bucket private.
- Verified the uploaded files.

#### 3. Configured IAM Policy and Role

Created a custom IAM Policy with the required S3 read permissions.

Created an IAM Role for EC2 and attached the policy to it.

Attached the IAM Role to the EC2 instance so that it could access S3 securely without storing AWS access keys on the server.

#### 4. Launched Amazon EC2

- Launched an Ubuntu Server instance.
- Created and downloaded an SSH key pair.
- Configured the instance security group.
- Connected to the server using SSH.

#### 5. Configured Security Groups

Configured the following inbound rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere IPv4 |

These rules allow secure administrative access and public access to the website.

#### 6. Downloaded Files from S3

Used AWS CLI from the EC2 terminal to verify IAM Role access and download website files from the S3 bucket.

Commands used:

```bash
aws sts get-caller-identity

aws s3 ls s3://aws-project-portfolio-bucket/

mkdir -p ~/mywebsite

aws s3 cp s3://aws-project-portfolio-bucket/ ~/mywebsite/ --recursive
```

#### 7. Installed and Configured Nginx

Installed Nginx on the Ubuntu EC2 instance.

```bash
sudo apt update

sudo apt install nginx -y

sudo systemctl start nginx

sudo systemctl enable nginx

sudo systemctl status nginx
```

Copied the website files to the Nginx web directory.

```bash
sudo cp ~/mywebsite/index.html /var/www/html/

sudo cp ~/mywebsite/style.css /var/www/html/
```

#### 8. Accessed the Deployed Website

Accessed the deployed application through the EC2 instance's public IPv4 address using a web browser.

URL format:

```text
http://13.228.70.7/
```

### Project Architecture

The deployment follows this workflow:

1. Website files are created locally using VS Code.
2. HTML and CSS files are uploaded to Amazon S3.
3. EC2 uses an attached IAM Role to access S3.
4. AWS CLI downloads the website files onto the Ubuntu instance.
5. Nginx serves the website over HTTP.
6. Users access the website using the EC2 public IPv4 address.

### Security Practices Implemented

- Used an IAM Role for EC2 instead of storing AWS access keys on the server.
- Applied restricted S3 read permissions.
- Kept the S3 bucket private.
- Restricted SSH access to my IP address.
- Allowed HTTP traffic for website accessibility.
- Avoided uploading private keys, passwords, and AWS credentials to GitHub.

### Basic Cost Management

- Selected a small EC2 instance according to project requirements.
- Monitored AWS resource usage and billing.
- Avoided keeping unnecessary resources running.
- Planned to terminate unused EC2 instances and remove unnecessary storage resources after completing the project.

**Note:** Actual AWS charges depend on the selected region, instance type, storage, public IPv4 usage, and other resources.

### Learning Outcomes

Through this task, I gained practical experience with:

- Launching and managing EC2 instances.
- Creating and managing S3 buckets.
- Understanding IAM Users, Policies, and Roles.
- Implementing secure access between EC2 and S3.
- Configuring AWS Security Groups.
- Connecting to Ubuntu using SSH.
- Using AWS CLI for cloud operations.
- Deploying a static website using Nginx.
- Understanding basic AWS cost management and security practices.

### Repository Structure

```text
aws-basic-web-deployment/
│
├── website/
│   ├── index.html
│   └── style.css
│
├── screenshots/
│   ├── ec2-instance.png
│   ├── s3-bucket.png
│   ├── iam-role.png
│   ├── security-group.png
│   └── deployed-website.png
│
├── documentation/
│
├── .gitignore
└── README.md
```

### Project Screenshots

Screenshots of the AWS configuration, S3 files, IAM Role, EC2 instance, and deployed website are included in the `screenshots` folder.

### Internship Information

**Organization:** Codomax  
**Task:** Task 1 – Week 1  
**Project:** Deploy a Website Using AWS  
**Status:** Completed

---

### Acknowledgement

This project was completed as part of the Codomax internship practical assignment. It helped me understand the fundamentals of AWS cloud infrastructure and gain hands-on experience deploying a web application on the cloud.

**Thank you for reviewing my project!**
