# SEIR Foundations | Module 1, Lesson 4: VPC Networking

**Student:** Darian George  
**Week:** 7  
**Assignment:** VPC, Draw the Map Before You Build the City  
**Date:** December 1, 2026  
**AWS Region:** us-east-1 (N. Virginia)

## 1. Required reading and study activities

| Resource / activity | Status | Evidence |
| --- | --- | --- |
| Bahga, Section 2.6 | [ ] | Reading |
| Theo's RFC 1918, Private IPv4 and Subnetting guide (entire guide) | [ ] | Reading |
| Stéphane Maarek SAA, Section 27 videos | [ ] | Video course |
| Maarek Section 27 quiz | [x] | [Quiz screenshot](screenshots/Maarek_Section27_quiz.jpg) |
| PowerCert: Subnet Mask - Explained | [ ] | Video |
| Professor Messer Network+, Sections 1.6 and 1.7 | [ ] | Videos |
| Cisco Binary Game | [x] | [High-score screenshot](screenshots/binary_game_high_score.jpg) (10,200 points, Level 3) |

Unchecked study items are not yet confirmed as completed. The binary game score is confirmed; the screenshot should include the computer clock and date.

## 2. Network architecture

- **VPC name:** `seir-lab7-vpc`
- **VPC CIDR:** `10.183.0.0/16`
- **VPC ID:** `vpc-067cb78c1ebc0f815`
- **Region:** `us-east-1`
- **Availability Zones:** `us-east-1a`, `us-east-1b`, `us-east-1c`
- **Total subnets:** 9 (3 public, 6 private)
- **Subnet size:** /24 (256 addresses, 251 AWS assignable addresses per subnet)

| Availability Zone | Public subnet | Private tier 1 | Private tier 2 |
| --- | --- | --- | --- |
| us-east-1a | 10.183.1.0/24 | 10.183.11.0/24 | 10.183.21.0/24 |
| us-east-1b | 10.183.2.0/24 | 10.183.12.0/24 | 10.183.22.0/24 |
| us-east-1c | 10.183.3.0/24 | 10.183.13.0/24 | 10.183.23.0/24 |

### Routing and security

- Internet gateway: `seir-lab7-igw`.
- Public route table: `seir-lab7-rtb-public` with a default route (`0.0.0.0/0`) to the internet gateway.
- Private route table: `seir-lab7-rtb-private` with the local VPC route (`10.183.0.0/16`) only.
- Security group: `seir-lab7-sg`, allowing inbound HTTP (TCP port 80) from My IP.
- DNS hostnames and DNS resolution enabled.
- No NAT gateway was required for this lab.

Full design and explanation: [network_architecture_DarianGeorge.txt](network_architecture_DarianGeorge.txt).

### Hardest part of the design

The hardest part was ensuring that the subnet CIDR blocks were correctly aligned, did not overlap, and could be identified by tier and Availability Zone. Configuring the private subnets to use a separate local-only route table reinforced the difference between a public subnet and a private subnet.

## 3. EC2 lab evidence

I launched the class EC2 lab in three different public subnets within the same VPC. Each instance had a public IPv4 address and served the class HTTP page, which displayed its private IPv4 address, Availability Zone, and VPC ID. All three instances passed their status checks before being terminated.

| Date / time zone (local clock) | Availability Zone | Public subnet | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-30, 21:16:38 Asia/Taipei (UTC+8) | us-east-1a | 10.183.1.0/24 | 10.183.1.144 | vpc-067cb78c1ebc0f815 | i-052a7ac0aee00d274 | ec2-13-222-64-118.compute-1.amazonaws.com | [AZ A](screenshots/public_subnet_a.jpg) | Yes |
| 2026-11-30, 21:25:56 Asia/Taipei (UTC+8) | us-east-1b | 10.183.2.0/24 | 10.183.2.84 | vpc-067cb78c1ebc0f815 | i-01997ee7e99bf037a | ec2-32-200-164-77.compute-1.amazonaws.com | [AZ B](screenshots/public_subnet_b.jpg) | Yes |
| 2026-11-30, 22:23:18 Asia/Taipei (UTC+8) | us-east-1c | 10.183.3.0/24 | 10.183.3.245 | vpc-067cb78c1ebc0f815 | i-0a184a3162fccfcd2 | ec2-18-209-4-67.compute-1.amazonaws.com | [AZ C](screenshots/public_subnet_c.jpg) | Yes |

**Evidence note:** Chrome hides the literal `http://` prefix in some screenshots; the pages were accessed over HTTP. The DNS names above are historical lab evidence and the instances have been terminated.

Additional notes on EC2 subnet placement: [lesson4_notes.md](lesson4_notes.md).

## 4. Practice results

| Activity | Result | Evidence |
| --- | --- | --- |
| Cisco Binary Game high score | 10,200 points, Level 3 | [High-score screenshot](screenshots/binary_game_high_score.jpg) |
| Maarek Section 27 quiz | Completed | [Quiz screenshot](screenshots/Maarek_Section27_quiz.jpg) |
| Subnetting practice | 18/20 (90%) on guided practice, including minor prompts | [20 worked questions](subnetting_practice_DarianGeorge.txt) |
| Subnetting questions reviewed and completed | 20/20 | Q7 corrected; Q20 completed with guided assistance |
| Most challenging question | Question 20 | Binary comparison and /12 CIDR overlap |
| Question that took longest | Pending confirmation | |
| VPC CIDR and region | 10.183.0.0/16, us-east-1 | See architecture above |

Question 7 helped me understand how the subnet block size determines valid starting addresses. By Question 16, I could divide a /24 into eight equal /27 networks. Question 20 required guided assistance because it combined binary prefix comparison, overlapping CIDR ranges, and the AWS restriction on IPv4 VPC block sizes.

## 5. Cleanup and extra credit

### Cleanup

- [x] All three EC2 instances terminated.
- [x] EBS volumes checked; no leftover lab volumes.
- [x] Elastic IP addresses checked; no leftover lab Elastic IP addresses.
- [x] Lab VPC deleted.

### BAM 7.4: Private subnets and route table

- [x] Created six private subnets across the three Availability Zones.
- [x] Configured the private route table with the local VPC route.
- [x] Verified the resource map showing all nine subnets.
- [x] Deleted the lab resources after verification.

Evidence: [BAM 7.4 resource map](screenshots/BAM_7.4.jpg).

See [lesson4_notes.md](lesson4_notes.md) for the lab notes and BAM documentation.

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
| README final evidence fields and checklist verified | [ ] |
| GitHub commit and push | [ ] |
| Submit repository link to Theo | [ ] |
