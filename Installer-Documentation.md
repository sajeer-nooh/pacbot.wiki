# How to configure VPC and subnets?
 You can create VPC and subnets by directly going to AWS console under VPC or you can create easily using VPC widget creation console by going to VPC dashboard.
The following criteria should be met to install PacBot stack in AWS
* Either the 2 subnets should be public or one public and one private subnets
* NAT gateway should be attached to subnets for ECS containers/EC2 instances(Batch jobs) to communicate over network
* If the ALB to be made as internet-facing(Public) then you must attach an internet gateway to the public subnet.

# How to create installer-machine or box
 You need atleast t2.medium instance to install PacBot. So start an EC2 instance of t2.medium type or higher under the same VPC. You must have to start the instance in the same VPC for the instance to connect to RDS.

Follow the below steps to create the instance
* Go to EC2 dash board and click create instance
* Select the AMI(Amazon Linux AMI2) and choose t2.medium
* Edit security and choose the VPC and subnets. Check auto assign public IP
* Choose the security group
* Select EBS volume as 20 GB (To be on safer side)
* Create the instance and choose the ssh key if you already have else create a new key and download it

# How to connect to installer machine?
 * Select the instance and at the top choose Connect from Actions drop down
 * Add a new SSH rule from the security group and provide my IP so that you can connect to that machine
 * Copy the connect command and type that from the Putty or any ssh client and provide the key path correctly
 * Once you connect to installer machine you can download and install PacBot

# How to install PacBot stach from installer machine?
 * Go to /opt directory and clone the repository https://github.com/tmobile/pacbot (**git clone https://github.com/tmobile/pacbot**)
 * After cloning, go to **/opt/pacbot/installer**
 * Run **source provision.sh **command. This will install all the packages required for installation
 * Copy **installer/settings/default.local.py** file to **installer/settings/local.py**
 * Edit installer/settings/local.py and modify the VPC, CIDR, Subnets, MAKE_ALB_INTERNAL(True to make ALB internal and False to public) etc
 * Run sudo python manager.py install (this will install PacBot in the AWS account)
 * This installer will ask for AWS access key, Secret key and Region. Please make all these values handy. You can generate keys by going to IAM -> Users -> Credentials
 * Once the installation is completed, the result will be listed.
 * Go to AWS console and verify that ECS cluster(pacbot) has been created and all service tasks are UP and running.
 * Wait for another hour to run the Batch jobs.
 
