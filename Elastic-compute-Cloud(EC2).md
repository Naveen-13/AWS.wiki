Adding Billing access to the IAM User

Create the Budgets so that you won't exceeds the your limit. Also we can create the limit for Free tier

### EC2 Sizing and Config Options:
Operating System (OS): Linux, Windows or Mac OS 
* How much compute power & cores (CPU) 
* How much random-access memory (RAM) 
* How much storage space: 
		○ Network-attached (EBS & EFS) 
		○ hardware (EC2 Instance Store) 
* Network card: speed of the card, Public IP address 
* Firewall rules: security group 
* Bootstrap script (configure at first launch): EC2 User Data 

### EC2 User Data:
script is only run once at the instance first start. It is used to install software, downloading files etc. 
NOTE: EC2 User Data Script runs with the root user
IN EC2 Public iPv4 will get changed after stopping and starting the instance but the private IPv4 will remain the same

