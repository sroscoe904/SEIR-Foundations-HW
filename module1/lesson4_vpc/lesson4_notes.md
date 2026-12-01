Lesson 4 Notes

How I put each EC2 in a different public subnet:

When putting each EC2 into its own subnet, I had to configure the network settings in the launch steps. 
Each EC2 was put in my VPC, 'balerica-vpc', but in different subnets. 
Going down my architecture list: 10.197.1.0/24 was placed in public subnet us-east-1a, 10.197.2.0/24 in us-east-1b, and 10.197.3.0/24 in us-east-1c. 
To ensure each instance received a public IPv4 address, I enabled the option to "Auto-assign public IPv4 address" on the settings. 
This allows the EC2 to request a public IPv4 address on its primary network interface (eth0). 
When building the VPC, choosing the "VPC and more" option created the route tables and internet gateway for me. 
DNS hostnames is selected automatically by default. 
The main item needed to ensure smooth connectivity to the page from my personal home IP was a security group with inbound rules for ports 80 and 22 enabled. 
After the creation was complete and EC2s were deployed, I waited for about a minute before logging into them. 
They all came up without a hitch, so no issues from this lab.
