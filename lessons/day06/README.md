## Task for Day06

### Using the files from previous task(day05), divide the entire folder structure into seperate files such as
- backend.tf
- provider.tf
- resource-group.tf
- storage-account.tf
- local.tf
- variables.tf
- terraform.tfvars
- output.tf

files are executed in alphabetical order so to avoid that we create dependency:-
1) Implicit dependency - we use storage account we give resource group name from resource group we created
2) Explicit dependency - we define depends_on  (avoid this)
