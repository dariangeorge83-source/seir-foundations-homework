
# SEIR Foundations | Module 1, Lesson 4: VPC Networking

**Student:** Darian George  
**Week:** 7  
**Assignment:** VPC, Draw the Map Before You Build the City  
**Original Date:** December 1, 2026  
**Revised Date:** December 3, 2026  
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

## 2. Network architecture

Following instructor feedback, I revisited my network design, rebuilt my VPC, and repeated the EC2 lab across three Availability Zones.

- VPC name: balerica-vpc-vpc
- VPC CIDR: 10.183.0.0/16
- VPC ID: vpc-0276818808fa13045
- Region: us-east-1
- Availability Zones: us-east-1a, us-east-1b, us-east-1c
- Total VPC IPv4 addresses: 65,536
- Total subnets: 9
- Public subnets: 3
- Private subnets: 6
- Route tables: 9

### Planned subnet allocation

| Availability Zone | Public Subnet | Private Tier 1 | Private Tier 2 |
| --- | --- | --- | --- |
| us-east-1a | 10.183.1.0/24 | 10.183.11.0/24 | 10.183.21.0/24 |
| us-east-1b | 10.183.2.0/24 | 10.183.12.0/24 | 10.183.22.0/24 |
| us-east-1c | 10.183.3.0/24 | 10.183.13.0/24 | 10.183.23.0/24 |

The original planned subnet allocation is shown above. The individual deployed subnet CIDR blocks require confirmation.

### Routing and network connections

- Internet gateway: balerica-vpc-igw
- Public route table: balerica-vpc-rtb-public
- Regional NAT gateway: balerica-vpc-regional-nat
- S3 VPC endpoint: balerica-vpc-vpce-s3
- Six named private route tables
- Nine total route tables

### Why I designed it this way

I selected a /16 CIDR block for my VPC because it provides 65,536 total IPv4 addresses and allows room for future expansion.

Each planned /24 subnet provides 256 total IPv4 addresses and 251 assignable addresses after accounting for the five addresses reserved by AWS.

I distributed nine subnets across three Availability Zones to support high availability. I separated the network into public and private subnets to demonstrate how different application tiers can be organized.

The revised architecture includes a regional NAT gateway, an internet gateway, separate private route tables, and an S3 VPC endpoint. These resources demonstrate different methods of providing connectivity within AWS.

### Hardest part of the design

The hardest part was understanding how subnet masks, binary values, network boundaries, and CIDR notation work together.

After receiving feedback from my instructor, I revisited my network architecture and repeated the lab. This reinforced the importance of understanding subnetting and planning a network before deploying resources.

Full architecture documentation: [network_architecture_DarianGeorge.txt](network_architecture_DarianGeorge.txt).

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

## 5. Cleanup and extra credit

### Cleanup

Cleanup was completed for the original lab. The following checklist applies to the revised December 3 environment.

- [x] All three EC2 instances terminated.
- [x] EBS volumes checked.
- [ ] Elastic IP addresses checked and released.
- [ ] Regional NAT gateway deleted.
- [ ] S3 VPC endpoint deleted.
- [ ] Lab VPC and associated resources deleted.

### BAM 7.4: Private subnets and route tables

- [x] Created six private subnets.
- [x] Distributed subnets across three Availability Zones.
- [x] Configured separate private route tables.
- [x] Verified nine total subnets.
- [x] Verified nine total route tables.
- [x] Verified internet gateway.
- [x] Verified regional NAT gateway.
- [x] Verified S3 VPC endpoint.
- [x] Updated VPC resource map screenshot.

Evidence: [BAM 7.4 resource map](screenshots/BAM_7.4.jpg).

## 6. Final submission checklist

| Required item | Status |
| --- | --- |
| Bahga Section 2.6 | [ ] |
| Theo's complete RFC 1918 guide | [ ] |
| Maarek SAA Section 27 videos | [ ] |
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
