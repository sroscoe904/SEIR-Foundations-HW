# Lesson 4a Notes  

7.4 - Class VPC
-
| Date (local) | Time zone | Region | VPC ID | CIDR | Terraform version | AWS provider version | `apply` result | Screenshots |
|--------------|-----------|--------|--------|------|-------------------|----------------------|----------------|-------------|
| 2026-12-12 | America/Chicago | eu-west-1 | vpc-037731c1150cfdaee | 10.32.0.0/16 | 1.17.3 | 3.76.1 | Apply complete! Resources: 1 added | [screenshots/tf_apply.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_apply.jpg), [screenshots/tf_vpc_console.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_vpc_console.jpg) |  

8.6 - Class 5 Lab
-
| Date (local) | Time zone | Bucket name (account number blurred) | State key | VPC ID | NAT gateway ID | Resources added (8.4) | Resources destroyed (8.5) | Screenshots |
|--------------|-----------|--------------------------------------|-----------|--------|----------------|-----------------------|---------------------------|-------------|
| 2026-12-12 | America/Chicago | seir-tfstate-XXXXXXXXXXXX-tfroscoe0713 | class5/terraform.tfstate | vpc-037731c1150cfdaee | nat-08df85e3e686d67be | 17 | 18 | [tf_bootstrap.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_vpc_console.jpg), [tf_migrate.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_migrate.jpg), [tf_network_apply.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_network_apply.jpg), [tf_network_console.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_network_console.jpg), [tf_destroy.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_destroy.jpg) |  

10.5 - 21 runs:
-
| Run | Date (local) | Terraform resource | `Name` tag | VPC CIDR | Plan file | Plan says | Destroyed? | Screenshot |
|-----|--------------|--------------------|------------|----------|-----------|-----------|------------|------------|
| 01 | 2026-12-19 | aws_vpc.run01 | run01 | 10.197.0.0/16 | tfplan-1797719098.txt | 18 to add | Yes - 18 destroyed | [runs/run01/run01_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run01/run01_resource_map.jpg) |
| 02 | 2026-12-19 | aws_vpc.run02 | run02 | 10.198.0.0/16 | tfplan-1797722457.txt | 18 to add | Yes - 18 destroyed | [runs/run02/run02_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run02/run02_resource_map.jpg) |
| 03 | 2026-12-19 | aws_vpc.run03 | run03 | 10.199.0.0/16 | tfplan-1797723289.txt | 18 to add | Yes - 18 destroyed | [runs/run03/run03_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run03/run03_resource_map.jpg) |
| 04 | 2026-12-19 | aws_vpc.run04 | run04 | 10.200.0.0/16 | tfplan-1797724041.txt | 18 to add | Yes - 18 destroyed | [runs/run04/run04_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run04/run04_resource_map.jpg) |
| 05 | 2026-12-19 | aws_vpc.run05 | run05 | 10.201.0.0/16 | tfplan-1797724740.txt | 18 to add | Yes - 18 destroyed | [runs/run05/run05_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run05/run05_resource_map.jpg) |
| 06 | 2026-12-19 | aws_vpc.run06 | run06 | 10.202.0.0/16 | tfplan-1797725284.txt | 18 to add | Yes - 18 destroyed | [runs/run06/run06_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run06/run06_resource_map.jpg) |
| 07 | 2026-12-19 | aws_vpc.run07 | run07 | 10.203.0.0/16 | tfplan-1797725814.txt | 18 to add | Yes - 18 destroyed | [runs/run07/run07_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run07/run07_resource_map.jpg) |
| 08 | 2026-12-20 | aws_vpc.run08 | run08 | 10.204.0.0/16 | tfplan-1797783544.txt | 18 to add | Yes - 18 destroyed | [runs/run08/run08_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run08/run08_resource_map.jpg) |
| 09 | 2026-12-20 | aws_vpc.run09 | run09 | 10.205.0.0/16 | tfplan-1797784092.txt | 18 to add | Yes - 18 destroyed | [runs/run09/run09_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run09/run09_resource_map.jpg) |
| 10 | 2026-12-20 | aws_vpc.run10 | run10 | 10.206.0.0/16 | tfplan-1797784539.txt | 18 to add | Yes - 18 destroyed | [runs/run10/run10_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run10/run10_resource_map.jpg) |
| 11 | 2026-12-20 | aws_vpc.run11 | run11 | 10.207.0.0/16 | tfplan-1797785010.txt | 18 to add | Yes - 18 destroyed | [runs/run11/run11_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run11/run11_resource_map.jpg) |
| 12 | 2026-12-20 | aws_vpc.run12 | run12 | 10.208.0.0/16 | tfplan-1797785518.txt | 18 to add | Yes - 18 destroyed | [runs/run12/run12_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run12/run12_resource_map.jpg) |
| 13 | 2026-12-20 | aws_vpc.run13 | run13 | 10.209.0.0/16 | tfplan-1797785878.txt | 18 to add | Yes - 18 destroyed | [runs/run13/run13_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run13/run13_resource_map.jpg) |
| 14 | 2026-12-20 | aws_vpc.run14 | run14 | 10.210.0.0/16 | tfplan-1797786442.txt | 18 to add | Yes - 18 destroyed | [runs/run14/run14_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run14/run14_resource_map.jpg) |
| 15 | 2026-12-21 | aws_vpc.run15 | run15 | 10.211.0.0/16 | tfplan-1797898791.txt | 18 to add | Yes - 18 destroyed | [runs/run15/run15_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run15/run15_resource_map.jpg) |
| 16 | 2026-12-21 | aws_vpc.run16 | run16 | 10.212.0.0/16 | tfplan-1797899503.txt | 18 to add | Yes - 18 destroyed | [runs/run16/run16_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run16/run16_resource_map.jpg) |
| 17 | 2026-12-21 | aws_vpc.run17 | run17 | 10.213.0.0/16 | tfplan-1797900008.txt | 18 to add | Yes - 18 destroyed | [runs/run17/run17_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run17/run17_resource_map.jpg) |
| 18 | 2026-12-21 | aws_vpc.run18 | run18 | 10.214.0.0/16 | tfplan-1797900422.txt | 18 to add | Yes - 18 destroyed | [runs/run18/run18_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run18/run18_resource_map.jpg) |
| 19 | 2026-12-21 | aws_vpc.run19 | run19 | 10.215.0.0/16 | tfplan-1797900863.txt | 18 to add | Yes - 18 destroyed | [runs/run19/run19_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run19/run19_resource_map.jpg) |
| 20 | 2026-12-21 | aws_vpc.run20 | run20 | 10.216.0.0/16 | tfplan-1797901518.txt | 18 to add | Yes - 18 destroyed | [runs/run20/run20_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run20/run20_resource_map.jpg) |
| 21 | 2026-12-21 | aws_vpc.run21 | run21 | 10.217.0.0/16 | tfplan-1797901943.txt | 18 to add | Yes - 18 destroyed | [runs/run21/run21_resource_map.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/runs/run21/run21_resource_map.jpg) |



Master Evidence Table
-
| Item | File | Done? |
|------|------|-------|
| Maarek SAA — Section 12 (Amazon S3 Introduction) quiz completed | [screenshots/Maarek_Section12_quiz.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/Maarek_Section12_quiz.jpg) | Yes |
| Maarek SAA — Section 13 (Advanced Amazon S3) quiz completed | [screenshots/Maarek_Section13_quiz.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/Maarek_Section13_quiz.jpg) | Yes |
| Udemy — Terraform certification course, Sections 3–4 | [screenshots/Udemy_TFCert_Sections3-4.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/Udemy_TFCert_Sections3-4.jpg) | Yes |
| Udemy — AWS Terraform course, Section 2 (videos 10–16) and Section 3 | [screenshots/Udemy_AWSTF_Sections2-3.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/Udemy_AWSTF_Sections2-3.jpg) | Yes |
| Week 7 — everything, including BAM_7.1–7.7 | [../lesson4_vpc/](https://github.com/sroscoe904/SEIR-Foundations-HW/tree/main/module1/lesson4_vpc) (every file in Section 3) | Yes |
| Terraform prerequisite check — every check passing | [screenshots/tf_prereq_check.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_prereq_check.jpg) | Yes |
| Terraform build — apply, state list, state show | [screenshots/tf_apply.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_apply.jpg) | Yes |
| VPC `app1` in the console, `eu-west-1` | [screenshots/tf_vpc_console.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_vpc_console.jpg) | Yes |
| Terraform build evidence table (Section 7.4) | in this README | Yes |
| Notes: What Terraform did | `lesson4a_notes.md` | No |
| Class 5 lab — S3 bucket bootstrapped | [screenshots/tf_bootstrap.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_bootstrap.jpg) | Yes |
| Class 5 lab — state migrated to S3, exit code 0 | [screenshots/tf_migrate.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_migrate.jpg) | Yes |
| Class 5 lab — files 2–5 applied, 18 resources | [screenshots/tf_network_apply.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_network_apply.jpg), [screenshots/tf_network_console.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_network_console.jpg) | Yes |
| Class 5 lab — network destroyed with a reviewed plan | [screenshots/tf_destroy.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/tf_destroy.jpg) | Yes |
| Class 5 lab evidence table (Section 8.6) | in this README | Yes |
| Notes: Remote state and the network | `lesson4a_notes.md` | No |
| 21 deployments — resource map + plan text for each run | [runs/run01/` … `runs/run21/](https://github.com/sroscoe904/SEIR-Foundations-HW/tree/main/module1/lesson4a_terraform/runs) | Yes |
| 21 deployments evidence table (Section 10.5) | in this README | Yes |
| Notes: 21 runs | `lesson4a_notes.md` | No |
| Terraform interview quiz (12 questions, collaborative — names and sources on every answer) | [terraform_interview_YourNameHere.txt](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/terraform_interview_StevenRoscoe.txt) | Yes |
| **BAM_8.1** — my own VPC built, checked, and destroyed | [screenshots/BAM_8.1.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4a_terraform/screenshots/BAM_8.1.jpg) | Yes |
| Notes: My own VPC (BAM_8.1) | `lesson4a_notes.md` | No |


Additional Questions
-
**Link to my Week 7 folder on GitHub (if Week 7 was already submitted):** [Week 7](https://github.com/sroscoe904/SEIR-Foundations-HW/tree/main/module1/lesson4_vpc)  

**Week 7 and Week 8 items I finished this week (list them — be honest; late is fine, missing is not):** All of week 8, along with subnetting questions and week 7 BAM (except 7.6) were completed this week. 

**My change control ticket key (BAM_9.4, extra credit):** Did not do. 

**Did the prerequisite script pass on the first try? If not, what did you fix?** Prerequisite check passed on first try.  

**My class VPC ID (app1) from Terraform:** vpc-037731c1150cfdaee 

**Confirmation that the class network (and its NAT gateway) is destroyed, and my S3 state bucket is kept:** S3 bucket has been kept. All resources, including NAT gateway, have been destroyed. 

**My practice VPC's CIDR (BAM_8.1), and confirmation that it's destroyed:** CIDR is 10.197.0.0/16. All resources have been destroyed. 
