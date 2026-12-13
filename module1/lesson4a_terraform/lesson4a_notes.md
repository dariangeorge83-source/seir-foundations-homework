
# SEIR Foundations | Lesson 4A Notes

**Student:** Darian George
**Week:** 8
**Date:** December 10, 2026

## 1. What Terraform Did

Terraform allowed me to define and manage AWS
infrastructure using code instead of manually
creating resources through the AWS Management Console.

The terraform init command prepares the working
directory by initializing the backend and downloading
the required providers.

The terraform plan command previews the infrastructure
changes before they are applied, allowing me to
review what Terraform intends to create, modify,
or destroy.

The aws_vpc.app1 resource defines the class VPC
with the CIDR block 10.32.0.0/16 in eu-west-1.

The terraform apply command executes approved
infrastructure changes.

Terraform state maintains the relationship between
the configuration and the actual AWS resources.
Terraform normally stores local state in a
terraform.tfstate file, although remote backends
can also be configured to store state centrally.

During my catch-up verification, the Terraform
state contained eight resources because I had
already progressed into the subsequent lesson.

I verified the original VPC using terraform state
show and confirmed that its VPC ID, CIDR, and tags
matched the AWS Management Console.

## 2. Mistakes I Made

- I progressed into the following lesson before
  submitting my Week 8 homework.

- I initially encountered an expired AWS SSO session
  when running the prerequisite script.

- After renewing the SSO session, I discovered
  that I was authenticated to the wrong AWS account.

- I initially selected the awscli profile, but
  verification showed that saturday was the
  correct profile for the class VPC.

- I encountered a terminal copy-and-paste issue
  that added an extra tilde to the Terraform
  resource address.

- I did not recover the original Terraform apply
  screenshot before expanding the infrastructure.

## 3. How I Resolved the Problems

I used aws configure list-profiles to identify
the available AWS profiles.

I used aws sts get-caller-identity with each
profile to determine which account owned the
class VPC.

I temporarily selected the saturday profile
using the AWS_PROFILE environment variable.

After confirming the correct account, I reran
the prerequisite script and all checks passed.

I corrected the Terraform command containing
the extra character and successfully verified
the existing VPC.

I preserved the existing infrastructure and
state rather than destroying resources to
recreate historical screenshots.

## 4. Commands I Now Know by Heart

| Command | Purpose |
|---|---|
| whoami | Display current username |
| date | Display current date and time |
| pwd | Display current working directory |
| aws --version | Check AWS CLI version |
| aws configure list-profiles | List AWS profiles |
| aws sts get-caller-identity | Verify AWS identity |
| export AWS_PROFILE=saturday | Select AWS profile |
| terraform version | Display Terraform version |
| terraform init | Initialize working directory |
| terraform fmt | Format Terraform configuration |
| terraform validate | Validate configuration |
| terraform plan | Preview infrastructure changes |
| terraform apply | Apply approved changes |
| terraform state list | List managed resources |
| terraform state show | Inspect a managed resource |
| terraform destroy | Remove managed infrastructure |

## 5. Key Lessons Learned

Infrastructure as Code makes infrastructure
repeatable, consistent, and easier to review.

Checking the AWS account and region before making
changes is essential.

A Terraform plan should always be reviewed
before approving an apply or destroy operation.

Terraform state is critical and must be protected.

Separate Terraform working directories help
isolate configurations and their associated state.

Screenshots and documentation should be collected
as each assignment is completed rather than
reconstructed afterward.

## 6. BAM Extra Credit

BAM_8.1 was not attempted during this catch-up
session. The priority was completing the mandatory
requirements while preserving the existing
class infrastructure.

## 7. Additional Terraform Exercises - December 13, 2026

### NAT Gateway and Route Table Configuration

I continued the Terraform networking exercise by configuring
the NAT Gateway and route tables using the following files:

- 4-NAT.tf
- 5-Route.tf

Before deploying the additional resources, I ran
terraform validate and confirmed that the configuration
was valid.

The Terraform plan showed:

- 10 resources to add
- 0 resources to change
- 0 resources to destroy

### Infrastructure Deployment

I successfully deployed the additional resources using
terraform apply.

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
| Total Terraform-managed resources | 18 |

### Network Architecture

- Region: eu-west-1
- VPC CIDR: 10.32.0.0/16
- Availability Zones: eu-west-1a, eu-west-1b, eu-west-1c

| Availability Zone | Public Subnet | Private Subnet |
|---|---|---|
| eu-west-1a | 10.32.1.0/24 | 10.32.11.0/24 |
| eu-west-1b | 10.32.2.0/24 | 10.32.12.0/24 |
| eu-west-1c | 10.32.3.0/24 | 10.32.13.0/24 |

The public route table directed internet-bound traffic
through the Internet Gateway.

The private route table directed internet-bound traffic
through the NAT Gateway located in public subnet A.

### Infrastructure Validation

I used terraform state list to verify that Terraform
managed all 18 expected resources.

I then ran terraform plan again and received:

    No changes. Your infrastructure matches the configuration.

This confirmed that Terraform detected no differences
between the deployed infrastructure and its configuration.

### Infrastructure Teardown

After completing the exercises and collecting the
required evidence, I reviewed the destruction plan.

The plan showed:

    Plan: 0 to add, 0 to change, 18 to destroy.

I then executed terraform destroy and successfully
removed all 18 Terraform-managed lab resources.

The final Terraform state verification returned
a resource count of zero.

The remote-state backend was excluded from the
lab infrastructure destruction plan.

### Additional Lessons Learned

- NAT Gateways allow private resources to initiate
  outbound internet connections.
- Public and private subnets use different routing
  configurations.
- Route table associations determine which routing
  rules apply to each subnet.
- Terraform automatically manages resource dependencies.
- A final Terraform plan helps identify configuration drift.
- NAT Gateways and public IPv4 addresses incur charges
  and should be removed when no longer needed.
- Terraform state files must not be published to GitHub.
- Personal and account information should be redacted
  from public homework screenshots.

### Screenshot Evidence

| Screenshot | Description |
|---|---|
| [Prerequisite Check](screenshots/tf_prereq_check.jpg) | Environment verification |
| [VPC Console](screenshots/tf_vpc_console.jpg) | AWS VPC verification |
| [Initial State](screenshots/tf_current_state.jpg) | Initial eight resources |
| [NAT and Routes Plan](screenshots/tf_nat_routes_plan.jpg) | Ten additional resources planned |
| [NAT and Routes Apply](screenshots/tf_nat_routes_apply.jpg) | Successful deployment |
| [Terraform State](screenshots/tf_nat_routes_state.jpg) | Eighteen managed resources |
| [Final Validation](screenshots/tf_nat_routes_validation.jpg) | No infrastructure changes |
| [Teardown](screenshots/tf_destroy_complete.jpg) | Successful infrastructure destruction |
