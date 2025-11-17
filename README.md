# Deploying Classic Load Balancer Setup

## Indroduction

This project focuses on the process of deploying a Classic Load Balancer on a Linux-based environment. The Classic Load Balancer operates using a round-robin traffic distribution method, efficiently routing incoming requests across multiple backend servers. It is typically used in monolithic web application architectures to enhance availability and balance server load.

The primary objective of this project was to gain hands-on experience and understanding of how to set up and configure a Classic Load Balancer, including its role in distributing traffic and maintaining system reliability.

## Prerequisites


Before deploying a Classic Load Balancer, make sure the following conditions are fulfilled:

1. AWS Account: You must have an active AWS account with permissions to access EC2 and Elastic Load Balancing (ELB) services.

2. EC2 Instances: At least two EC2 instances should be up and running within the same VPC and region to ensure proper load balancing.

3. Security Group Settings:

    *    Allow inbound HTTP (port 80) and/or HTTPS (port 443) traffic to enable web access.

    * Allow inbound SSH (port 22) access for administrative purposes (optional but recommended for management and troubleshooting).

4. Web Server Setup: A web server (such as Apache or Nginx) should be installed and configured on each EC2 instance, serving a basic sample webpage to confirm successful load distribution.

## Steps For Deploying

### Step 1:   Launch 3 EC2 Instanceand add user data script in it.

1. Launch three instances and rename it.

<p><img src="Images/Launch instance.png" alt="Instance"></p>

2. Add user data script and no of instances three in it.

<p><img src="Images/shebag statement.png" alt="Instance"></p>

### Step 2: Create classic Load balancer

1. Go to classic load balancer

<p><img src="Images/go to LB.png" alt="Instance"></p>


2. Click on create classic load balancer


<p><img src="Images/create LB.png" alt="Instance"></p>


3. Give the name of classic load balancer



<p><img src="Images/LB name.png" alt="Instance"></p>


4. Select all availablility zones.


<p><img src="Images/AZ.png" alt="Instance"></p>


5. Select security group


<p><img src="Images/Security grp.png" alt="Instance"></p>


6. Click on add instances and add our three instances to load balancer.


<p><img src="Images/add instance.png" alt="Instance"></p>


7. Then click on create load balancer

<p><img src="Images/crreate Load b.png" alt="Instance"></p>


8. Now, Sucessfully We create a Classic Load Balancer. 

* Then copy that DNS Command and paste in any browser

<p><img src="Images/copy dns.png" alt="Instance"></p>


### Step 3: Expected Output

1. Output of Server-a

<p><img src="Images/out 1.png" alt="Instance"></p>


2. Output of Server-b

<p><img src="Images/out 2.png" alt="Instance"></p>

3. Output of Server-c


<p><img src="Images/out 3.png" alt="Instance"></p>


## Summary

This project showcases how to set up and configure a Classic Load Balancer (CLB) in AWS to evenly distribute incoming traffic across several EC2 instances. It involves launching three instances, each initialized with a user-data script to start a web server and deliver distinct content. This setup makes it easy to confirm that the traffic is being properly balanced among the instances.




