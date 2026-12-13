
# Lesson 4 Notes - VPC Networking

**Student:** Darian George
**Original Lab Date:** November 30, 2026
**Additional Validation Date:** December 12, 2026
**Region:** us-east-1

---

## How I Put Each EC2 in a Different Public Subnet

I created a custom VPC named `seir-lab7-vpc` with the CIDR block
`10.183.0.0/16`. I configured three public subnets across three
Availability Zones and associated them with a public route table
connected to an Internet Gateway.

When launching each EC2 instance, I manually selected my custom
VPC and the appropriate subnet under Network Settings.

| Instance | Availability Zone | Subnet CIDR |
|---|---|---|
| Instance A | us-east-1a | 10.183.1.0/24 |
| Instance B | us-east-1b | 10.183.2.0/24 |
| Instance C | us-east-1c | 10.183.3.0/24 |

I enabled auto-assign public IPv4 addresses for all three instances
and enabled DNS hostnames and DNS resolution within the VPC.

I created one security group that allowed inbound HTTP traffic on
port 80 from My IP. I used the class EC2 user data script to
configure the web server on each instance.

I verified that each web page displayed a different private IP
address and Availability Zone while all three instances shared
the same VPC ID.

## Troubleshooting

- Auto-assign public IP was initially disabled. I enabled it
  before launching the instances.
- Chrome automatically hid the HTTP prefix in some screenshots,
  even though the pages were accessed using HTTP.
- During private subnet creation, I initially selected the class
  VPC with the `10.20.0.0/16` CIDR. I corrected this by selecting
  my personalized VPC before creating the subnets.

---

## BAM 7.4 - Private Subnet Configuration

After completing the EC2 lab, I created six additional private
subnets across the same three Availability Zones.

I renamed the existing main route table `seir-lab7-rtb-private`
and verified that it contained only the local route for
`10.183.0.0/16`.

The public subnets retained their separate route table connected
to the Internet Gateway.

I verified the completed architecture through the VPC Resource
Map, which displayed:

- 1 VPC
- 3 Availability Zones
- 3 public subnets
- 6 private subnets
- 9 total subnets
- 2 route tables
- 1 Internet Gateway

**VPC ID:** `vpc-067cb78c1ebc0f815`

**Evidence:** [BAM 7.4 Resource Map](screenshots/BAM_7.4.jpg)

### Teardown

I terminated all three EC2 instances before deleting the VPC.

After completing the private subnet configuration and capturing
the required evidence, I deleted the lab VPC. I also confirmed
that no leftover EBS volumes or Elastic IP addresses remained.

---

## BAM 7.1 - VPC Network Validation

**Date:** December 12, 2026
**Time Zone:** Asia/Taipei (UTC+8)
**Instance ID:** `i-03627df28da590770`
**Region:** us-east-1
**Python Version:** 3.9.25
**Script:** `check_my_vpc.py`

### Subnet Calculations

| Calculation | Public A | Private 1A |
|---|---|---|
| CIDR | 10.183.1.0/24 | 10.183.11.0/24 |
| Host bits | 32 - 24 = 8 | 32 - 24 = 8 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Total addresses | 2^8 = 256 | 2^8 = 256 |
| AWS reserved | 5 | 5 |
| AWS usable | 251 | 251 |

The script returned the same subnet masks and usable address
counts as the manual calculations above.

### Validation Results

| Validation Item | Result |
|---|---|
| Instructor's original configuration | PLAN OK |
| Personalized VPC CIDR | 10.183.0.0/16 |
| Public subnets | 3 |
| Private subnets | 6 |
| Total subnets | 9 |
| Total IPv4 addresses across subnets | 2,304 |
| Total AWS-reserved addresses | 45 |
| Total AWS-usable addresses | 2,259 |
| Personalized configuration | PLAN OK |

### Deliberate Overlap Test

I created a temporary copy of the validation script and changed
public-b from `10.183.2.0/24` to `10.183.1.0/24`.

The script returned PLAN FAILED with the following exact error:

```text
- public-a 10.183.1.0/24 OVERLAPS public-b 10.183.1.0/24
```

The script correctly detected that both subnets occupied the
same address space.

I then reran the original personalized script and confirmed
PLAN OK. Using a separate test file protected my working
configuration.

### Lessons Learned

This exercise demonstrated how automated validation can identify
network design errors before infrastructure is deployed, reducing
configuration errors and unnecessary rework.

It also reinforced my understanding of:

- CIDR notation and subnet calculations.
- AWS-reserved IP addresses.
- Subnet overlap detection.
- Public and private network segmentation.
- Python-based infrastructure validation.
- The importance of validating network designs before deployment.

**Evidence:** [BAM 7.1 Validation](screenshots/BAM_7.1.jpg)
