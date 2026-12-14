# devops-project-1

Phase 2 of my DevOps project: the `Jenkinsfile` and the Terraform in `infra/` that the Jenkins pipeline runs to build the application environment on AWS (VPC, security groups, EC2, RDS MySQL, load balancer, ACM certificate and Route 53 record) for a Python Flask REST API. Phase 1, the Terraform that builds the Jenkins server itself, is in [rahulwagh/terraform-jenkins](https://github.com/rahulwagh/terraform-jenkins).

- **Step-by-step write-up:** https://jhooq.com/devops-project-terraform-jenkins-aws-flask-rest-api/
- **Video:** https://youtu.be/otQqd7GRVK0

## Layout

- `Jenkinsfile` - the pipeline: checkout, `terraform init`, `plan`, `apply` or `destroy`.
- `infra/` - `main.tf` with the modules `networking`, `security-groups`, `ec2`, `rds`, `load-balancer`, `load-balancer-target-group`, `hosted-zone`, `certificate-manager`, `s3`, plus `template/` and `terraform.tfvars`.

Change the S3 backend bucket, the domain and the key pair to your own first; the write-up lists every value. This creates billable AWS resources.

## Free tools for the networking part

- [VPC Subnet Planner](https://jhooq.com/tools/vpc-subnet-planner/) - plan the VPC range and the subnets per zone, check them against the ranges you already use, export Terraform.
- [CIDR Calculator](https://jhooq.com/tools/cidr-calculator/) - usable hosts per cloud, IP range to CIDR, overlap, merge and split.
- All my Terraform tutorials: https://jhooq.com/terraform-index/

Built by [Rahul Wagh](https://jhooq.com/about/) - [YouTube](https://www.youtube.com/@RahulWagh).
