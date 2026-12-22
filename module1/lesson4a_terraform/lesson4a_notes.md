# Lesson 4a Notes  

7.5
-
What Terraform did:  

Starting the lab, I had to create a Terraform provider file called 0-Auth.tf. This file holds the name of the provider and version I'd be using, along with the version of Terraform I'd be running. Typing in and running "terraform init" allowed the directory I was working in to initialize, downloading and installing the correct provider plugins needed for the Terraform core to communicate with the AWS platform APIs. Running "terraform plan" showed the dry run of the architecture that would be built once you ran "terraform apply". "aws_vpc.app1" is the nomenclature Terraform uses to describe the identity of the VPC being created. "aws_vpc" is the resource type being created, while "app1" is the name being given to said resource type in the configuration. The state of the configuration currently lives in a file called the Terraform state file. You can think of this file as the brain of Terraform for your current configuration. If it's deleted, Terraform now has no recollection of what was created in the AWS console. At that point, your state configuration is corrupted and you'll have to restore from a previous point if possible. There were a few things that went wrong in the build. They're explained below:  

Mistakes I made:  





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
