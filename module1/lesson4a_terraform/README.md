# SEIR Foundations | Module 1, Lesson 4A: Terraform

**Student:** Darian George
**Week:** 8–9
**Week 8 Assignment:** Catch Up, Then Terraform It
**Week 9 Assignment:** Build It, Check It, Destroy It
**Initial Verification:** December 10, 2026
**Latest Verification:** December 22, 2026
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
- [AWS VPC Console](screenshots/tf_vpc_console_original.jpg)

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

- [x] All Week 7 BAM requirements verified
- [x] Prerequisite script reviewed
- [x] Prerequisite checks passed
- [x] Prerequisite screenshot collected
- [x] Class VPC verified
- [x] Initial Terraform state verified
- [x] AWS console screenshot collected
- [x] Matching VPC ID and CIDR confirmed
- [x] Class VPC preserved during catch-up
- [x] Terraform state preserved during catch-up
- [x] Replacement VPC apply evidence captured ([Evidence](screenshots/tf_apply.jpg)); original apply screenshot was not recovered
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
- [x] Repository checked for sensitive files
- [x] Homework pushed to GitHub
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

<!-- WEEK9 START -->

## 10. Week 9 — Terraform Deployment Challenge

**Completion Date:** December 22, 2026

**Region:** eu-west-1 (Ireland)

**Working Directory:** class5_21runs

**Backend:** Local state

### Deployment Summary

| Metric | Result |
|---|---|
| Iterations completed | 21 |
| Iterations per calendar day | 7 |
| Starting CIDR | 10.183.0.0/16 |
| Final CIDR | 10.203.0.0/16 |
| Resources created | 378 |
| Resources destroyed | 378 |
| Terraform plan files | 21 |
| Resource map screenshots | 21 |
| Total evidence files | 42 |
| Final managed resources | 0 |

I used a separate Terraform working directory with files
0-Auth.tf through 5-Route.tf and local state.

Each iteration followed the IPAD workflow. I changed the VPC
name and CIDR, reviewed the plan, applied it, captured the
resource map, destroyed the infrastructure, and verified
the final state.

### Deployment Evidence

| Run | Date | VPC CIDR | Added | Destroyed | Plan | Screenshot |
|---|---|---|---:|---:|---|---|
| run01 | Dec. 20, 2026 | 10.183.0.0/16 | 18 | 18 | [Plan](runs/run01/tfplan-1797775559.txt) | [Resource map](runs/run01/run01_resource_map.jpg) |
| run02 | Dec. 20, 2026 | 10.184.0.0/16 | 18 | 18 | [Plan](runs/run02/tfplan-1797777397.txt) | [Resource map](runs/run02/run02_resource_map.jpg) |
| run03 | Dec. 20, 2026 | 10.185.0.0/16 | 18 | 18 | [Plan](runs/run03/tfplan-1797779658.txt) | [Resource map](runs/run03/run03_resource_map.jpg) |
| run04 | Dec. 20, 2026 | 10.186.0.0/16 | 18 | 18 | [Plan](runs/run04/tfplan-1797780933.txt) | [Resource map](runs/run04/run04_resource_map.jpg) |
| run05 | Dec. 20, 2026 | 10.187.0.0/16 | 18 | 18 | [Plan](runs/run05/tfplan-1797782854.txt) | [Resource map](runs/run05/run05_resource_map.jpg) |
| run06 | Dec. 20, 2026 | 10.188.0.0/16 | 18 | 18 | [Plan](runs/run06/tfplan-1797783876.txt) | [Resource map](runs/run06/run06_resource_map.jpg) |
| run07 | Dec. 20, 2026 | 10.189.0.0/16 | 18 | 18 | [Plan](runs/run07/tfplan-1797784595.txt) | [Resource map](runs/run07/run07_resource_map.jpg) |
| run08 | Dec. 21, 2026 | 10.190.0.0/16 | 18 | 18 | [Plan](runs/run08/tfplan-1797866956.txt) | [Resource map](runs/run08/run08_resource_map.jpg) |
| run09 | Dec. 21, 2026 | 10.191.0.0/16 | 18 | 18 | [Plan](runs/run09/tfplan-1797867625.txt) | [Resource map](runs/run09/run09_resource_map.jpg) |
| run10 | Dec. 21, 2026 | 10.192.0.0/16 | 18 | 18 | [Plan](runs/run10/tfplan-1797868100.txt) | [Resource map](runs/run10/run10_resource_map.jpg) |
| run11 | Dec. 21, 2026 | 10.193.0.0/16 | 18 | 18 | [Plan](runs/run11/tfplan-1797868535.txt) | [Resource map](runs/run11/run11_resource_map.jpg) |
| run12 | Dec. 21, 2026 | 10.194.0.0/16 | 18 | 18 | [Plan](runs/run12/tfplan-1797869093.txt) | [Resource map](runs/run12/run12_resource_map.jpg) |
| run13 | Dec. 21, 2026 | 10.195.0.0/16 | 18 | 18 | [Plan](runs/run13/tfplan-1797869494.txt) | [Resource map](runs/run13/run13_resource_map.jpg) |
| run14 | Dec. 21, 2026 | 10.196.0.0/16 | 18 | 18 | [Plan](runs/run14/tfplan-1797871207.txt) | [Resource map](runs/run14/run14_resource_map.jpg) |
| run15 | Dec. 22, 2026 | 10.197.0.0/16 | 18 | 18 | [Plan](runs/run15/tfplan-1797954252.txt) | [Resource map](runs/run15/run15_resource_map.jpg) |
| run16 | Dec. 22, 2026 | 10.198.0.0/16 | 18 | 18 | [Plan](runs/run16/tfplan-1797955052.txt) | [Resource map](runs/run16/run16_resource_map.jpg) |
| run17 | Dec. 22, 2026 | 10.199.0.0/16 | 18 | 18 | [Plan](runs/run17/tfplan-1797955495.txt) | [Resource map](runs/run17/run17_resource_map.jpg) |
| run18 | Dec. 22, 2026 | 10.200.0.0/16 | 18 | 18 | [Plan](runs/run18/tfplan-1797981484.txt) | [Resource map](runs/run18/run18_resource_map.jpg) |
| run19 | Dec. 22, 2026 | 10.201.0.0/16 | 18 | 18 | [Plan](runs/run19/tfplan-1797982538.txt) | [Resource map](runs/run19/run19_resource_map.jpg) |
| run20 | Dec. 22, 2026 | 10.202.0.0/16 | 18 | 18 | [Plan](runs/run20/tfplan-1797982966.txt) | [Resource map](runs/run20/run20_resource_map.jpg) |
| run21 | Dec. 22, 2026 | 10.203.0.0/16 | 18 | 18 | [Plan](runs/run21/tfplan-1797983866.txt) | [Resource map](runs/run21/run21_resource_map.jpg) |

### Final Teardown Verification

December 22, 2026, 18:14:14 CST (UTC-6).

    Destroy complete! Resources: 18 destroyed.
    terraform state list
    terraform state list | wc -l
    0

All 21 deployments were reported successfully destroyed.
The final managed resource count was verified as zero.
All 42 expected deployment evidence files were present.

### December 23 — Class Lab Catch-Up

I reproduced the required two-stage Terraform deployment
because the original apply screenshots were not recovered.

| Configuration | Result |
|---|---|
| Working directory | class5 |
| Region | eu-west-1 |
| Backend | Existing S3 remote backend |
| VPC name | app1 |
| VPC CIDR | 10.32.0.0/16 |
| VPC ID | vpc-0dbd45878d6969530 |
| Initial deployment | 1 resource added |
| Network deployment | 17 additional resources |
| Final managed resources | 18 |
| Resources destroyed | 18 |
| Remaining managed resources | 0 |
| S3 head-object exit code | 0 |

The teardown was verified on December 23, 2026,
at 14:18:38 CST (UTC-6).

The original S3 bootstrap plan was recovered and showed
five resources to add. The bootstrap state also listed
the five managed resources.

The original migration screenshot was not recovered.
Instead, I verified that the remote state object existed
and was accessible in S3. The backend remained accessible
after the final infrastructure teardown.

### Class Lab Evidence

| Evidence | Description |
|---|---|
| [Initial Apply](screenshots/tf_apply.jpg) | Catch-up VPC deployment |
| [VPC Console](screenshots/tf_vpc_console.jpg) | Catch-up VPC verification |
| [Original VPC](screenshots/tf_vpc_console_original.jpg) | Historical VPC evidence |
| [Bootstrap](screenshots/tf_bootstrap.jpg) | Recovered plan and state verification |
| [Remote State](screenshots/tf_migrate.jpg) | Retrospective S3 verification |
| [Network Apply](screenshots/tf_network_apply.jpg) | Seventeen additional resources |
| [Network Console](screenshots/tf_network_console.jpg) | Completed networking architecture |
| [Teardown](screenshots/tf_destroy.jpg) | Eighteen resources destroyed |

### BAM 8.1 — Personalized Terraform VPC

Completed December 23, 2026.

| Configuration | Result |
|---|---|
| Working directory | bam8_mine |
| Terraform resource | aws_vpc.bam8_mine |
| VPC CIDR | 10.183.0.0/16 |
| Region | eu-west-1 |
| Resources created | 1 |
| Resources destroyed | 1 |
| Remaining resources | 0 |

- [Deployment and State](screenshots/BAM_8.1_state.jpg)
- [Teardown Verification](screenshots/BAM_8.1.jpg)

## 11. Week 9 — Definition of Done

- [x] Week 7 homework linked
- [x] Terraform prerequisite checks
- [x] Separate local-state directory
- [x] All 21 deployment iterations
- [x] Seven iterations per calendar day
- [x] 21 Terraform plans saved
- [x] 21 resource map screenshots
- [x] Deployment evidence table
- [x] Final teardown verified
- [x] BAM 7.5 Jira due date update verified ([Evidence](../lesson4_vpc/screenshots/BAM_7.5_updated.jpg))
- [x] One-resource apply evidence (catch-up deployment)
- [x] Bootstrap plan and remote state verified retrospectively
- [x] Required class network deployment evidence (catch-up)
- [x] BAM 8.1 personalized Terraform VPC
- [x] Terraform Associate 004 Sections 3–4 ([Evidence](screenshots/Udemy_TFCert_Sections3-4.jpg))
- [x] Terraform on AWS Sections 2–3 ([Evidence](screenshots/Udemy_AWSTF_Sections2-3.jpg))
- [x] Maarek SAA Sections 12–13 quizzes ([Section 12](screenshots/Maarek_Section12_quiz.jpg) | [Section 13](screenshots/Maarek_Section13_quiz.jpg))
- [x] Required videos and reading
- [x] Twelve Terraform interview questions written ([Interview Quiz](terraform_interview_DarianGeorge.txt))
- [ ] Confirm remaining Claude prompt references
- [x] Week 9 lesson notes updated
- [x] Security review
- [x] GitHub push
- [ ] Submission to Theo

Note: BAM 8.1 was optional in Week 8 but is mandatory
for Week 9.

<!-- WEEK9 END -->
