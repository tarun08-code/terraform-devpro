# Terraform AWS S3 Infrastructure Project

## Project Overview

This project demonstrates how to provision cloud infrastructure using **Terraform** on AWS.

Instead of manually creating resources in the AWS console, Terraform allows infrastructure to be defined as code and deployed automatically.

In this project, Terraform is used to create and configure an **AWS S3 bucket** with:

* Bucket creation
* Versioning enabled
* Public access blocked
* Output values for bucket name

This project demonstrates the basic Terraform workflow used by DevOps engineers in real cloud environments.

---

# Technologies Used

* Terraform
* AWS CLI
* Amazon S3
* Infrastructure as Code (IaC)
* Git & GitHub
* Ubuntu (WSL)

---

# Terraform Concepts Used

This project demonstrates the following Terraform concepts:

* Terraform Providers
* Terraform Resources
* Terraform State
* Terraform Outputs
* Infrastructure as Code
* Terraform CLI workflow

---

# Project Architecture

Terraform connects to AWS using the AWS provider and provisions infrastructure automatically.

Workflow:

Developer → Terraform CLI → AWS Provider → AWS Infrastructure

---

# Project File Structure

```
terraform-aws-s3-infrastructure
│
├── main.tf
├── versions3.tf
├── publicaccess.tf
├── output.tf
├── README.md
```

### main.tf

Contains:

* Terraform provider configuration
* AWS S3 bucket resource

Example:

```
resource "aws_s3_bucket" "demo_bucket" {
  bucket = "dinesh-terraform-demo-bucket"

  tags = {
    Name = "TerraformDemo"
  }
}
```

---

### versions3.tf

Enables versioning on the S3 bucket.

Versioning helps track multiple versions of objects stored in the bucket.

Example:

```
resource "aws_s3_bucket_versioning" "versioning" {
  bucket = aws_s3_bucket.demo_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

---

### publicaccess.tf

Blocks all public access to the S3 bucket.

This improves security by preventing accidental exposure of data.

Example:

```
resource "aws_s3_bucket_public_access_block" "block_public" {
  bucket = aws_s3_bucket.demo_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

---

### output.tf

Displays output values after Terraform creates infrastructure.

Example:

```
output "bucket_name" {
  value = aws_s3_bucket.demo_bucket.bucket
}
```

When Terraform finishes deployment, it prints the bucket name.

---

# Terraform Workflow

Terraform follows a simple workflow when deploying infrastructure.

### Step 1 – Initialize Terraform

```
terraform init
```

This downloads required provider plugins and prepares Terraform for execution.

---

### Step 2 – Validate Configuration

```
terraform validate
```

Checks whether the Terraform configuration files are syntactically correct.

---

### Step 3 – Preview Infrastructure Changes

```
terraform plan
```

Displays what resources Terraform will create.

Example output:

```
Plan: 3 to add, 0 to change, 0 to destroy
```

---

### Step 4 – Apply Infrastructure

```
terraform apply
```

Terraform provisions the infrastructure in AWS.

Example result:

```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

---

# Resources Created

Terraform creates the following AWS resources:

1. S3 Bucket
2. S3 Bucket Versioning
3. S3 Public Access Block

---

# Output

Terraform prints the bucket name after successful deployment.

Example:

```
bucket_name = "dinesh-terraform-demo-bucket-12345nbfsdfbsdmnf"
```

---

# Screenshots

### Terraform Validate

![alt text](<screenshots/Screenshot 2026-03-06 192625.png>)

### Terraform Plan

![alt text](<screenshots/Screenshot 2026-03-06 192651.png>)

### Terraform Apply

![alt text](<screenshots/Screenshot 2026-03-06 192643.png>)

### Terraform Output

![alt text](<screenshots/Screenshot 2026-03-06 193201.png>)

---

![alt text](<screenshots/Screenshot 2026-03-06 193352.png>)

![alt text](<screenshots/Screenshot 2026-03-06 193016.png>)

![alt text](<screenshots/Screenshot 2026-03-06 192852.png>)

![alt text](<screenshots/Screenshot 2026-03-06 192610.png>)

# Prerequisites

Before running this project ensure the following are installed:

* Terraform
* AWS CLI
* AWS Account
* Configured AWS credentials

Configure AWS credentials:

```
aws configure
```

---

# How to Run This Project

Clone the repository

```
git clone https://github.com/yourusername/terraform-aws-s3-infrastructure.git
```

Navigate to the project

```
cd terraform-aws-s3-infrastructure
```

Initialize Terraform

```
terraform init
```

Preview infrastructure

```
terraform plan
```

Deploy infrastructure

```
terraform apply
```

---

# Destroy Infrastructure

To remove resources created by Terraform:

```
terraform destroy
```

---

# Key Learnings

This project helped understand:

* Infrastructure as Code
* Terraform resource provisioning
* AWS infrastructure automation
* Terraform CLI workflow
* Terraform state management
* Debugging IAM permission issues

---

# Future Improvements

Possible improvements for this project include:

* Adding Terraform modules
* Deploying EC2 infrastructure
* Storing Terraform state remotely in S3
* Integrating Terraform with CI/CD pipelines
