#   Creating AWS Resources With Function And Arrays
  


## Readme URL Below: 

https://github.com/Agbedeyisegun/3mtt-project/blob/main/darey.io/mini-project-configuring-auto-scaling-with-alb-using-launch-template/README.md



AWS Auto Scaling Infrastructure - 3MTT Project
Comprehensive Documentation with Detailed Explanations

Project Overview
This project demonstrates a complete AWS auto-scaling implementation with:

Multi-AZ deployment for high availability

Load-balanced traffic distribution

Health monitoring and automatic recovery

Dynamic scaling based on CPU utilization

Detailed Screenshot Documentation

1. Infrastructure Setup

1.1 Launch Template Configuration
![Launch Template Configuration](img/step1-launch-template-creation-successfully-named-3mtt-lt.jpg)
*Shows the successful creation of launch template "3mtt-lt" with:

Pre-installed Nginx web server

t3.micro instance type configuration

Associated security groups and key pair

User data script for automated setup*



1.2 Target Group Creation

![Target Group Creation](img/step2-tg-creation-successfully-named-3mtt-tg.jpg)
*Documents the target group "3mtt-tg" configuration:

HTTPS listener on port 80

Health check interval set to 30 seconds

Anomaly detection enabled

Protocol version: HTTP1*



1.3 Target Group Creation

![Load balancer Creation](img\step3-lb-creation-successfully-named-3mtt-lb.jpg)
*Documents the Load Balancer "3mtt-lb" configuration:

HTTPS listener on port 80

Health check interval set to 30 seconds

Anomaly detection enabled

Protocol version: HTTP1*



1.4 Auto Scaling Group Details

![Auto Scaling Group Details](img/step5-asg-details-creation-successfully.jpg)

*Displays the Auto Scaling Group "3mtt-asg" settings:

Deployment across 3 availability zones (us-east-2a, 2b, 2c)

Instance type requirements (t3.micro)

Network configuration with subnet IDs

Balanced AZ distribution strategy*



2. Security Implementation And Scaling Configuration

2.1 Load Balancer Security Group
![Load Balancer Security Group](img/step7-sg-for-lb-created-successfully.jpg)

*Shows the public-facing security group configuration:

Inbound rule allowing HTTP traffic from any IP (0.0.0.0/0)

Associated with VPC vpc-098427154eb4c1873

Description clearly indicating LB purpose*



2.2 Internal Security Group

![Internal Security Group](img/step8-sg-for-lb-to-tg-created-successfully.jpg)

*Details the internal security group for LB-to-instance communication:

Restricted inbound HTTP access only from LB security group

Explicit port 80 allowance

Proper naming convention for identification*



2.3 Scaling Policy Setup
![Scaling Policy Setup](img/step9-asg-scaling-config-created.jpg)

*Details the auto-scaling rules:

Target tracking policy type

60% CPU utilization target

100-second instance warmup

Scale-out only option visible*

Key Achievements Demonstrated
Automated Deployment: Verified through launch template and ASG screenshots

High Availability: Proven by multi-AZ instance distribution

Self-Healing: Shown through health check monitoring

Performance Optimization: Demonstrated by scaling policy configuration

Security Compliance: Illustrated through security group setups.




3. Instance Deployment

3.1 First Instance Launch
![First Instance Launch](img/step11-1-instance-created-successfully-by-asg.jpg)
*Confirms successful deployment of first instance:

Instance ID: i-00766aeb6acc2dc45

Running state verification

Network interface details with private IP

Associated with correct subnet and VPC*



3.2 Multi-AZ Instance Distribution
![Multi-AZ Instance Distribution](img/step14-asg-3-instance-created-3-az.jpg)

*Demonstrates proper AZ distribution:

3 instances running in separate AZs

Public IP assignments visible

Instance state monitoring

Status check information*



3.3 ASG Instance Management
![ASG Instance Management](img/step17-asg-3-instance-created-3-az-running.jpg)

*Shows the Auto Scaling Group instance management console:

List of all managed instances

AZ distribution visualization

Instance health status

Lifecycle state tracking*

4. Health Monitoring & Testing



4.1 Initial Health Check Status

![2 Instance created](img\step13a-asg-2-instance-created.jpg)

creation of 2 ec2 instance after stress tested with cpu.


4.2 Initial Health Check Status
![Initial Health Check Status](img/step13b-tg-created-2.jpg)

*Documents troubleshooting phase:

One healthy and one unhealthy target

Health status details visible

AZ distribution shown

Helps demonstrate debugging process*


4.1 Stress installation Execution
![Stress Instalation](img\step12a-installation-stress-test-created-successfully.jpg)

with the cmd "sudo apt install stress -y" to stress test the auto scaling group configured.




4.2 Stress Test Execution
![Stress Test Execution](img/step12b-stress-test-created.jpg)

*Shows system under load:

Kernel version mismatch warning

Active system processes

CPU utilization metrics

Service restart commands*



4.3 Healthy Target Group

![Healthy Target Group](img/step16-tg-created-3-healthy-tg.jpg)
*Final healthy state achievement:

All 3 targets showing "Healthy" status

Proper AZ distribution in (us-east-2a, us-east-2b, us-east-2c)

No overrides configured

Last health check timestamps*



5. Instance Verification



5.1 Instance 1 Response
![Instance 1 Response](img/step18-instance-with-ip1.jpg)

*Confirms application accessibility:

Web server responding with private IP

Proper HTTP response format

Verification of ip-172-31-11-216*



5.2 Instance 2 Response
![Instance 2 Response](img/step19-instance-with-ip2.jpg)

*Second instance verification:

Consistent response format

ip-172-31-20-17 confirmation

Demonstrates load balancing*



5.3 Instance 3 Response
![Instance 3 Response](img/step20-instance-with-ip3.jpg)

*Final instance confirmation:

ip-172-31-36-120 response

Completion of multi-instance verification

Shows identical application deployment*



Each screenshot provides documented evidence of successful configuration and verification steps confirming perfect senerios for auto scaling group, target group, load balancer and launch template in aws.
