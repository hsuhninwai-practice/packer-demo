<<<<<<< HEAD
# Packer AMI README

This README documents the Packer AMI configuration in this directory. For the original short build instructions, see [README.md](./README.md).

For the Terraform project that uses the AMI and EC2 instances, see the [project README](../README.md) and [Terraform-specific README](../README.terraform.md).

## Packer Files

| File | Purpose |
|---|---|
| `aws_linux_image.pkr.hcl` | Amazon EBS builder and Ubuntu source AMI |
| `variables.pkr.hcl` | Packer variable declarations |
| `variables.pkrvars.hcl` | Example variable values |

## Template Behavior

The template:

- Builds from the latest Ubuntu 24.04 Noble AMI owned by Canonical.
- Launches a temporary EC2 builder as `t2.small` by default.
- Uses SSH and the `ubuntu` login.
- Waits ten seconds after boot.
- Removes `amazon-ssm-agent` using Snap.
- Publishes an AMI named `<owner>-ubuntu-no-ssm-agent-<timestamp>`.

The `ami_groups = ["all"]` line is commented out, so the AMI is private unless it is changed explicitly.

## Build

```bash
cd amis
packer init .
packer validate -var-file="variables.pkrvars.hcl" .
packer build -var-file="variables.pkrvars.hcl" .
```

## Variables

`owner`, `aws_region`, and `aws_instance_type` are declared in `variables.pkr.hcl`. Example values are stored in `variables.pkrvars.hcl`.

Override them from the command line if needed:

```bash
packer build \
  -var="owner=my-owner" \
  -var="aws_region=us-east-1" \
  -var="aws_instance_type=t3.micro" \
  .
```

## Source AMI Alternatives

The active source pattern is:

```text
ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*
```

The template also contains commented patterns for Ubuntu 20.04 and 18.04. See `aws_linux_image.pkr.hcl` for those examples.
=======
# packer-demo
>>>>>>> 60cc8145f52133601a6a965712baaf9c349e0826
