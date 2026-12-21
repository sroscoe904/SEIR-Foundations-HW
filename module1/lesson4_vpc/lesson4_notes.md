# Lesson 4 Notes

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
Before you run it, work out the mask and AWS usable addresses for two of your subnets by hand. Did the script agree? If not, which one was wrong — you or the script — and why?
Break it on purpose: change one subnet so it overlaps another. Paste the exact OVERLAPS line it printed. Then put it back.

7.2
-
| Key | Type | Summary | Story points |
|-----|------|---------|--------------|
| NET-1 | Epic | Build us-east-1 VPC (10.20.0.0/16) | — |
| NET-2 | Story | As the public tier, I need 3 public subnets in 3 AZs so the load balancer can reach the internet | 3 |
| NET-5 | Task | [Public] Subnet balerica-public-a — 10.20.1.0/24 — us-east-1a | 1 |
| | | | |

7.3
-
- Your **CR key** and your **reviewer's name**.
- The reviewer's question, and how you answered it (2–3 sentences).
- The CR **you** reviewed (classmate's name and CR key), and the question you asked.

7.4
-
- Anything in your plan that turned out to be **wrong or missing** when you actually built it. (If nothing: say what you double-checked.)
- Your VPC ID.
- How you deleted it, and in what order. If AWS refused to delete something, what did it say, and what did you delete first?

7.6
-
- Open one subnet task the script created. If you did BAM_7.2, compare it to the one you typed. Which is more accurate, and why?
- The script doesn't know your **AZs** or **story points**. Where in the code would you add AZs? (Name the function.)
- Why does the script save `vpc-jira-import.json` **after every ticket**, not once at the end?

7.7
-
In `lesson4_notes.md`, write which row of the Step 0 table you are (Git Bash, macOS, Ubuntu, CloudShell…), and any problem you hit (old Mac Bash, CRLF line endings, `aws` not found) and how you fixed it.

### Extra credit evidence table

| Item | Requirement | Screenshot | Done? |
|------|-------------|------------|-------|
| BAM_7.1 | `check_my_vpc.py` prints `PLAN OK` for your plan; overlap test in notes | `screenshots/BAM_7.1.jpg` | Yes / No |
| BAM_7.2 | Jira backlog: 1 epic, 1 story per tier, 1 task per resource, all with story points | `screenshots/BAM_7.2a.jpg`, `screenshots/BAM_7.2b.jpg` | Yes / No |
| BAM_7.3 | Change request with seven headings, reviewed and approved by a classmate | `screenshots/BAM_7.3a.jpg`, `screenshots/BAM_7.3b.jpg` | Yes / No |
| BAM_7.4 | Private tiers added to your Section 5 VPC; Resource map shows all 9 subnets; deleted afterwards | `screenshots/BAM_7.4.jpg` | Yes / No |
| BAM_7.5 | Teardown ticket due 12/1, account checked, ticket Done | `screenshots/BAM_7.5.jpg` | Yes / No |
| BAM_7.6 | `vpc_to_jira.py` creates your epic + tasks in `SEIR-NetCode_YourNameHere`, run once | `screenshots/BAM_7.6.jpg` | Yes / No |
| BAM_7.7 | `readme.md` Steps 0–3: tools checked, `bash -n` passes | `screenshots/BAM_7.7.jpg` | Yes / No |




