# Get Started with Terraform

Terraform is an infrastructure as code (IaC) tool that lets you define and
provision infrastructure using a consistent, human-readable configuration language.

In this guide, you will:

- Install Terraform on your local machine
- Write a Terraform configuration using the Docker provider
- Initialize, apply, and destroy infrastructure using the core Terraform workflow

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) v1.0.0 or later installed on your local machine
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

## Create a directory and configuration file

Create a new directory for your Terraform configuration and navigate into it.
```shell
$ mkdir terraform-demo
$ cd terraform-demo
```

Create a file named `main.tf` to hold your Terraform configuration.
```shell
$ touch main.tf
```

Add the following configuration to `main.tf`. This configuration uses the
[Docker provider](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs)
to pull an nginx image and run it as a container on your local machine.
```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "training"
  ports {
    internal = 80
    external = 80
  }
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

## Initialize Terraform

Run `terraform init` to initialize the working directory and download the Docker provider.
```shell
$ terraform init
```
```
Initializing the backend...
Initializing provider plugins...
- Finding latest version of kreuzwerker/docker...
- Installing kreuzwerker/docker v3.6.2...
- Installed kreuzwerker/docker v3.6.2 (self-signed, key ID BD080C4571C6104C)
Partner and community providers are signed by their developers.
If you'd like to know more about provider signing, you can read about it here:
https://developer.hashicorp.com/terraform/cli/plugins/signing
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
```
> **Note:** Your output may differ slightly depending on your Terraform and provider versions.

Check the output for errors before proceeding.

## Apply the configuration

Run `terraform apply` to provision the nginx container. Terraform displays an
execution plan describing the resources it will create.
```shell
$ terraform apply
```
```
Terraform used the selected providers to generate the following execution plan.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # docker_container.nginx will be created
  + resource "docker_container" "nginx" {
      + attach                                      = false
      + name                                        = "training"
      + network_mode                                = "bridge"
      + ports {
          + external = 80
          + internal = 80
          + ip       = "0.0.0.0"
          + protocol = "tcp"
        }
    }

  # docker_image.nginx will be created
  + resource "docker_image" "nginx" {
      + id          = (known after apply)
      + image_id    = (known after apply)
      + name        = "nginx:latest"
      + repo_digest = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

docker_image.nginx: Creating...
docker_image.nginx: Creation complete after 3s [id=sha256:c755eb98...nginx:latest]
docker_container.nginx: Creating...
docker_container.nginx: Creation complete after 1s [id=f5790069f987...]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

> **Note:** Your output may differ slightly depending on your Terraform and provider versions.

Type `yes` at the confirmation prompt. Terraform provisions the nginx container
and displays a completion message when the resources are created.

## Destroy the infrastructure

Run `terraform destroy` to remove all resources created by your configuration.
```shell
$ terraform destroy
```
```
docker_image.nginx: Refreshing state... [id=sha256:c755eb98...nginx:latest]
docker_container.nginx: Refreshing state... [id=f5790069f987...]

Terraform used the selected providers to generate the following execution plan.
Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # docker_container.nginx will be destroyed
  - resource "docker_container" "nginx" {
      - name         = "training" -> null
      - network_mode = "bridge" -> null
      - ports {
          - external = 80 -> null
          - internal = 80 -> null
          - ip       = "0.0.0.0" -> null
          - protocol = "tcp" -> null
        }
    }

  # docker_image.nginx will be destroyed
  - resource "docker_image" "nginx" {
      - id          = "sha256:c755eb98...nginx:latest" -> null
      - name        = "nginx:latest" -> null
      - repo_digest = "nginx@sha256:dec7a90b..." -> null
    }

Plan: 0 to add, 0 to change, 2 to destroy.

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

docker_container.nginx: Destroying... [id=f5790069f987...]
docker_container.nginx: Destruction complete after 0s
docker_image.nginx: Destroying... [id=sha256:c755eb98...nginx:latest]
docker_image.nginx: Destruction complete after 0s

Destroy complete! Resources: 2 destroyed.
```

> **Note:** Your output may differ slightly depending on your Terraform and provider versions.

Type `yes` at the confirmation prompt. Terraform destroys all resources and
displays a completion message.

## Next steps

In this guide, you wrote a Terraform configuration, provisioned a Docker container
running nginx, and destroyed those resources — completing the core Terraform
workflow: write, init, apply, destroy.

To continue learning, we recommend:

- [Terraform: Build, Change, and Destroy Infrastructure](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build) — extend this workflow to cloud providers like AWS
- [Terraform Language Documentation](https://developer.hashicorp.com/terraform/language) — deep dive into configuration syntax, variables, and modules
- [Terraform Registry](https://registry.terraform.io/) — explore available providers and modules for any infrastructure platform
```