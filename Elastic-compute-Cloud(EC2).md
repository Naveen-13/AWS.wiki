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

