# Terraform AWS Custom VPC Module

This Terraform module creates an AWS VPC using the official
`terraform-aws-modules/vpc/aws` module.

## Usage

```hcl
provider "aws" {
  region = "us-east-1"
}

module "custom_vpc" {
  source = "awsdevops7779/custom-vpc/aws"

  vpc_name        = "my-vpc"
  vpc_cidr        = "10.0.0.0/16"
  public_subnets  = ["10.0.0.0/24"]
  private_subnets = ["10.0.1.0/24"]
}
