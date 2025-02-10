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