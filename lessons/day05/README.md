## Task for Day05

- Using the files created in the previous task (day04), update them to use variables below
- Add an input variable named "environment" and set the default value to "staging"
- Create the terraform.tfvars file and set the environment value to demo
- Test the variable precedence by passing the variables in different ways: tfvars file, environment variables, default, etc.
- Create a local variable with a tag called common_tags with values as env=dev, lob=banking, stage=alpha, and use the local variable in the tags section of main.tf
- Create an output variable to print the storage account name

## Multiple ways to pass value to variable

Terraform lets you pass a value to a variable in several ways. If the same variable is set in more than one place, the one **lower in this list wins** (lowest priority first):

1. **Default value** in the variable block. This has the lowest priority and is used only if nothing else sets the value.
   ```hcl
   variable "environment" {
     type        = string
     description = "the env type"
     default     = "staging"
   }
   ```
2. **Environment variable** named `TF_VAR_<name>`:
   ```bash
   export TF_VAR_environment="test"
   ```
3. **`terraform.tfvars`** file (and `terraform.tfvars.json`), loaded automatically:
   ```hcl
   environment = "demo"
   ```
4. **`*.auto.tfvars`** files (for example `prod.auto.tfvars`), also loaded automatically, in alphabetical order.
5. **Command line `-var` or `-var-file`**. This has the highest priority:
   ```bash
   terraform apply -var="environment=dev"
   terraform apply -var-file="prod.tfvars"
   ```

If you use several `-var` / `-var-file` options, the last one on the command line wins.

**What I changed in your notes**

- **Command syntax:** it is `terraform apply -var="environment=dev"`, not `tf apply -var=environment=dev`. The command is `terraform`, and the value goes in quotes after `-var=`.
- **Missing methods:** you skipped environment variables (`TF_VAR_...`) and `*.auto.tfvars`, which sit between the default and the command line.
- **Wording:** "Highest priority" is correct for `-var`, but `-var-file` has the same level.

**Example with your values**

If all three of your methods are used together:

- default = `staging`
- `terraform.tfvars` = `demo`
- `terraform apply -var="environment=dev"`

The result is **`dev`**. Remove the `-var` and it becomes `demo`. Remove the tfvars file as well and it becomes `staging`.

**Quick memory trick:** the closer a value is to you at the moment you run the command, the stronger it is. A typed command beats a file, and a file beats the built-in default.





##Local
similar to variable but this is not used much 
