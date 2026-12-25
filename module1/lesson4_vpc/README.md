EC2 Instance List
-
| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Public Host IP | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-11-29 | America/Chicago | us-east-1a | 10.197.1.0/24 | 10.197.1.217 | vpc-0448fe702ef939b69 | i-0b141dcdc72f91632 | ec2-184-195-132-190.compute-1.amazonaws.com | [public_subnet_a.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/public_subnet_a.jpg) | Yes |
| B | 2026-11-29 | America/Chicago | us-east-1b | 10.197.2.0/24 | 10.197.2.24 | vpc-0448fe702ef939b69 | i-0cf0459061f4b8c32 | ec2-44-204-160-36.compute-1.amazonaws.com | [public_subnet_b.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/public_subnet_b.jpg) | Yes |
| C | 2026-11-29 | America/Chicago | us-east-1c | 10.197.3.0/24 | 10.197.3.189 | vpc-0448fe702ef939b69 | i-0af7c8da2899e7aba | ec2-54-174-241-49.compute-1.amazonaws.com | [public_subnet_c.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/public_subnet_c.jpg) | Yes |


Evidence
-
| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | — | Yes |
| `RFC_1918_Explanation.md` | — | Yes |
| Maarek SAA Section 27 | [Maarek_Section27_quiz.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/Maarek_Section27_quiz.jpg) | Yes |
| Subnet Mask - Explained video | — | Yes |
| Professor Messer Network+ 1.6 and 1.7 | — | Yes |
| Network architecture | [network_architecture_StevenRoscoe.txt](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/network_architecture_StevenRoscoe.txt) | Yes |
| Class EC2 lab in my VPC: port 80, one per public subnet | [public_subnet_a.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/public_subnet_a.jpg), [public_subnet_b.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/public_subnet_b.jpg), [public_subnet_c.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/public_subnet_c.jpg) | Yes |
| EC2 instance table (Section 5.4) | Above | Yes |
| Notes: how I put each EC2 in a different subnet | [lesson4_notes.md](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/lesson4_notes.md) | Yes |
| Cisco Binary Game | [binary_game_high_score.jpg](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/screenshots/binary_game_high_score.jpg) | Yes |
| Subnetting practice (20 questions) | [subnetting_practice_StevenRoscoe.txt](https://github.com/sroscoe904/SEIR-Foundations-HW/blob/main/module1/lesson4_vpc/subnetting_practice_Steven%20Roscoe.txt) | Yes |

- **My binary game high score:** 11125

- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** I got 17 questions right on the first try. Number 20 gave me issues as I still have trouble calculating overlap and second octets, so I had to rely on AI to answer it.

- **My VPC CIDR and region:** 10.197.0.0/16 in us-east-1

- **The hardest part of the design, in 2–3 sentences:** The hardest part of the design for me was making sure I had all CIDRs in the correct AZs. Any wrong placement of the subnet in a different AZ or incorrect octet could've thrown off the project, resulting in a rollback.
