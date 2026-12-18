
# SEIR Foundations | Module 1, Lesson 4: VPC Networking

**Student:** Darian George
**Week:** 7
**Assignment:** VPC, Draw the Map Before You Build the City
**Original Date:** December 1, 2026
**Revised Date:** December 17, 2026

**Latest Update:** December 18, 2026
**AWS Region:** us-east-1 (N. Virginia)

## 1. Required reading and study activities

| Resource / Activity | Status | Evidence |
| --- | --- | --- |
| Bahga, Section 2.6 | [x] | Reading |
| Theo's RFC 1918, Private IPv4 and Subnetting guide (entire guide) | [x] | Reading |
| Stéphane Maarek SAA, Section 27 videos | [x] | Video course |
| Maarek Section 27 quiz | [x] | [Quiz screenshot](screenshots/Maarek_Section27_quiz.jpg) |
| PowerCert: Subnet Mask - Explained | [x] | Video |
| Professor Messer Network+, Sections 1.6 and 1.7 | [x] | Videos |
| Cisco Binary Game | [x] | [High-score screenshot](screenshots/binary_game_high_score.jpg) (10,200 points, Level 3) |

Unchecked study items are not yet confirmed as completed. The binary game score is confirmed; the screenshot should include the computer clock and date.


## 2. Network Architecture

Following instructor feedback, I reviewed my original VPC
configuration and corrected the network architecture on
December 17, 2026.

### Corrected Configuration

- VPC name: balerica-vpc
- VPC ID: vpc-03d7dede6cb8451b8
- VPC CIDR: 10.183.0.0/16
- Region: us-east-1
- Availability Zones: us-east-1a, us-east-1b, us-east-1c
- Total VPC IPv4 addresses: 65,536
- Total subnets: 9
- Public subnets: 3
- Private subnets: 6
- Route tables: 2
- Internet Gateways: 1
- NAT Gateways: 0
- Elastic IP addresses: 0
- VPC endpoints: 0
- Total AWS-usable subnet addresses: 2,259

### Verified Subnet Allocation

| Availability Zone | Public Subnet | Private Tier 1 | Private Tier 2 |
|---|---|---|---|
| us-east-1a | 10.183.1.0/24 | 10.183.11.0/24 | 10.183.21.0/24 |
| us-east-1b | 10.183.2.0/24 | 10.183.12.0/24 | 10.183.22.0/24 |
| us-east-1c | 10.183.3.0/24 | 10.183.13.0/24 | 10.183.23.0/24 |

All nine subnet CIDR blocks were verified against my
personalized network architecture.

### Routing Configuration

| Destination | Public Route Table | Private Route Table |
|---|---|---|
| 10.183.0.0/16 | Local | Local |
| 0.0.0.0/0 | Internet Gateway | No route |

The public route table is associated with all three public
subnets.

The shared private route table is associated with all six
private subnets.

The six redundant private route tables were removed.
No NAT Gateway, Elastic IP, or VPC endpoint was required
for the corrected BAM 7.4 architecture.

### Why I Designed It This Way

I selected a /16 CIDR block because it provides 65,536
total IPv4 addresses and allows room for future expansion.

Each /24 subnet provides 256 total addresses and 251
AWS-usable addresses.

I distributed the subnets across three Availability Zones
to support future highly available application deployments.

I separated the network into public and private tiers to
provide different levels of internet connectivity.

The public subnets use an Internet Gateway, while the
private subnets have local-only routing.

I consolidated the private route tables to simplify the
architecture and satisfy the BAM 7.4 requirements.

### Hardest Part of the Design

The hardest part was understanding how binary values,
subnet masks, CIDR boundaries, and route table associations
work together.

My earlier implementation contained unnecessary networking
resources. Correcting the architecture reinforced the
importance of building according to the requirements
rather than adding resources that are not needed.

### Implementation History

The December 3 EC2 lab used the earlier personalized VPC,
vpc-0276818808fa13045.

The December 17 correction used a separate VPC,
vpc-03d7dede6cb8451b8.

Both personalized VPCs were subsequently deleted.

Full architecture documentation:
[Network Architecture](network_architecture_DarianGeorge.txt).

Corrected architecture evidence:
[BAM 7.4 Resource Map](screenshots/BAM_7.4.jpg).


## 3. EC2 lab evidence

On December 3, 2026, I repeated the class EC2 lab in three different public subnets within the same VPC.

Each instance successfully served the class HTTP webpage, displaying its hostname, private IPv4 address, Availability Zone, and VPC ID.

### EC2 deployment results

| Date | Local Time (UTC+8) | Availability Zone | Private IPv4 | HTTP Verified | Evidence |
| --- | --- | --- | --- | --- | --- |
| 2026-12-03 | 22:22:48 | us-east-1a | 10.183.1.63 | Yes | [AZ A](screenshots/public_subnet_a.jpg) |
| 2026-12-03 | 22:39:27 | us-east-1b | 10.183.2.187 | Yes | [AZ B](screenshots/public_subnet_b.jpg) |
| 2026-12-03 | 22:45:44 | us-east-1c | 10.183.3.74 | Yes | [AZ C](screenshots/public_subnet_c.jpg) |

All three instances displayed the same VPC ID: vpc-0276818808fa13045.

Public IPv4 addresses and public DNS names are documented in the original screenshots and have been omitted from this README.

### Verification

- [x] Three separate Availability Zones.
- [x] Three unique private IPv4 addresses.
- [x] Matching VPC ID across all three instances.
- [x] Successful HTTP connectivity.
- [x] Date and local time visible in screenshots.
- [x] Updated screenshots.

Additional notes: [lesson4_notes.md](lesson4_notes.md).

## 4. Practice results

| Activity | Result |
| --- | --- |
| Cisco Binary Game | 10,200 points, Level 3 |
| Maarek Section 27 quiz | Completed |
| Subnetting practice | 18/20 (90%) with minor prompts |
| Subnetting questions reviewed and completed | 20/20 |
| Most challenging question | Question 20 |
| Question that took longest | Pending confirmation |

Question 7 helped me understand how the subnet block size determines valid starting addresses.

By Question 16, I could divide a /24 network into eight equal /27 networks.

Question 20 required guided assistance because it combined binary prefix comparison, overlapping CIDR ranges, and AWS VPC CIDR block restrictions.

Revisiting subnetting after instructor feedback helped reinforce these concepts through practical application.

Evidence:

- [Cisco Binary Game](screenshots/binary_game_high_score.jpg)
- [Maarek Section 27 quiz](screenshots/Maarek_Section27_quiz.jpg)
- [20 worked subnetting questions](subnetting_practice_DarianGeorge.txt)

## 5. Cleanup and BAM Assignments

### Cleanup Verification

**Verification date:** December 17, 2026

| Resource | us-east-1 | eu-west-1 |
|---|---|---|
| Personalized lab VPCs | Deleted | Deleted |
| Running EC2 instances | 0 | 0 |
| Stopped EC2 instances | 0 | 0 |
| EBS volumes | 0 | 0 |
| NAT Gateways | 0 | 0 |
| Elastic IP addresses | 0 | 0 |

Both personalized VPCs in us-east-1 were deleted after
validation and screenshot collection.

The Terraform-managed VPC in eu-west-1 was also destroyed.

Default VPCs were preserved. The seir8-vpc class environment
and its S3 Gateway endpoint were intentionally retained
for future class activities.

### BAM Assignment Results

| Assignment | Status | Evidence |
|---|---|---|
| BAM 7.1 - Python subnet validation | Complete | [Screenshot](screenshots/BAM_7.1.jpg) |
| BAM 7.2 - Manual Jira backlog | Complete | [Backlog](screenshots/BAM_7.2a.jpg), [Subnet task](screenshots/BAM_7.2b.jpg) |
| BAM 7.3 - Change request and peer review | Complete | [Change request](screenshots/BAM_7.3a.jpg), [Approval](screenshots/BAM_7.3b.jpg) |
| BAM 7.4 - Private subnets and routing | Complete | [Corrected resource map](screenshots/BAM_7.4.jpg) |
| BAM 7.5 - Jira teardown ticket | [Screenshot](screenshots/BAM_7.5.jpg)
| BAM 7.6 - Automated Jira backlog | Complete | [Screenshot](screenshots/BAM_7.6.jpg) |
| BAM 7.7 - Environment and syntax validation | Complete | [Screenshot](screenshots/BAM_7.7.jpg) |

### Jira Projects

| Project | Key | Purpose |
|---|---|---|
| SEIR-Net_DarianGeorge | NETDG | Manual backlog, change request and teardown |
| SEIR-NetCode_DarianGeorge | NETCDG | Automated Python backlog |

The BAM 7.6 Python script successfully generated one epic
and 14 tasks, NETCDG-1 through NETCDG-15.

Additional troubleshooting and reflections:
[Lesson 4 Notes](lesson4_notes.md).

## 6. Final submission checklist

| Required item | Status |
| --- | --- |
| Bahga Section 2.6 | [x] |
| Theo's complete RFC 1918 guide | [x] |
| Maarek SAA Section 27 videos | [x] |
| Maarek Section 27 quiz and screenshot | [x] |
| PowerCert subnet mask video | [ ] |
| Professor Messer Sections 1.6 and 1.7 | [ ] |
| Network architecture file with personalized CIDR, region, three AZs and nine subnets | [x] |
| Five or more sentences explaining the architecture design | [x] |
| VPC and three public-subnet EC2 instances | [x] |
| Three public-subnet screenshots with matching VPC ID and subnet addresses | [x] |
| EC2 evidence table | [x] |
| Lesson 4 notes (including EC2 placement explanation) | [x] |
| Six private subnets and private route table | [x] |
| EC2 termination and VPC deletion | [x] |
| No leftover EBS volumes or Elastic IP addresses | [x] |
| Cisco Binary Game high-score screenshot | [x] (clock/date proof not verified) |
| All 20 subnetting questions with work and corrections | [x] |
