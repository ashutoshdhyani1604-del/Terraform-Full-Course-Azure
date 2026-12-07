# Day04 - Terraform State File

## How Terraform update Infrastructure

- Goal is to keep the actual state same as the desired state
- The actual state resides inside a file called statefile
  
<img width="618" alt="image" src="https://github.com/user-attachments/assets/66582b79-fd7f-41b7-b287-974319bef8d8" />

## State file best practices

<img width="587" alt="image" src="https://github.com/user-attachments/assets/7e0b774f-bf83-4576-b8e8-618ee248f8f7" />

## Assignment for day04

- Create Azure resources such as resource group and storage account using a remote backend
<img width="497" height="210" alt="image" src="https://github.com/user-attachments/assets/47c7695d-f1ef-4897-98de-6c2d27e1e5f5" />
Think of it like a cupboard with drawers.

What backend.sh built (the cupboard)

Resource group tfstate-day04: the folder in Azure that holds everything.
Storage account day0431127: the cupboard itself.
Container tfstate: a drawer inside the cupboard.

All of that is just empty storage. Nothing is inside yet.

What this code block does (the instruction to Terraform)

By default, Terraform keeps a file called terraform.tfstate on your own machine. This file is Terraform's memory. It records what it has already created in Azure, so next time it knows "the storage account already exists, don't create it again; the tag changed, so update it."

Keeping that file only on your VM is risky:

If the VM is deleted, Terraform forgets everything.
Teammates can't share it.
Two people running apply at once can corrupt it.

So the backend "azurerm" block says: "Don't keep your memory file locally. Store it in Azure Storage instead." It tells Terraform exactly where:

Line	Meaning
resource_group_name	which folder
storage_account_name	which cupboard
container_name	which drawer
key	the file name inside the drawer

What is key?

key is just the name of the state file that will be saved in the container. It doesn't come from anywhere. You choose it yourself. Here it is dev.terraform.tfstate, so the file will appear in the tfstate container with that name.

Why is a name needed? Because one container can hold many state files. For example:

dev.terraform.tfstate for the dev environment
prod.terraform.tfstate for production
project2.terraform.tfstate for another project

Each gets its own file, so they don't overwrite each other.

The full flow

backend.sh creates the empty cupboard and drawer in Azure.
terraform init reads the backend block and connects to that drawer.
terraform apply creates your resources and saves the memory file as dev.terraform.tfstate in the drawer.
Next time you run Terraform, from any machine, it reads that file first and knows the current situation.

One important note: Terraform can't create its own backend, because it needs the storage to exist before it starts. That is the reason the .sh script is separate. The storage account name in this block (day0431127) must match what the script actually created, so double check it against the script's output.

## State Locking 
State locking is a "Do Not Disturb" sign on the state file.

The problem it solves

Imagine the dev.terraform.tfstate file is a shared notebook where Terraform writes down everything it has built. Now two people (or two pipelines) run terraform apply at the same moment:

Both read the notebook.
Both make changes in Azure.
Both write back to the notebook at the same time.

The result is a messed-up notebook. It no longer matches what really exists in Azure, and you can end up with duplicate resources, missing records, or a corrupted state file. That is hard to repair.

What locking does

Before Terraform does anything that could change the state (plan, apply, destroy), it locks the file. While it is locked:

Only one person's run can go ahead.
If someone else tries, Terraform stops and says something like "Error acquiring the state lock. Lock Info: ID, Who, Created..."
When the first run finishes, the lock is released automatically and the next person can go.

It works like a bathroom door: occupied means wait your turn.

How it works with Azure Storage

You don't need to set anything up. The azurerm backend does locking automatically using a feature of Azure Blob Storage called a lease. When Terraform starts, it takes a lease on the dev.terraform.tfstate blob (like putting a lock on that one file). When it finishes, it releases it. This is one of the reasons to use Azure Storage as a backend instead of a local file: a local file has no locking at all.
