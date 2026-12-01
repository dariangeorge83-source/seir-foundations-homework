
# Lesson 4 Notes - VPC Networking

**Student:** Darian George  
**Lab Date:** November 30, 2026  
**Region:** us-east-1  

## How I Put Each EC2 in a Different Public Subnet

I created a custom VPC named seir-lab7-vpc with the CIDR block 10.183.0.0/16. I configured three public subnets across three Availability Zones and associated them with a public route table connected to an Internet Gateway.

When launching each EC2 instance, I manually selected my custom VPC and the appropriate subnet under Network Settings. Instance A was placed in 10.183.1.0/24, Instance B in 10.183.2.0/24, and Instance C in 10.183.3.0/24.

I enabled auto-assign public IPv4 addresses for all three instances and enabled DNS hostnames and DNS resolution within the VPC. I created one security group that allowed inbound HTTP traffic on port 80 from My IP. I used the class EC2 user data script to configure the web server on each instance.

I verified that each web page displayed a different private IP address and Availability Zone while all three instances shared the same VPC ID.

## Troubleshooting

- Auto-assign public IP was initially disabled. I enabled it before launching the instances.
- Chrome automatically hid the HTTP prefix in some screenshots, even though the pages were accessed using HTTP.
- During private subnet creation, I initially selected the class VPC with the 10.20.0.0/16 CIDR. I corrected this by selecting my personalized VPC before creating the subnets.

## BAM 7.4 - Private Subnet Configuration

After completing the EC2 lab, I created six additional private subnets across the same three Availability Zones.

I renamed the existing main route table seir-lab7-rtb-private and verified that it contained only the local route for 10.183.0.0/16. The public subnets retained their separate route table connected to the Internet Gateway.

I verified the completed architecture through the VPC Resource Map, which displayed nine subnets, two route tables, and one Internet Gateway.

**VPC ID:** vpc-067cb78c1ebc0f815

**Evidence:** [BAM 7.4 Resource Map](screenshots/BAM_7.4.jpg)

### Teardown

I terminated all three EC2 instances before deleting the VPC. After completing the private subnet configuration and capturing the required evidence, I deleted the lab VPC. I also confirmed that no leftover EBS volumes or Elastic IP addresses remained.
