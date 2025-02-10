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

## EC2 Instance Types - Overview
• You can use different types of EC2 instances that are optimised for 
different use cases (https://aws.amazon.com/ec2/instance-types/)
• AWS has the following naming convention:
    m5.2xlarge
m: instance class 
5: generation (AWS improves them over time)
2xlarge: size within the instance class

### General Purpose
* Great for a diversity of workloads such as web servers or code repositories
* Balance between: 
    * Compute
    * Memory
    * Networking

### Compute Optimized
* Great for compute-intensive tasks that require high performance processors:
    * Batch processing workloads
    * Media transcoding
    * High performance web servers
    * High performance computing (HPC)
    * Scientific modeling & machine learning
    * Dedicated gaming server

### Memory Optimized
* Fast performance for workloads that process large data sets in memory
* Use cases: 
  * High performance, relational/non-relational databases
  * Distributed web scale cache stores
  * In-memory databases optimized for BI (business intelligence)
  * Applications performing real-time processing of big unstructured data

### Storage Optimized
* Great for storage-intensive tasks that require high, sequential read and write access to large data sets on local storage
* Use cases: 
  * High frequency online transaction processing (OLTP) systems
  * Relational & NoSQL databases
  * Cache for in-memory databases (for example, Redis)
  * Data warehousing applications
  * Distributed file system

## Security Groups
* They control how traffic is allowed into or out of our EC2 Instances.
* Security groups only contain allow rules
* Security groups rules can reference by IP or by security groups
![Screenshot_9](https://github.com/Naveen-13/AWS/assets/80417331/075f081a-fdc8-4cb9-af49-5cba1173dada)
* Security groups are acting as a “firewall” on EC2 instances
* They regulate:
  * Access to Ports
  * Authorized IP ranges – IPv4 and IPv6
  * Control of inbound network (from other to the instance)
  * Control of outbound network (from the instance to other)
![Screenshot_10](https://github.com/Naveen-13/AWS/assets/80417331/bd48f722-00bd-4798-b9f8-f620063fd9fa)

## Security Groups Good to know
* Can be attached to multiple instances
* Locked down to a region / VPC combination
* Does live “outside” the EC2 – if traffic is blocked the EC2 instance won’t see it
* It’s good to maintain one separate security group for SSH access
* If your application is not accessible (time out), then it’s a security group issue.
* If your application gives a "connection refused" error, then it’s an application error or it’s not launched.
* All inbound traffic is blocked by default.
* All outbound traffic is authorized by default.

![Screenshot_11](https://github.com/Naveen-13/AWS/assets/80417331/241db62c-8d97-4709-8633-a292a0fbb819)

### Classic Ports to know.
* 22 = SSH (Secure Shell) - log into a Linux instance
* 21 = FTP (File Transfer Protocol) – upload files into a file share
* 22 = SFTP (Secure File Transfer Protocol) – upload files using SSH
* 80 = HTTP – access unsecured websites
* 443 = HTTPS – access secured websites
* 3389 = RDP (Remote Desktop Protocol) – log into a Windows instance

## SSH Connection:
First, we need to be present on the directory where .pem file is present. Also, make sure there are no spaces in pem file name.

ssh -i fileName.pem ec2Username@publicIP
e.g ssh -i filename ec2-user@publicip   //for ec2 linux machine ec2-user is already created user

NOTE: Never enter the iam credentials i.e access key and Key Id in the ec2 instance

To access the aws via ec2 terminal we can attach the IAM role to the ec2 instance in the security options.

Entering the Key ID and access key in terminal is not a good idea as it can get leak. Best way is to attach IAM role to the ec2 instance,

Instance > Actions > Security > Modify IAM role

## EC2 Instances Purchasing Options

On-Demand Instances – short workload, predictable pricing, pay by second

* Reserved (1 & 3 years)

* Reserved Instances – long workloads 

* Convertible Reserved Instances – long workloads with flexible instances

* Savings Plans (1 & 3 years) –commitment to an amount of usage, long workload

* Spot Instances – short workloads, cheap, can lose instances (less reliable)

* Dedicated Hosts – book an entire physical server, control instance placement

* Dedicated Instances – no other customers will share your hardware

* Capacity Reservations – reserve capacity in a specific AZ for any duration

## Public and Private IP

IPv4 is 4 numbers separated by dot.

IPv4: [0-255].[0-255].[0-255].[0-255]

### Elastic IP

When you stop and then start an EC2 instance, it can change its public IP. If you need to have a fixed public IP for your instance, you need an Elastic IP. An Elastic IP is a public IPv4 IP you own as long as you don’t delete it. You can attach it to one instance at a time.

Overall, try to avoid using Elastic IP:
* They often reflect poor architectural decisions
* Instead, use a random public IP and register a DNS name to it
* Or, as we’ll see later, use a Load Balancer and don’t use a public IP

### Private and Public IP In AWS EC2
* By Default EC2 comes with 
    1. private IP for internal AWS network
    2. public IP for www
* when we are doing SSH to ec2 machine
    1. we can't use private IP as we are not in same network
    2. we have to use public ip.

## Placement Groups
* Sometimes you want control over the EC2 Instance placement strategy
* That strategy can be defined using placement groups
* When you create a placement group, you specify one of the following 
### strategies for the group:
* **Cluster**—clusters instances into a low-latency group in a single Availability Zone.
1. in this, all ec2 will be in same AZ.
2. P: high network and low latency
3. C: if AZ fails all instance fails
4. use: Bigdata job that needs to complete fast
* **Spread**—spreads instances across underlying hardware (max 7 instances per group per AZ)
1. in this, all ec2 will be in same AZ.
2. P :high network and low latency
3. C: if AZ fails all instance fails
4. use: Bigdata job that needs to complete fast
* **Partition**—spreads instances across many different partitions (which rely on different sets of racks) within an AZ. Scales to 100s of EC2 instances
1. per group (Hadoop, Cassandra, Kafka
2. partition is like rack and can have multiple instance in it
3. upto 7 partition per AZ
4. can span across mutiple AZ in same region
5. upto 100 instacnes
6. instanes in one partition do not share rack with the instance in other partitions
7. a partion failure can affect many ec2 but wont effect other partition
8. ec2 get access to the partition info as metadata
## Elastic Network Interfaces (ENI)
Logical component in a VPC that represents a virtual network card
The ENI can have the following attributes:

1. Primary private IPv4, one or more secondary IPv4
1. One Elastic IP (IPv4) per private IPv4
1. One Public IPv4
1. One or more security groups
1. A MAC address

* You can create ENI independently and attach them on the fly (move them) on EC2 instances for failover
* Bound to a specific availability zone (AZ)
![Screenshot_14](https://github.com/Naveen-13/AWS/assets/80417331/3c75a740-ccda-4a0e-a3ea-4c5dbb0bc949)

We an create ENI on network and security > Network Interface menu.
## EC2 Hibernate
* We know we can stop, terminate instances
    * Stop – the data on disk (EBS) is kept intact in the next start
    * Terminate – any EBS volumes (root) also set-up to be destroyed is lost
On start, the following happens:
* First start: the OS boots & the EC2 User Data script is run
* Following starts: the OS boots up
* Then your application starts, caches get warmed up, and that can take time! 
![Screenshot_15](https://github.com/Naveen-13/AWS/assets/80417331/9625ac40-eb3c-4957-b529-0902760d50f5)

In EC2 Hibernation the in-memory RAM state is dumped into the EBS and when we start the EC# the RAM in memory get preserved

Points:
Boot is faster
Root EBS volume must be encrypted
Ram sze < 150GB
Instance can NOT hibernate more than 60 days.

Use:
Long running processing 
## EC2 Instance Storage

### EBS Volume
* EBS (Elastic Block Store) Volume is a network drive you can attach to your instances while they run
* allows your instances to persist data, even after their termination
* bound to a specific availability zone
* Analogy: Think of them as a “network USB stick”
* It’s locked to an Availability Zone (AZ). An EBS Volume in us-east-1a cannot be attached to us-east-1b. To move a volume across, you first need to snapshot it
* Controls the EBS behavior when an EC2 instance terminates
• By default, the root EBS volume is deleted (attribute enabled)
• By default, any other attached EBS volume is not deleted (attribute disabled)

## EBS Snapshots
Make a backup (snapshot) of your EBS volume at a point in time
Not necessary to detach volume to do snapshot, but recommended
Can copy snapshots across AZ or Region

## AMI (Amazon Machine Image)
* AMI are a customization of an EC2 instance
* You add your own software, configuration, operating system, monitoring…
* Faster boot / configuration time because all your software is pre-packaged
* AMI are built for a specific region (and can be copied across regions)
* You can launch EC2 instances from:
    A Public AMI: AWS provided
    Your own AMI: you make and maintain them yourself
* An AWS Marketplace AMI: an AMI someone else made (and potentially sells)

### AMI Process (from an EC2 instance)
* Start an EC2 instance and customize it
* Stop the instance (for data integrity)
* Build an AMI – this will also create EBS snapshots
* Launch instances from other AMIs




