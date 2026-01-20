# Terraform 
What is Terraform?
Terraform is an Infrastructure as Code tool that allows us to define, provision, and manage infrastructure using declarative configuration files instead of manual steps.

Using Terraform, we describe what infrastructure we want—such as servers, networks, databases, or Kubernetes clusters—and Terraform automatically figures out how to create or update it across cloud providers like AWS, Azure, or GCP.

It maintains a state file to track real infrastructure, supports planning changes before applying them, and ensures consistency, version control, and repeatability.
Terraform is widely used to automate cloud infrastructure, enable faster deployments, reduce configuration drift, and manage scalable, production-grade systems reliably.

**Terraform State File** —\> Terraform by default store state file in local, but we need to declare below block for storing in remote state(we dont want it to get corrupted ,deleted etc). Terraform state backend in S3 and locking in DynamoDB  for AWS.

**Why we need state locking?**  
Answer: So that 2 changes can’t be applied at the same time, leading to corruption of the file.  
Only **ONE** `terraform apply` or `terraform plan` runs at a time.  
Others must wait.

S3 → stores state  
DynamoDB → prevents concurrent state edits 

Both are needed for safe operations.

terraform {  
  backend "s3" {  
    bucket \= "my-org-tf-state"  
    key    \= "infra/prod/terraform.tfstate"  
    region \= "ap-south-1"  
    dynamodb\_table \= "tf-locks"  
  }  
}

**For Terraform Cloud or Backened , we dont need to define backend** 

terraform {  
  backend "remote" {  
    hostname     \= "TFE\_HOSTNAME"  
    organization \= "ORG\_NAME"

    workspaces {  
      name \= "WORKSPACE\_NAME"  
    }  
  }  
}

Explanation for interview-\>

In our Terraform setup, we use an **S3 backend (remote)** to store the state file because it provides durability, encryption, versioning, and easy central access for all team members and CI pipelines.

However, S3 alone does **not** support concurrency control. If two users or pipelines run Terraform simultaneously, the state file can get corrupted.

To solve this, we use **DynamoDB for state locking**. Whenever Terraform runs, it creates a lock record in the DynamoDB table. As long as that lock exists, all other Terraform executions are blocked. This prevents race conditions and ensures only one process modifies the state at a time.

Together, S3 \+ DynamoDB give us reliable storage, automatic versioning, strong consistency, safe collaboration, and fully controlled Terraform workflows across multiple environments

**Ques-\>What to do if state file is deleted by mistake ?**  
**Answer-\>**  If the Terraform state file is deleted, we restore it from the backend’s version history.  
For S3 we recover the exact previous version from S3 versioning; for Terraform Cloud/TFE we restore a previous state snapshot

**Question : What if the state file is deleted AND no version exists?**  
**Answer :** Use terraform import and add resource definition in file 

terraform import aws\_instance.web i-0abcd1234

Also, analyze the incident, implement preventive and educate members on best practices to avoid similar incidents in the future.

**Question: What are some best practices to manage terraform state file?**

**Answer:**  Never  store **.tfstate** file **on local , use remote backend  \-\>**

**Use:**

* **AWS S3 \+ DynamoDB**  
* **Terraform Cloud/Enterprise**  
* **GCS Buckets**  
* **Azure Blob Storage \-\> Azure blob provides both**   
* **Consul**

**This ensures:**

* **safe collaboration**  
* **central storage**  
* **automatic versioning**  
* **locking support**

**Enable Versioning on State Storage**

**If using S3, GCS, Azure → turn on versioning/snapshots.**

**Benefits:**

* **You can restore previous states**

* **Deleted/corrupted state can be recovered**

* **Safe rollback**

## **Use State Locking** 

**To avoid concurrent state corruption:**

* **S3 → use DynamoDB**  
* **GCS → locking built-in**  
* **TFE/TFC → locking built-in**  
* **Azure → handles concurrency**  
* **Consul → native locking**

**This prevents two pipelines or engineers from running apply at the same time.**

**Enable Encryption (Security Best Practice)**

State contains sensitive information:

* passwords  
* secrets  
* ARNs  
* resource names  
* database connection strings  
* KMS keys  
* IAM policies

So:

* S3 → enable SSE-KMS  
* Azure/GCS → default encryption  
* TFC/TFE → encrypted at rest automatically

**Don’t Commit State File to Git**  
   
Never commit these files:

terraform.tfstate  
Terraform.tfstate.backup

\#Add them to `.gitignore`.

## **Use Workspaces or Separate State Files Per Environment**

Never use one state for all environments.

Use separate states for:

* dev

* qa / uat

* stage

* prod

or even:

* per microservice

* per module

* per region

This avoids blast-radius issues.

**Ques: What is Blast Radius?**

 **Blast radius \= how much damage one mistake can cause.**

If your Terraform state is too big, then:

* one wrong `terraform apply`

* or one bug in code

* or one pipeline failure

…can impact MANY resources at once.

This “area of impact” \= blast radius.

**Blast radius refers to the scope of resources that can be affected by a single Terraform state file.**

**Smaller state files \= smaller blast radius \= safer changes.**

**Question:How to create less blast radius ?**

**Answer: Avoid : Case 1: One single huge state file**

If one misconfigured resource breaks during apply → whole infra may be affected.

If the state corrupts → full environment gets stuck.

This is a high blast radius.

**Case 2: Split state per module/environment**

Example:

* `network` state → VPC, subnets  
* `eks` state → nodes, addons  
* `database` state → RDS  
* `apps` state → services, Lambdas

Now even if:

* “apps” apply fails → DB and VPC are untouched  
* state gets corrupted → only that part is impacted  
* import is needed → only for that module

**This is a small blast radius, which is safe and recommended.**

**Interview Answer:**

**Blast radius means how many resources can be impacted by a single Terraform state or apply operation.**

**To reduce blast radius, we split infrastructure into multiple smaller Terraform states—like network, compute, database, and application.**

**This reduces risk, makes deployments safer, and prevents entire environments from breaking due to a single issue.**

**Question** : Team is going multi cloud , team is adopting a multicloud strategy and you need to manage resources on both AWS and Azure using terraform so how do you structure your terraform code to handle this?

**Answer**: Set up provider configurations for both AWS and Azure in separate blocks

provider "aws" {

  region \= var.aws\_region

}

provider "azurerm" {

  features {}

  subscription\_id \= var.azure\_subscription\_id

  client\_id       \= var.azure\_client\_id

  client\_secret   \= var.azure\_client\_secret

  tenant\_id       \= var.azure\_tenant\_id

}

2\. Create Terraform code with separate modules for AWS and Azure resources.

**Question: There are some bash scripts that you want to run after creating your resources with terraform so how would you achieve this**

**Answer:**  We can generally use local exec and remote exec for same 

1\. Use `local-exec` provisioner \+ `null_resource`

This is the most common approach for running scripts *after* resources are created.

Local exec executes a bash script *after* terraform creates the resource. Works for **configuration**, **hooks**, **post-deployment tasks**, etc.

resource "aws\_instance" "vm" {

  ami           \= "ami-123456"

  instance\_type \= "t2.micro"

}

resource "null\_resource" "post\_creation\_script" {

  depends\_on \= \[

    aws\_instance.vm

  \]

  provisioner "local-exec" {

    command \= "bash scripts/post\_create.sh ${aws\_instance.vm.public\_ip}"

  }

}

2\. **Remote-exec Provisioner** 

If the script must run **inside** a virtual machine:

resource "aws\_instance" "vm" {

  ami           \= "ami-123456"

  instance\_type \= "t2.micro"

  provisioner "remote-exec" {

    inline \= \[

      "sudo yum install \-y nginx",

      "bash /tmp/configure\_app.sh"

    \]

    connection {

      type        \= "ssh"

      user        \= "ec2-user"

      private\_key \= file("key.pem")

      host        \= self.public\_ip

    }

  }

}

**To run bash scripts after creating resources in Terraform, the recommended approach is to use a `null_resource` with a `local-exec` provisioner and a `depends_on` block. This ensures the script runs only after the resources are created.**

**In production environments, we usually avoid provisioners and instead trigger post-deployment scripts through CI/CD pipelines, using Terraform outputs to pass resource information. If the script needs to run inside the instance, we use user data, remote-exec, or AWS SSM. This provides clean separation of concerns, avoids state churn, and makes deployments more reliable.**

**Question: How do you manage secrets and sensitive data in Terraform?**

**Answer:** In production, I follow a *Z**ero-Secret-in-Terraform*** **principle**. Terraform is an infrastructure orchestrator, not a secret manager, so secrets should never be stored in code, variables, or state.

I use a remote backend with encryption for storing state, and external secret managers (Vault, AWS Secrets Manager, SSM Parameter Store, GCP Secret Manager, or Azure Key Vault) for retrieving secrets dynamically at runtime.

I treat secrets as *ephemeral*, use dynamic secrets wherever possible, and ensure Terraform never persists these values into the state file by using lifecycle rules, environment variables, CI/CD secret stores, and data-source reads instead of hardcoded variables

1. ## Principle: Terraform must never store or generate long-term secrets

Terraform state file (`terraform.tfstate`) stores everything, even if marked `sensitive = true`.  
 So long-term passwords should never be created or stored via Terraform.

2. Store secrets in a dedicated Secret Manager (Industry Best Practice)

Terraform integrates with:

* ### HashiCorp Vault \-\> Dynamic secrets → auto-expire → never stored in state

* ### AWS Secrets Manager \-\> Versioned, encrypted, KMS-backed

* ### AWS Systems Manager Parameter Store (SecureString)

* ### GCP Secret Manager

* ###  Azure Key Vault

**AWS Secret Manager →**

data "aws\_secretsmanager\_secret\_version" "db\_pass" {  
  secret\_id \= "prod/db/password"  
}

3. #  **Use remote backends with encryption (S3, GCS, Terraform Cloud)**

	backend "s3" {  
  bucket         \= "tf-state-prod"  
  key            \= "backend/state.tfstate"  
  encrypt        \= true  
  kms\_key\_id     \= "alias/terraform-kms"  
  dynamodb\_table \= "tf-locks"  
}

4. Prevent secrets from entering state 

Method A: `lifecycle.ignore_changes`

`resource "aws_db_instance" "db" {`

  `password = data.aws_secretsmanager_secret_version.db_pass.secret_string`

  `lifecycle {`

    `ignore_changes = [password]`

  `}`

`}`

`Terraform won’t track or re-store password updates → keeps them out of the state.`

`======`

### **`Method B: Use ephemeral environment variables`**

`export TF_VAR_db_password=$(aws ssm get-parameter ...)`

`CI/CD pipelines (Jenkins, GitHub Actions, GitLab) inject secrets dynamically.`

`Secrets never touch code, repo, or state.`

### **`Method C: Use vault provider dynamic secrets`**

`data "vault_database_creds" "app" {`

  `name = "prod-db-role"`

`}`

`Vault rotates credentials automatically and Terraform never stores them.`

5. Encryption in Transit \+ RBAC

**What does Encrytion in transit \+ RBAC Means ?**  
**Implementing Encryption in Transit and Role-Based Access Control (RBAC) in infrastructure managed by Terraform involves configuring both the cloud resources themselves and the Terraform execution environment.** 

**Encryption in Transit with Terraform**

**Encryption in transit is primarily achieved by configuring cloud resources to use secure protocols like TLS (Transport Layer Security). Terraform code defines these settings within the resource configurations.** 

**Common Implementation Patterns**

* **Managed Services: Cloud providers often offer simple flags to enable in-transit encryption for services like databases or storage backends.**  
  * **Example (AWS ElastiCache Redis): The `aws_elasticache_cluster` resource uses the `transit_encryption_enabled` argument.**

  resource "aws\_elasticache\_cluster" "secure\_redis" {

  \# ... other configurations ...

    engine                 \= "redis"

    transit\_encryption\_enabled \= true \# Ensures data is encrypted in transit

    \# ... other configurations ...**}**


* **Secrets Management: Sensitive data should never be hardcoded. Use tools like [HashiCorp Vault](https://developer.hashicorp.com/vault) or cloud-specific services (e.g., AWS Secrets Manager, Azure Key Vault) to manage secrets.**  
  * **Terraform interacts with these services via their respective providers to retrieve secrets at runtime, ensuring they are protected during transfer (often using TLS).** 


**RBAC with Terraform**

RBAC in the context of Terraform can refer to controlling who can run Terraform and what infrastructure permissions Terraform itself has. 

1\. Controlling User Access to Terraform

* Terraform Cloud/Enterprise & HCP: These commercial platforms have built-in RBAC systems that manage user permissions to workspaces, sensitive data (like state files), and operations. Access is logged and audited.  
* Self-hosted Remote State: When using remote state backends like AWS S3 or Azure Blob Storage, use cloud-native IAM policies to restrict access to the state files, which often contain sensitive data in a snapshot form. 

2\. Defining Cloud RBAC with Terraform

Terraform is an infrastructure-as-code tool, meaning it can provision and manage the RBAC policies within the target cloud environment itself. This allows you to enforce the principle of least privilege. 

**Example (AWS IAM): Similarly, you define IAM policies and attach them to users, groups, or roles using the `aws_iam_*` resources.**

resource "aws\_iam\_user" "lb" {

  name \= "load-balancer"

}

resource "aws\_iam\_policy" "lb\_policy" {

  name        \= "lb\_access\_policy"

  policy \= jsonencode({

    Version \= "2012-10-17"

    Statement \= \[

      {

        Action \= \[

          "ec2:Describe\*",

          "ec2:AttachNetworkInterface",

          \# ... specific required permissions ...

        \]

        Effect   \= "Allow"

        Resource \= "\*"

      },

    \]

  })

}

resource "aws\_iam\_user\_policy\_attachment" "lb\_attach" {

  user       \= aws\_iam\_user.lb.name

  policy\_arn \= aws\_iam\_policy.lb\_policy.arn

}

Question: **You have a RDS Database and EC2 instance. EC2 should be created before RDS, How can you specify dependencies between resources in Terraform?**

In Terraform, you can specify dependencies between resources using the `depends_on` attribute within resource blocks. By including this attribute, you define an explicit ordering of resource creation and ensure that one resource is created before another. This helps manage dependencies when one resource relies on the existence or configuration of another resource.

**Question : You have 20 servers created through Terraform but you want to delete one of them. Is it possible to destroy a single resource out of multiple resources using Terraform?**

**Answer:** Yes, it is possible. We can use the terraform destroy \-target command followed by the resource type and name to destroy a specific resource.

Here's an example:

terraform destroy \-target=aws\_instance.my\_instance

In this example, only the AWS instance named `my_instance` would be destroyed, leaving other resources managed by Terraform intact.

# Structure in My project 

“Even though we had environment folders, the folder structure was not being used for execution.  
 The workspace was deciding which configuration to execute.

This caused deployments to behave differently based on the active workspace, because all environments were defined in the same Terraform configuration directory, and the logic was split using `terraform.workspace` based conditions.

This led to:

* hidden environment logic

* higher blast radius risk

* accidental production changes

Later we adopted a more robust pattern:  
 **separate per-environment folders with separate state backends**, while still using workspaces only for segmenting logical components inside the same environment.”

# **Important Terms/Concepts**

## 1\. Provider \-\>A provider is a plugin that tells Terraform how to interact with a specific platform (AWS, Azure, GCP, Kubernetes, GitHub, etc.).

It exposes:

* resource types

* data sources

* authentication

* API operations

provider "aws" {  
  region \= "ap-south-1"  
}

\#Note \-\> Without provider , terraform cannot create infrastructure.

## 2\. Resource

**A resource is the actual infrastructure Terraform creates or manages.**

Examples:

* EC2 instance

* S3 bucket

* IAM role

* VPC

* RDS  
    
  resource "aws\_s3\_bucket" "mybucket" {  
    bucket \= "prod-bucket"  
  }

Note : Resources \= **Create/Update/Delete** infrastructure.

## 3\. Data Source \-\>Data sources allow Terraform to read information from existing infrastructure.  They do NOT create anything. They fetch.

Examples:

* Fetch AMI ID

* Fetch VPC ID

* Fetch secrets from SSM

* Fetch existing IAM user

data "aws\_ami" "ubuntu" {  
  most\_recent \= true  
  owners      \= \["099720109477"\]  
}

\#Note: Dynamic Values need to be fetched.

## 4.Module \-\>

 A module is a reusable, self-contained group of resources.  
 It is like a function in programming.

Types:

* Root module

* Child module

* Public module (Terraform Registry)  
    
  module "vpc" {  
    source \= "./modules/vpc"  
    cidr   \= "10.0.0.0/16"  
  }  
    
  \#Note \-Modules \= Best practice for **reusability, DRY, team standardization**.


  ## 5\. Provisioner (LAST OPTION):

	Provisioners run scripts on a resource after creation (shell, Ansible, remote-exec).  
They are NOT recommended and should be used only when no alternative exists.

There are 2 types \- local and remote provisioner.

		provisioner "remote-exec" {  
  inline \= \["sudo apt update"\]  
}

Why discouraged?

* Breaks idempotency

* Hard to debug

* Better done via cloud-init, user-data, docker, config management


6. ## Variable

Variables make Terraform reusable and dynamic.

variable "env" {

  default \= "dev"

}

**Passed via:**

* **tfvars file**

* **environment variables**

* **CLI**

## 7\. Output

Outputs expose values after Terraform apply.  
 Useful for passing to other modules or CI/CD pipelines**.**

**output "instance\_ip" {**

  **value \= aws\_instance.web.public\_ip**

**}**

## 8\. Locals

Locals store computed values to avoid repetition inside code.

locals {

  common\_tags \= {

    environment \= var.env

    owner       \= "SRE"

  }

}

**Use Case:**

* **Tagging**

* **Common naming**

* **Computations**

**Note \-\> Terraform variables are used for dynamic inputs that can be changed at runtime, while local values (locals) are for defining reusable, computed expressions that are fixed during a single Terraform run**

## 9\. Backend

Backend decides where Terraform stores its state file.  
 Examples:

* local (default)

* S3

* GCS

* Consul

* Terraform Cloud

backend "s3" {

  bucket         \= "tf-state-prod"

  key            \= "app/terraform.tfstate"

  region         \= "ap-south-1"

}

Backends enable:

* State locking

* Remote collaboration

* Encryption

## 10\. State

**Terraform state tracks the real-world infrastructure and maps it to Terraform configuration.**

State contains:

* Resource IDs

* Dependencies

* Attributes

* Sensitive data (passwords, keys)

Important because:

* Terraform uses it to calculate changes (plan)

* Required for destroy

* Required for drift detection

  

#




