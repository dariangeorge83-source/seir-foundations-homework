# SEIR Foundations | Module 1, Lesson 4A: Terraform

**Student:** Darian George
**Week:** 8
**Assignment:** Catch Up, Then Terraform It
**Initial Verification:** December 10, 2026
**Latest Verification:** December 13, 2026
**Time Zone:** Asia/Taipei (UTC+8)
**AWS Region:** eu-west-1 (Ireland)

## 1. Week 7 Catch-Up Requirements

**Latest Update:** December 18, 2026

| Requirement | Status | Evidence |
|---|---|---|
| Week 7 main homework | Corrected and documented | [Lesson 4 VPC](../lesson4_vpc/) |
| BAM 7.1 | Complete | [Validation](../lesson4_vpc/screenshots/BAM_7.1.jpg) |
| BAM 7.2 | Complete | [Backlog](../lesson4_vpc/screenshots/BAM_7.2a.jpg), [Subnet task](../lesson4_vpc/screenshots/BAM_7.2b.jpg) |
| BAM 7.3 | Complete | [Change request](../lesson4_vpc/screenshots/BAM_7.3a.jpg), [Approval](../lesson4_vpc/screenshots/BAM_7.3b.jpg) |
| BAM 7.4 | Corrected and verified | [Resource map](../lesson4_vpc/screenshots/BAM_7.4.jpg) |
| BAM 7.5 | Teardown documented; retained class VPC exception | [Jira ticket](../lesson4_vpc/screenshots/BAM_7.5.jpg) |
| BAM 7.6 | Complete | [Python Jira automation](../lesson4_vpc/screenshots/BAM_7.6.jpg) |
| BAM 7.7 | Complete | [Script readiness](../lesson4_vpc/screenshots/BAM_7.7.jpg) |

The Week 7 personalized VPC architecture was corrected on
December 17, 2026.

The final implementation contained nine subnets across
three Availability Zones, two route tables, and one
Internet Gateway.

Both personalized lab VPCs were deleted after verification.

BAM 7.6 was completed on December 18, 2026, successfully
generating one Jira epic and fourteen tasks.

The remaining seir8-vpc class environment was intentionally
retained for future class activities. This exception is
documented in the teardown ticket.

For complete reflections, see
[Lesson 4 Notes](../lesson4_vpc/lesson4_notes.md).


## 2. Terraform Prerequisite Check

| Requirement | Status |
|---|---|
| Read check.sh before execution | Complete |
| AWS CLI installed | Pass |
| AWS CLI configured | Pass |
| AWS authentication | Pass |
| Terraform installed | Pass |
| Minimum Terraform version satisfied | Pass |
| TheoWAF directory | Pass |
| .gitignore downloaded and verified | Pass |
| Final script result | SUCCESS |

**AWS CLI Version:** 2.43.5
**Terraform Version:** 1.17.3
**AWS Profile:** saturday
**Verification Time:** December 10, 2026, 21:06 CST (UTC+8)

**Evidence:** [Prerequisite Check](screenshots/tf_prereq_check.jpg)

## 3. Terraform Class Lab

| Configuration | Result |
|---|---|
| Working directory | class5 |
| AWS Region | eu-west-1 |
| Terraform Version | 1.17.3 |
| AWS Provider Version | 3.76.1 |
| Operating System | darwin_arm64 |
| Terraform Resource | aws_vpc.app1 |
| CIDR | 10.32.0.0/16 |
| Name | app1 |
| Owner | Chewbacca |
| Planet | Mustafar |
| Service | application1 |
| Initial VPC Status | Available |
| Initial State Resources | 8 |
| Original Apply Result | Historical output not recovered |
| Class VPC Preserved During Catch-Up | Yes |
| Terraform State Preserved | Yes |

### Catch-Up Verification

The original Week 8 Terraform lab was completed before
the subsequent class activities. However, the Week 8
homework submission was missed.

By the time I returned to complete the submission,
I had already advanced to the next lesson, which
expanded the Terraform configuration to include six
subnets and an Internet Gateway.

The original apply screenshot showing only one
managed resource was not recovered. Instead, I
verified the existing Terraform state and confirmed
that the original VPC was available in AWS.

The VPC ID and CIDR matched between Terraform state
and the AWS Management Console.

I did not destroy or modify the existing infrastructure
to recreate historical evidence.

### Evidence

- [Initial Terraform State](screenshots/tf_current_state.jpg)
- [AWS VPC Console](screenshots/tf_vpc_console.jpg)

## 4. Additional Terraform Networking Exercises

**Date:** December 13, 2026

I expanded the existing Terraform infrastructure
by configuring a NAT Gateway, Elastic IP, public
and private route tables, and subnet associations.

### Terraform Configuration Files

| File | Purpose |
|---|---|
| 0-Auth.tf | AWS provider configuration |
| 1-VPC.tf | VPC configuration |
| 2-Subnets.tf | Public and private subnets |
| 3-IGW.tf | Internet Gateway |
| 4-NAT.tf | NAT Gateway and Elastic IP |
| 5-Route.tf | Route tables and associations |
| A-backend.tf | Remote-state backend |
| outputs.tf | Infrastructure outputs |

### Network Architecture

**VPC CIDR:** 10.32.0.0/16

| Availability Zone | Public Subnet | Private Subnet |
|---|---|---|
| eu-west-1a | 10.32.1.0/24 | 10.32.11.0/24 |
| eu-west-1b | 10.32.2.0/24 | 10.32.12.0/24 |
| eu-west-1c | 10.32.3.0/24 | 10.32.13.0/24 |

The public route table directed internet-bound
traffic through the Internet Gateway.

The private route table directed internet-bound
traffic through the NAT Gateway located in
public subnet A.

### Deployment Results

| Resource | Quantity |
|---|---:|
| VPC | 1 |
| Internet Gateway | 1 |
| Public subnets | 3 |
| Private subnets | 3 |
| Elastic IP | 1 |
| NAT Gateway | 1 |
| Route tables | 2 |
| Route table associations | 6 |
| **Total** | **18** |

Terraform plan result:

    Plan: 10 to add, 0 to change, 0 to destroy.

Terraform apply result:

    Apply complete! Resources: 10 added, 0 changed, 0 destroyed.

Terraform state resource count:

    18

### Final Infrastructure Validation

After deployment, I ran terraform plan again.

The result was:

    No changes. Your infrastructure matches the configuration.

This confirmed that Terraform detected no differences
between the deployed resources and the configuration.

### Deployment Evidence

- [NAT and Routes Plan](screenshots/tf_nat_routes_plan.jpg)
- [NAT and Routes Apply](screenshots/tf_nat_routes_apply.jpg)
- [Terraform State](screenshots/tf_nat_routes_state.jpg)
- [Final Validation](screenshots/tf_nat_routes_validation.jpg)

## 5. Infrastructure Teardown

After completing the deployment and validation
exercises, I reviewed the Terraform destruction plan.

    Plan: 0 to add, 0 to change, 18 to destroy.

I then executed terraform destroy.

    Destroy complete! Resources: 18 destroyed.

I verified the final Terraform state using
terraform state list and confirmed that the
remaining resource count was zero.

**Teardown Verification Time:**
December 13, 2026, 13:06 CST (UTC+8)

| Verification | Result |
|---|---|
| Resources before teardown | 18 |
| Resources destroyed | 18 |
| Remaining managed resources | 0 |
| Remote-state backend included in destruction | No |
| Terraform teardown | Complete |

**Evidence:** [Terraform Teardown](screenshots/tf_destroy_complete.jpg)

## 6. Definition of Done

- [ ] All Week 7 BAM requirements verified
- [x] Prerequisite script reviewed
- [x] Prerequisite checks passed
- [x] Prerequisite screenshot collected
- [x] Class VPC verified
- [x] Initial Terraform state verified
- [x] AWS console screenshot collected
- [x] Matching VPC ID and CIDR confirmed
- [x] Class VPC preserved during catch-up
- [x] Terraform state preserved during catch-up
- [ ] Original apply evidence recovered
- [x] NAT Gateway and Elastic IP deployed
- [x] Public and private route tables configured
- [x] All six subnet associations configured
- [x] All 18 managed resources verified
- [x] Final Terraform plan returned no changes
- [x] Destruction plan reviewed
- [x] All 18 lab resources destroyed
- [x] Zero remaining managed resources verified
- [x] Teardown evidence collected
- [x] Lesson notes completed
- [x] Gitignore updated
- [ ] Repository checked for sensitive files
- [ ] Homework pushed to GitHub
- [ ] Homework submitted to Theo

## 7. Extra Credit

BAM_8.1: Not attempted as part of this catch-up submission.

## 8. Security

Terraform state files, .terraform directories,
.tfvars files, AWS credentials, and sensitive
account information must not be committed to GitHub.

The repository gitignore was updated to exclude
Terraform state files, local Terraform directories,
variable files, and credential-related files.

Personal and sensitive account information was
redacted from homework screenshots before submission.

## 9. Lessons Learned

- Infrastructure as Code enables repeatable deployments.
- AWS authentication must be verified before deployment.
- Terraform plan should be reviewed before apply.
- Public and private subnets require appropriate routing.
- Terraform automatically manages resource dependencies.
- Terraform state must be protected.
- A final plan helps identify infrastructure drift.
- Billable lab resources should be destroyed when finished.

For additional reflections, troubleshooting, and commands,
see [Lesson 4A Notes](lesson4a_notes.md).
