# Lesson 4 Notes - VPC Networking

**Student:** Darian George

**Original Lab Date:** November 30, 2026

**Additional Validation Date:** December 12, 2026

**Corrected VPC Date:** December 17, 2026

**Latest Update:** December 18, 2026

**Region:** us-east-1

---

## How I Put Each EC2 in a Different Public Subnet

I created a custom VPC named `seir-lab7-vpc` with the CIDR block `10.183.0.0/16`. I configured three public subnets across three Availability Zones and associated them with a public route table connected to an Internet Gateway.

When launching each EC2 instance, I manually selected my custom VPC and the appropriate subnet under Network Settings.

| Instance | Availability Zone | Subnet CIDR |
|---|---|---|
| Instance A | us-east-1a | 10.183.1.0/24 |
| Instance B | us-east-1b | 10.183.2.0/24 |
| Instance C | us-east-1c | 10.183.3.0/24 |

I enabled auto-assign public IPv4 addresses for all three instances and enabled DNS hostnames and DNS resolution within the VPC.

I created one security group that allowed inbound HTTP traffic on port 80 from My IP. I used the class EC2 user data script to configure the web server on each instance.

I verified that each web page displayed a different private IP address and Availability Zone while all three instances shared the same VPC ID.

## Troubleshooting

- Auto-assign public IP was initially disabled. I enabled it
  before launching the instances.
- Chrome automatically hid the HTTP prefix in some screenshots,
  even though the pages were accessed using HTTP.
- During private subnet creation, I initially selected the class
  VPC with the `10.20.0.0/16` CIDR. I corrected this by selecting
  my personalized VPC before creating the subnets.

On December 3, I repeated the three-public-subnet EC2 lab in VPC `vpc-0276818808fa13045`. The three screenshots and private IPs are recorded in the [Lesson 4 README](README.md). The December 17 BAM 7.4 correction used a separate VPC, as documented below.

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

The script returned the same subnet masks and usable address counts as the manual calculations above.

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

I created a temporary copy of the validation script and changed public-b from `10.183.2.0/24` to `10.183.1.0/24`.

The script returned PLAN FAILED with the following exact error:

```text
- public-a 10.183.1.0/24 OVERLAPS public-b 10.183.1.0/24
```

The script correctly detected that both subnets occupied the same address space.

I then reran the original personalized script and confirmed PLAN OK. Using a separate test file protected my working configuration.

### Lessons Learned

This exercise demonstrated how automated validation can identify network design errors before infrastructure is deployed, reducing configuration errors and unnecessary rework.

It also reinforced my understanding of:

- CIDR notation and subnet calculations.
- AWS-reserved IP addresses.
- Subnet overlap detection.
- Public and private network segmentation.
- Python-based infrastructure validation.
- The importance of validating network designs before deployment.

**Evidence:** [BAM 7.1 Validation](screenshots/BAM_7.1.jpg)

---

## BAM 7.2 - Manual Jira Backlog

**Jira Space:** SEIR-Net_DarianGeorge (NETDG)

I created a Jira backlog to organize the deployment of my personalized VPC before building the infrastructure.

The backlog included an epic, three network tier stories, and thirteen infrastructure tasks.

### Jira Work Items

| Ticket | Description |
|---|---|
| NETDG-1 | Build Custom AWS VPC - Epic |
| NETDG-2 | Public network story |
| NETDG-3 | Private Tier 1 story |
| NETDG-4 | Private Tier 2 story |
| NETDG-5 | Create VPC |
| NETDG-6 | Create Internet Gateway |
| NETDG-7 | Create public-a |
| NETDG-8 | Create public-b |
| NETDG-9 | Create public-c |
| NETDG-10 | Configure public route table |
| NETDG-11 | Create private1-a |
| NETDG-12 | Create private1-b |
| NETDG-13 | Create private1-c |
| NETDG-14 | Create private2-a |
| NETDG-15 | Create private2-b |
| NETDG-16 | Create private2-c |
| NETDG-17 | Configure private routing |
| NETDG-18 | Change request |
| NETDG-19 | Approval subtask |
| NETDG-20 | Teardown task |

Creating the backlog manually helped me understand how infrastructure changes can be broken into smaller, measurable tasks.

The subnet descriptions documented the network requirements, including CIDR blocks, Availability Zones, subnet masks, usable addresses, and routing requirements.

### Evidence

- [BAM 7.2a - Jira Backlog](screenshots/BAM_7.2a.jpg)
- [BAM 7.2b - Subnet Task](screenshots/BAM_7.2b.jpg)

---

## BAM 7.3 - Change Request and Peer Review

**Change Request:** NETDG-18
**Reviewer:** Matthew Black

I created a change request for my personalized VPC using the seven required headings:

- What is changing
- Why
- Implementation plan
- Validation plan
- Rollback plan
- Risk and cost
- Approver

I linked the change request to NETDG-5 using the blocks relationship.

Matthew asked where the VPC validation would take place and provided his dated approval. My written response was added afterward.

I documented that validation would be performed using the AWS Management Console, including the VPC Resource Map, subnet configuration, route tables, and Internet Gateway attachment.

This exercise reinforced the importance of peer review, validation planning, and documented rollback procedures before implementing infrastructure changes.

### Evidence

- [BAM 7.3a - Change Request](screenshots/BAM_7.3a.jpg)
- [BAM 7.3b - Peer Approval](screenshots/BAM_7.3b.jpg)

---

## BAM 7.4 - Private Subnet Configuration and Final Correction

**Date:** December 17, 2026
**Region:** us-east-1
**VPC ID:** vpc-03d7dede6cb8451b8
**VPC CIDR:** 10.183.0.0/16

After reviewing my infrastructure against the homework requirements, I identified unnecessary route tables and networking resources in my previous implementation.

I verified all nine subnet CIDR blocks against my personalized network architecture.

I renamed the existing main route table balerica-rtb-private and confirmed that it contained only the local route for 10.183.0.0/16.

I reassociated all six private subnets with this shared private route table.

I then removed the six redundant private route tables and retained the public route table.

### Final Architecture

| Resource | Quantity |
|---|---:|
| VPC | 1 |
| Availability Zones | 3 |
| Public subnets | 3 |
| Private subnets | 6 |
| Route tables | 2 |
| Internet Gateway | 1 |
| NAT Gateways | 0 |
| Elastic IP addresses | 0 |
| VPC endpoints | 0 |

The public route table contained the local VPC route and a default route to the Internet Gateway.

The private route table contained only the local VPC route.

### Teardown

I checked EC2 instances, NAT Gateways, Elastic IP addresses, and VPC endpoints before deleting the personalized lab VPCs.

I removed the S3 Gateway endpoint associated with the older personalized VPC.

Both personalized VPCs were deleted using the AWS Management Console.

I also terminated my remaining lab EC2 instance and verified that no EBS volumes remained.

This correction reinforced the importance of following the assignment requirements and avoiding unnecessary infrastructure complexity.

**Evidence:** [Corrected BAM 7.4 Resource Map](screenshots/BAM_7.4.jpg)

### Original November 30 Lab (Historical Record)

After completing the EC2 lab, I created six additional private subnets across the same three Availability Zones.

I renamed the existing main route table `seir-lab7-rtb-private` and verified that it contained only the local route for `10.183.0.0/16`.

The public subnets retained their separate route table connected to the Internet Gateway.

I verified the completed architecture through the VPC Resource Map, which displayed:

- 1 VPC
- 3 Availability Zones
- 3 public subnets
- 6 private subnets
- 9 total subnets
- 2 route tables
- 1 Internet Gateway

**VPC ID:** `vpc-067cb78c1ebc0f815`

The current BAM 7.4 screenshot documents the December 17 correction, not this original VPC.

#### Original Teardown

I terminated all three EC2 instances before deleting the VPC.

After completing the private subnet configuration and capturing the required evidence, I deleted the lab VPC. I also confirmed that no leftover EBS volumes or Elastic IP addresses remained.

---

## BAM 7.5 - Jira Teardown Task

**Jira Ticket:** NETDG-20
**Original Due Date:** December 1, 2026
**Cleanup Verification Date:** December 17, 2026

I created a Jira teardown task with the required description headings, teardown label, due date, story point estimate, and verification comment.

I verified the AWS resources in both us-east-1 and eu-west-1.

Neither region contained running or stopped EC2 instances, EBS volumes, NAT Gateways, or allocated Elastic IP addresses at the time of verification.

My personalized lab VPCs and Terraform-managed VPC were deleted.

I intentionally retained the seir8-vpc class environment and its S3 Gateway endpoint for future class activities.

The original network state file could not be located, so the personalized VPC cleanup was performed manually through the AWS Management Console.

This exercise reinforced the importance of documenting infrastructure cleanup and preventing unnecessary AWS charges.

The retained class VPC is a documented exception, pending confirmation of the required teardown scope.

**Evidence:** [BAM 7.5 - Jira Teardown](screenshots/BAM_7.5.jpg)

---

## BAM 7.6 — Plan as Code

**Date:** December 18, 2026

**Jira Space:** SEIR-NetCode_DarianGeorge (NETCDG)

**Results:** Successfully created one epic (NETCDG-1) and 14 tasks (NETCDG-2 through NETCDG-15) using `vpc_to_jira.py`.

### 1. Compare the automated subnet task with the manually created task.

The automated subnet task provides more consistent network calculations because it uses Python's `ipaddress` module to calculate the subnet mask, total IP addresses, AWS-usable addresses, and usable IP range.

The manually created task provides additional implementation context, including the specific Availability Zone and story point estimate. Automation reduces calculation errors, while manual planning provides details that the script does not currently generate.

### 2. Where would you add Availability Zones to the code?

I would modify the `build_items()` function. This function generates the descriptions for individual subnet tasks.

I would add a mapping between the subnet names and their corresponding Availability Zones so that each generated Jira task automatically includes its correct AZ.

### 3. Why does the script save `vpc-jira-import.json` after every ticket?

Saving the state after every successful ticket creation preserves progress if the script fails or is interrupted.

This allows me to identify which tickets already exist, investigate failures, and prevent duplicate work items from being created.

**Evidence:** [BAM 7.6](screenshots/BAM_7.6.jpg)

---

## BAM 7.7 - Environment and Script Readiness

**Date:** December 12, 2026

I completed Steps 0-3 of the Lesson 4 runbook.

I verified the following:

- EC2 connection and command-line environment.
- Username, date, time zone, instance ID, and uptime.
- Bash version.
- AWS CLI version.
- AWS caller identity and IAM role.
- Bash syntax of `create_balerica_vpc.sh`.

I used `bash -n` to validate the script syntax without executing the infrastructure deployment script.

The syntax validation returned `SYNTAX CHECK PASSED`.

This exercise reinforced the importance of verifying the execution environment, AWS identity, and script syntax before deploying infrastructure.

**Evidence:** [BAM 7.7](screenshots/BAM_7.7.jpg)
