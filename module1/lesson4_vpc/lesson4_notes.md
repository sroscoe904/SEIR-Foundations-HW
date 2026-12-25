# Lesson 4 VPC Notes

How I put each EC2 in a different public subnet:
-
When putting each EC2 into its own subnet, I had to configure the network settings in the launch steps. Each EC2 was put in my VPC, 'balerica-vpc', but in different subnets.
Going down my architecture list: 10.197.1.0/24 was placed in public subnet us-east-1a, 10.197.2.0/24 in us-east-1b, and 10.197.3.0/24 in us-east-1c.
To ensure each instance received a public IPv4 address, I enabled the option to "Auto-assign public IPv4 address" on the settings.
This allows the EC2 to request a public IPv4 address on its primary network interface (eth0).  

When building the VPC, choosing the "VPC and more" option created the route tables and internet gateway for me.
DNS hostnames' checkbox is marked by default, so there was no need to choose any other option.
The main item needed to ensure smooth connectivity to the page from my personal home IP was a security group with inbound rules for ports 80 and 22 enabled.
After the creation was complete and EC2s were deployed, I waited for about a minute before logging into them. They all came up without a hitch, so no issues from this lab.

7.1
-
10.197.1.0/24  

/24 = 11111111.11111111.11111111.00000000  

255.255.255.0  

AWS Usable Addresses = 251  

10.197.22.0/24  

/24 = 11111111.11111111.11111111.00000000  

255.255.255.0  

AWS Usable Addresses = 251

7.2
-
| Key | Type | Summary | Story points |
|-----|------|---------|--------------|
| SBS-1 | Epic | Create Network VPC- balerica-vpc (10.197.0.0/16) | 0 |
| SBS-2 | Story | [public] Create public tier | 5 |
| SBS-3 | Story | [private1] Create private tier 1 | 4 |
| SBS-4 | Story | [private2] Create private tier 2 | 4 |
| SBS-18 | Task | [public] Create public route table-rt | 1 |
| SBS-5 | Task | [public] Create subnet in us-east-1a | 1 |
| SBS-6 | Task | [public] Create subnet in us-east-1b | 1 |
| SBS-7 | Task | [public] Create subnet in us-east-1c | 1 |
| SBS-8 | Task | [shared] Create IGW and attach to VPC | 1 |
| SBS-19 | Task | [private1] Create private route table-rt | 1 |
| SBS-9 | Task | [private1] Create subnet in us-east-1a | 1 |
| SBS-10 | Task | [private1] Create subnet in us-east-1b | 1 |
| SBS-11 | Task | [private1] Create subnet in us-east-1c | 1 |
| SBS-20 | Task | [private2] Create private route table-rt | 1 |
| SBS-15 | Task | [private2] Create subnet in us-east-1a | 1 |
| SBS-16 | Task | [private2] Create subnet in us-east-1b | 1 |
| SBS-17 | Task | [private2] Create subnet in us-east-1c | 1 |
| SBS-21 | Task | CR: Build us-east-1 VPC 10.197.0.0./16 | 2 |
| SBS-22 | Task | [shared] Create VPC - balerica-vpc - 10.197.0.0/16 | 2 |
| SBS-23 | Task | Teardown: no lab VPCs left in my AWS account | 2 |

7.3
-
- **CR key =** SBS-21
- **Reviewer's name =** Rosmound Bailey
- **Reviewer's question =** In the Implementation Plan, step 3 specifies configuring 0.0.0.0/0 to route through the IGW for the public route table, while steps 4 and 5 only say to create the private tier 1 and tier 2 route tables without listing any routes. Since there are no NAT gateways in this change, are the private route tables intentionally left with only the default local VPC route, 10.197.0.0/16, for now?
- **How I answered =** Yes, the private tier 1 and tier 2 route tables are intentionally configured with only the default local VPC route 10.197.0.0/16. Since NAT gateways are outside the scope of this change, neither private tier will have direct internet connectivity.
- **Name of classmate =** Rosmound Bailey
- **CR key =** SBR-29
- **Question I asked =** What is your rollback plan if the deployment fails?
- **What he answered =** Rollback plan was added.

7.4
-
- **What went wrong -** I made the mistake of creating an extra private route table for the second tier of private subnets instead of just one for all the private subnets.
- **What I built -** I built everything correctly except for the extra private route table.
- **Your VPC ID -** vpc-045e1cba0c728fc1d
- **How I deleted everything -** Detached and deleted the internet gateway first, then deleted all nine subnets. Once I deleted the VPC, all other associations and route tables were removed all together.

7.6 - In Progress
-
- Open one subnet task the script created. If you did BAM_7.2, compare it to the one you typed. Which is more accurate, and why? I would say they're both spot on. The one that was created via the script shows the exact same information as mine. Only thing different was it had the usable range for the subnet as well. 
- The script doesn't know your **AZs** or **story points**. Where in the code would you add AZs? (Name the function.) You would add AZs in the "def build_items" function as it holds the arguments for the vpc, subnet mask and subnets. 
- Why does the script save `vpc-jira-import.json` **after every ticket**, not once at the end?

7.7
-
I use Git Bash, and there were no issues since all commands ran first try.

### Extra credit evidence table

| Item | Requirement | Screenshot | Done? |
|------|-------------|------------|-------|
| BAM_7.1 | `check_my_vpc.py` prints `PLAN OK` for your plan; overlap test in notes | [screenshots/BAM_7.1.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.1.jpg) | Yes |
| BAM_7.2 | Jira backlog: 1 epic, 1 story per tier, 1 task per resource, all with story points | [screenshots/BAM_7.2a.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.2a.jpg), [screenshots/BAM_7.2b.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.2b.jpg) | Yes |
| BAM_7.3 | Change request with seven headings, reviewed and approved by a classmate | [screenshots/BAM_7.3a.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.3a.jpg), [screenshots/BAM_7.3b.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.3b.jpg) | Yes |
| BAM_7.4 | Private tiers added to your Section 5 VPC; Resource map shows all 9 subnets; deleted afterwards | [screenshots/BAM_7.4.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.4.jpg) | Yes |
| BAM_7.5 | Teardown ticket due 12/1, account checked, ticket Done | [screenshots/BAM_7.5.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.5.jpg) | Yes |
| BAM_7.6 | `vpc_to_jira.py` creates your epic + tasks in `SEIR-NetCode_YourNameHere`, run once | [screenshots/BAM_7.6.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.6.jpg) | Yes |
| BAM_7.7 | `readme.md` Steps 0–3: tools checked, `bash -n` passes | [screenshots/BAM_7.7.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/BAM_7.7.jpg) | Yes |
