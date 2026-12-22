Terraform HW notes

7.4 Class VPC

| Date (local) | Time zone | Region | VPC ID | CIDR | Terraform version | AWS provider version | `apply` result | Screenshots |
|--------------|-----------|--------|--------|------|-------------------|----------------------|----------------|-------------|
| 2026-12-12 | America/Chicago | eu-west-1 | vpc-037731c1150cfdaee | 10.32.0.0/16 | 1.17.3 | 3.76.1 | Apply complete! Resources: 1 added | `screenshots/tf_apply.jpg`, `screenshots/tf_vpc_console.jpg` |



8.6 Class 5 Lab

| Date (local) | Time zone | Bucket name (account number blurred) | State key | VPC ID | NAT gateway ID | Resources added (8.4) | Resources destroyed (8.5) | Screenshots |
|--------------|-----------|--------------------------------------|-----------|--------|----------------|-----------------------|---------------------------|-------------|
| 2026-12-12 | America/Chicago | seir-tfstate-XXXXXXXXXXXX-tfroscoe0713 | class5/terraform.tfstate | vpc-037731c1150cfdaee | nat-08df85e3e686d67be | 17 | 18 | `tf_bootstrap.jpg`, `tf_migrate.jpg`, `tf_network_apply.jpg`, `tf_network_console.jpg`, `tf_destroy.jpg` |





Made a mistake and removed the bootstrap folder within the Terraform folder tree before doing a "terraform destroy". This occurred because I didn't follow the directions in the runbook and set the incorrect region, VPC CIDR and VPC name, causing me to prematurely delete it. Did the same with the A-backend file and corrupted the data, causing a migration state failure. Had to restart the entire lab over.

Errors with the variable names in the .tfvars file are just because of the editor, not Terraform itself. The file was still called in the create_s3.tf file. 

The first time I tried using the head-object command, content length of the folder was 2233 bytes. The second I used it after properly applying the two changes of the outputs file, it showed 2400 bytes. This explains the versioning of buckets since it's adding objects whenever there are new changes. This also let's me know that it's good to un-comment the outputs before plan and apply everything so that all code can be configured together.

core_network_arn            = ""
odb_network_arn             = ""
(Why did I have to add in these two?)

'terraform show network.tfplan' shows the entire configuration of the network resources that's ready to be applied to the Terraform state file. 

'terraform show -no-color network.tfplan > networktfplan.txt' sends the network Terrqaform plan to a .txt file without color codes.

Had to change all argument values in the 5-Route.tf file to null because of the provider version used in the old class code. This was a bug that caused me to move the files to a backup folder in the tree while I destroyed the seventeen resources that were created. 

TERRAFORM APPLY
After initializing the directory with 'terraform init' and validating the configuration with 'terraform validate', I used the 'terraform plan' command. This compares the resources I chose when writing the code to the provider (AWS) version I selected when creating the 0-Auth.tf file. This is possible via the 'aws configure' command that was checked during the 'check.sh' scripts' run to ensure I had the proper credentials for my AWS account. Once the plan was completed and I saw all the resources, I used 'terraform apply'. This executed the plan and created the resource configuration which now lives in the Terraform state file. After the configuration was complete, Terraform showed the number of resources added, changed, and destroyed, in this case being one added.



My own VPC (BAM_8.1):

the VPC's ID and CIDR,  (10.197.0.0/16, vpc-08ee8410922263b71)
where Terraform shows the Owner tag coming from default_tags,      (terraform state show aws_vpc.mine, owner shows in tags_all, variables file calls the variable to the tag in other file)
2 to 3 sentences on why a separate folder keeps the class VPC safe.





21 runs:

| Run | Date (local) | Terraform resource | `Name` tag | VPC CIDR | Plan file | Plan says | Destroyed? | Screenshot |
|-----|--------------|--------------------|------------|----------|-----------|-----------|------------|------------|
| 01 | 2026-12-19 | aws_vpc.run01 | run01 | 10.197.0.0/16 | tfplan-1797719098.txt | 18 to add | Yes - 18 destroyed | `runs/run01/run01_resource_map.jpg` |
| 02 | 2026-12-19 | aws_vpc.run02 | run02 | 10.198.0.0/16 | tfplan-1797722457.txt | 18 to add | Yes - 18 destroyed | `runs/run02/run02_resource_map.jpg` |
| 03 | 2026-12-19 | aws_vpc.run03 | run03 | 10.199.0.0/16 | tfplan-1797723289.txt | 18 to add | Yes - 18 destroyed | `runs/run03/run03_resource_map.jpg` |
| 04 | 2026-12-19 | aws_vpc.run04 | run04 | 10.200.0.0/16 | tfplan-1797724041.txt | 18 to add | Yes - 18 destroyed | `runs/run04/run04_resource_map.jpg` |
| 05 | 2026-12-19 | aws_vpc.run05 | run05 | 10.201.0.0/16 | tfplan-1797724740.txt | 18 to add | Yes - 18 destroyed | `runs/run05/run05_resource_map.jpg` |
| 06 | 2026-12-19 | aws_vpc.run06 | run06 | 10.202.0.0/16 | tfplan-1797725284.txt | 18 to add | Yes - 18 destroyed | `runs/run06/run06_resource_map.jpg` |
| 07 | 2026-12-19 | aws_vpc.run07 | run07 | 10.203.0.0/16 | tfplan-1797725814.txt | 18 to add | Yes - 18 destroyed | `runs/run07/run07_resource_map.jpg` |
| 08 |  |  |  |  |  |  |  | `runs/run08/run08_resource_map.jpg` |
| 09 |  |  |  |  |  |  |  | `runs/run09/run09_resource_map.jpg` |
| 10 |  |  |  |  |  |  |  | `runs/run10/run10_resource_map.jpg` |
| 11 |  |  |  |  |  |  |  | `runs/run11/run11_resource_map.jpg` |
| 12 |  |  |  |  |  |  |  | `runs/run12/run12_resource_map.jpg` |
| 13 |  |  |  |  |  |  |  | `runs/run13/run13_resource_map.jpg` |
| 14 |  |  |  |  |  |  |  | `runs/run14/run14_resource_map.jpg` |
| 15 |  |  |  |  |  |  |  | `runs/run15/run15_resource_map.jpg` |
| 16 |  |  |  |  |  |  |  | `runs/run16/run16_resource_map.jpg` |
| 17 |  |  |  |  |  |  |  | `runs/run17/run17_resource_map.jpg` |
| 18 |  |  |  |  |  |  |  | `runs/run18/run18_resource_map.jpg` |
| 19 |  |  |  |  |  |  |  | `runs/run19/run19_resource_map.jpg` |
| 20 |  |  |  |  |  |  |  | `runs/run20/run20_resource_map.jpg` |
| 21 |  |  |  |  |  |  |  | `runs/run21/run21_resource_map.jpg` |
