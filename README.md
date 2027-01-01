# AWS Production Example

A production-style AWS architecture with a VPC, public and private subnets across two Availability Zones, EC2 instances behind an Application Load Balancer.

## Architecture

Internet -> Application Load Balancer (HTTP 80) -> Target Group (HTTP 8000) -> EC2 Instance 1 / EC2 Instance 2

- VPC: aws-prod-example (10.0.0.0/16)
- Public Subnet A: 10.0.0.0/20 (us-east-1a)
- Public Subnet B: 10.0.16.0/20 (us-east-1b)
- 2 Private Subnets across us-east-1a and us-east-1b
- Internet Gateway attached to VPC
- Bastion Host in public subnet for SSH access
- EC2-1: 10.0.16.6
- EC2-2: 10.0.8.27
- Application Load Balancer: aws-prod-example (Internet-facing, IPv4)
- Target Group: aws-prod-example (HTTP 8000, Health Check Path: /)

## Application

A simple HTML page served with Python HTTP server on port 8000:

    nohup python3 -m http.server 8000 > app.log 2>&1 &

Verified locally on each EC2 instance:

    curl http://localhost:8000

## Security Groups

- SSH 22 for bastion access
- HTTP 80 from 0.0.0.0/0 for Application Load Balancer
- Custom TCP 8000 from 10.0.0.0/16 (VPC only) for ALB to EC2 traffic

## Testing

Opened the ALB DNS name in browser:

    http://aws-prod-example-1209385568.us-east-1.elb.amazonaws.com

Output: Hello from AWS!

Refreshing the page shows responses from both EC2 instances (10.0.16.6 and 10.0.8.27), confirming load balancing. Both targets show Healthy in the Target Group.

## AWS Services Used

Amazon VPC, Subnets, Internet Gateway, Route Tables, EC2, Security Groups, Application Load Balancer, Target Group

## Key Learning

- Designing VPC with public/private subnets in multiple AZs
- Accessing private instances through a bastion host
- Deploying application on EC2 on port 8000
- Configuring ALB listener 80 forwarding to target group 8000
- Health checks and troubleshooting security group rules

## Screenshots

### VPC Subnets
![VPC Subnets](01-vpc-subnets.jpeg)

### EC2 Instances
![EC2 Instances](02-ec2-instances.png)

### Target Group Healthy
![Target Group Healthy](03-target-group-healthy.png)

### Application Load Balancer Active
![ALB Active](04-alb-active.png)

### Browser Output
![Browser Output](05-browser-output.png)
