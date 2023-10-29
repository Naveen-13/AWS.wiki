# IAM(Users and Groups) 
IAM = Identity and Access Management, Global service  
Global Service (IAM entities like roles can be used in any region without recreation) 
Root account created by default, shouldn’t be used or shared Users are people within your organization, and can be grouped  
Groups only contain users, not other groups  
Users don’t have to belong to a group, and user can belong to multiple group 

 

# IAM Permissions 
Users or Groups can be assigned JSON documents called policies. 
These policies define the permissions of the users  
In AWS you apply the least privilege principle: don’t give more permissions than a user needs 

![GetImage](https://github.com/Naveen-13/AWS/assets/80417331/a7a73411-9817-4464-b139-e0dc345978a4)

# How can users access AWS ? 
## To access AWS, you have three options: 
* AWS Management Console (protected by password + MFA) 
* AWS Command Line Interface (CLI): protected by access keys 
* AWS Software Developer Kit (SDK) - for code: protected by access keys 

Access Keys are generated through the AWS Console, Users manage their own access keys. Access Keys are secret, just like a password. Don’t share them 
* Access Key ID ~= username 
* Secret Access Key ~= password 

We can create access key from IAM > Users > Username 
IN CLI enter: aws configure and then enter Acess key and secret access key 
aws iam list-users : to check the IAM users 

 
## IAM Roles for Services
* (Ex. EC2)These roles are created for the EC2 services not for the Users 
* Some common roles are: 
* EC2 Instance Role 
* Lambda Function Role 
* Roles for Cloud Formation 

## IAM Security Tools 
### Credentials Report: 
* lists all the users and the status of their credentials (MFA, password rotation, etc.) 
* account level 
* used to audit security for all the users 

### Access Advisor: 
* shows the service permissions granted to a user and when those services were last accessed 
* user-level
* used to revise policies for a specific user 