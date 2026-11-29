# Terraform Warm-up Demo – S3 Bucket

This is our **first Terraform project**.
We’ll create an **S3 Bucket** on AWS with a **random suffix** to keep the name globally unique.

---

## Step-01: Terraform Concepts Covered

* **Terraform Block**
* **Provider Block**
* **Resource Block**
* **Random Resource**
* **Output Block**
* Basic Terraform Commands: `init`, `validate`, `plan`, `apply`, `destroy`

--- 

![Terraform Basic Concepts](../../images/06-01-Terraform-Basics.png)

--- 

![Terraform Execution Flow](../../images/06-02-Terraform-Execution-Flow.png)


---

## Step-02: Project Structure

| File             | Description                                     |
| ---------------- | ----------------------------------------------- |
| `c1-versions.tf` | Defines Terraform and AWS provider requirements |
| `c2-s3bucket.tf` | Contains Random String + S3 Bucket resources    |
| `c3-outputs.tf`  | Declares output values                          |

---

## Step-03: Terraform Manifests
### Note : ~> means only within the version available exa: from 6.0.0 to 6.x.x but wont contain 7.x.x
### c1-versions.tf

```hcl
terraform {
  required_version = ">= 1.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }    
  }
}

provider "aws" {
  region = "us-east-1"
}
```

---

### Note: In docs argument means what we can provide during creation of resource and attribute is what output we get from the resource exa: id number, result number etc
### c2-s3bucket.tf

```hcl
# Resouruce Block: Random String
resource "random_string" "suffix" {
  length  = 6
  upper   = false
  special = false
}

# Resource Block: AWS S3 Bucket
resource "aws_s3_bucket" "demo_bucket" {
  bucket = "devopsdemo-${random_string.suffix.result}"  # must be globally unique
  tags = {
    Name        = "DevOps Demo Bucket"
    Environment = "Dev"
  }  
}
```

---

### c3-outputs.tf

```hcl
# Output Block
output "s3_bucket_name" {
  value = aws_s3_bucket.demo_bucket.bucket
}
```

---

## Step-04: Terraform Commands

```bash
# Initialize Terraform (downloads provider plugins)
terraform init

# Validate configuration
terraform validate

# See execution plan
terraform plan

# We can save the plan in a file, we can pass this exact plan after review in ci so that there should not be any surprises
terraform plan -out=s3planv1
# This plan file is binary not human readable hence to see the plan
terraform show s3planv1

# To see the json version of this plan
terraform show -json s3planv1 > s3planv1.json

# To apply the plan file
terraform apply s3planv1

# Create resources
terraform apply -auto-approve

# Check Output
# You should see the bucket name like:
# s3_bucket_name = devopsdemo-ab12cd

# Verify in AWS Console or using CLI
aws s3 ls | grep devopsdemo

# Destroy resources
terraform destroy -auto-approve
```

---

✅ That’s it! You just created and destroyed your **first AWS resource with Terraform** 

---
