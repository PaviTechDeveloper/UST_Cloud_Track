**Chapter 1 --- Introduction to Cloud**

What Cloud computing is the delivery of computing services such as
servers, storage, databases, networking, software, analytics, and
intelligence over the internet. Instead of purchasing and maintaining
physical hardware, users can access technology resources on demand from
cloud providers.

Cloud computing allows organizations and individuals to use computing
resources whenever needed and pay only for the services they use. This
model reduces infrastructure cost and improves flexibility and
scalability.

Major cloud providers include:

- Amazon Web Services

- Microsoft Azure

- Google Cloud

**Why Cloud?**

**The Problem with Traditional (On-Premise) IT:**

Before cloud, every company had to:

- Buy expensive servers & hardware

- Hire teams to maintain them

- Guess future capacity (over/under provisioning)

- Deal with crashes, data loss, and downtime

- Spend months setting up new infrastructure

This was slow, costly, and risky.

**Top Reasons to Move to Cloud (Benefits):**

**1. Reduce Costs**

Before: A company spends ₹50 lakhs buying servers upfront, which may sit
idle 60% of the time.

After Cloud: Pay only for what you use --- like a electricity bill. No
wasted spend.

**2. Speed & Faster Innovation**

Before: Setting up a new server takes weeks --- procurement,
installation, configuration.

After Cloud: Spin up a server in 5 minutes. Launch products faster than
competitors.

**3. Scale Instantly**

Before: If traffic suddenly spikes, your server crashes.

After Cloud: Automatically scales up during peak load, scales down when
quiet.

**4. Work From Anywhere**

Before: Employees need to be in office to access company systems.

After Cloud: Access everything securely from any device, anywhere in the
world.

**5. Better Security & Compliance**

Before: Small IT teams managing security with limited expertise.

After Cloud: AWS, Azure, Google Cloud have thousands of security
engineers, certifications (ISO, SOC2, GDPR), and 24/7 monitoring.

**6. Disaster Recovery & Backup**

Before: Server room floods or catches fire → data lost forever.

After Cloud: Data automatically backed up across multiple geographic
locations.

**7. Better Collaboration**

Before: Teams email files back and forth, version confusion, working in
silos.

After Cloud: Everyone works on the same live document/system in real
time.

**8. Access to Advanced Technology**

Cloud gives instant access to:

- Artificial Intelligence & Machine Learning

- Big Data Analytics

- IoT platforms

- Blockchain

![](media/image1.png){width="6.268055555555556in"
height="2.8538462379702536in"}

**Cloud Models**

Cloud models are divided into:

1.  Deployment Models

2.  Service Models

**Deployment Models:**

1.  **Public cloud:**

Cloud Computing mainly has three deployment models namely Private,
Public, and Hybrid cloud. A public cloud is a cloud deployment model in
which cloud resources are offered over the internet and open to all
users and organizations. The public cloud is a major deployment model
used today. Adopting the public cloud is more cost-effective as
third-party providers manage the resources. Let us understand the public
cloud in detail in this article.

**Public Cloud Architecture & Global Infrastructure**

Top-tier providers like AWS, Azure, and Google Cloud do not rely on a
single server. Their architecture is built for Fault Tolerance:

- Regions: Geographic areas (e.g., US-East, Europe-West) containing
  multiple data centers.

<!-- -->

- Availability Zones (AZs): Isolated locations within a region. If one
  data center catches fire, your data instantly flips to another AZ in
  the same region.

<!-- -->

- Edge Locations: Small cache sites located near users to deliver
  content (like Netflix videos) faster.

2.  **Private Cloud:**

> Private Cloud is no longer just \"a server in the basement.\" It has
> evolved into a sophisticated, software-defined environment that offers
> the agility of the public cloud with the physical and logical
> isolation required by modern enterprises.
>
> **Challenges and Considerations in Adopting Private Cloud**

- **Cost: **The initial investment in infrastructure and ongoing
  operational costs can be significant for the private cloud deployment.

<!-- -->

- **Tip: **Conduct a detailed cost-benefit analysis to the understand
  the long-term savings and ROI. Explore financing options or hybrid
  models to mitigate upfront costs.

<!-- -->

- **Maintenance:** The Managing and maintaining the private cloud can
  require significant IT resources and expertise.

<!-- -->

- **Tip:** Consider partnering with the managed service providers who
  can take on maintenance tasks allowing your in-house team to the focus
  on strategic initiatives.

<!-- -->

- **Scalability: **The Scaling a private cloud can be more challenging
  compared to public cloud solutions especially if additional hardware
  is required.

<!-- -->

- **Tip:** Implement a hybrid cloud strategy integrating the public
  cloud resources as needed to the handle spikes in demand without the
  over-provisioning on-premises resources.

<!-- -->

- **Compliance and Security:** Ensuring compliance with the industry
  regulations and maintaining robust security can be complex and
  time-consuming.

<!-- -->

- **Tip: **Develop a comprehensive compliance framework and security
  policies. The Regularly audit your cloud environment to the identify
  and address potential vulnerabilities.

3.  **Hybrid Cloud**

> A hybrid cloud combines public and private cloud services, giving
> businesses the best of both worlds scalability from public clouds and
> security from private clouds. This setup allows companies to store
> sensitive data privately while using cost-effective public cloud
> resources for non-sensitive workloads.
>
> For example, in software development, teams often use a public cloud
> to host projects and a private cloud for secure testing. This approach
> offers flexibility, cost savings, and better control over data and
> applications.

**How Hybrid Cloud Works**

The biggest challenge of a hybrid cloud is getting a private server to
\"talk\" to a public server. This is achieved
through Orchestration and Middleware.

- **The Connection:** Tools like VPNs (Virtual Private Networks) or
  dedicated lines like AWS Direct Connect create a secure tunnel between
  the two environments.

<!-- -->

- **The Management:** Platforms like Azure Arc, Google Anthos, or Red
  Hat OpenShift provide a single dashboard. This allows an admin to
  manage a server in their own basement and a server in Amazon\'s data
  center as if they were right next to each other.

**Service Models:**

Service models define the type of cloud services provided to users. They
describe how much responsibility is managed by the cloud provider and
how much responsibility remains with the customer.

Cloud service models are mainly divided into:

1.  Infrastructure as a Service (IaaS)

2.  Platform as a Service (PaaS)

3.  Software as a Service (SaaS)

**Why Service Models are Important**

Service models help organizations:

- Reduce infrastructure management

- Increase development speed

- Optimize costs

- Improve scalability

- Focus on business goals instead of hardware maintenance

Different businesses choose different service models based on:

- Budget

- Security requirements

- Application complexity

- Scalability needs

- Development requirements

**1. Infrastructure as a Service (IaaS)**

Infrastructure as a Service provides virtualized computing resources
over the internet. In this model, the cloud provider offers
infrastructure components such as:

- Virtual machines

- Storage

- Networking

- Firewalls

- Load balancers

The customer manages:

- Operating systems

- Applications

- Runtime

- Middleware

- Data

The provider manages:

- Physical servers

- Data centers

- Networking hardware

- Virtualization layer

**How IaaS Works**

In IaaS:

1.  The cloud provider creates a virtual infrastructure.

2.  Users rent resources on demand.

3.  Virtual machines are created using hypervisors.

4.  Users install operating systems and applications.

5.  Resources scale dynamically based on workload.

**Components of IaaS**

1\. Compute

Provides virtual machines and processing power.

2\. Storage

Provides block, object, and file storage.

3\. Networking

Provides VPCs, subnets, firewalls, and routing.

4\. Virtualization

Creates multiple virtual machines on physical servers.

**Examples of IaaS Services**

AWS

- EC2

- EBS

- VPC

Azure

- Azure Virtual Machines

Google Cloud

- Compute Engine

**2. Platform as a Service (PaaS):**

Platform as a Service provides a complete development and deployment
environment in the cloud.

The provider manages:

- Infrastructure

- Operating system

- Runtime

- Middleware

The user manages:

- Applications

- Data

PaaS helps developers focus only on coding without worrying about
infrastructure management.

**How PaaS Works**

1.  Developers write application code.

2.  The platform provides runtime environments.

3.  Applications are deployed directly.

4.  Scaling and maintenance are handled automatically.

**Features of PaaS**

1\. Development Tools

Provides IDEs and development frameworks.

2\. Database Management

Integrated database services.

3\. Middleware

Provides software communication services.

4\. Automatic Scaling

Applications scale automatically.

**Examples of PaaS**

Cloud Platforms

- Heroku

- Google App Engine

- AWS Elastic Beanstalk


- Microsoft Azure App Services

**3. Software as a Service (SaaS):**

Software as a Service delivers software applications over the internet.

Users access software using:

- Web browsers

- Mobile apps

- APIs

The cloud provider manages everything:

- Infrastructure

- Security

- Application updates

- Maintenance

Users only use the software.

**How SaaS Works**

1.  The provider hosts applications centrally.

2.  Users subscribe to the service.

3.  Applications are accessed online.

4.  Updates are automatically applied.

**Features of SaaS**

1\. Web-Based Access

Accessible from anywhere.

2\. Subscription Model

Monthly or yearly payments.

3\. Multi-Tenant Architecture

Multiple users share the same application.

4\. Automatic Updates

No manual software installation.

**Examples of SaaS**

Productivity Tools

- Gmail

- Google Docs

- Microsoft 365

Communication Tools

- Zoom

- Slack

Business Tools

- Salesforce

**Cloud Architecture:**

Cloud architecture is the structure of components used to deliver cloud
services. It defines how cloud resources communicate and operate
together.

Cloud architecture contains:

- Frontend

- Backend

- Networking

- Storage

- Security

- APIs

- Databases

**Components of Cloud Architecture**

**1. Frontend Platform**

The frontend is the user-side interface used to access cloud services.

Examples

- Web browsers

- Mobile applications

- Desktop applications

**2. Backend Platform**

The backend contains cloud infrastructure and services.

Components

- Servers

- Databases

- Virtual machines

- Containers

**3. Cloud Storage**

Cloud storage stores application data and files.

Types

- Object storage

- Block storage

- File storage

Examples

- Amazon S3

- EBS

- EFS

**4. Networking**

Networking connects cloud resources securely.

Components

- VPC

- Subnets

- Route tables

- Load balancers

- Firewalls

**5. Security**

Security protects cloud resources and data.

Components

- IAM

- Encryption

- Security groups

- WAF

- VPN

**Chapter 2 - AWS Networking**

**Introduction to AWS Networking:**

AWS networking is the foundation of cloud infrastructure in Amazon Web
Services. It enables secure communication between servers, applications,
databases, and internet users inside the AWS cloud environment.

AWS networking services help organizations:

- Build secure cloud infrastructures

- Connect applications globally

- Control traffic flow

- Improve availability and scalability

- Secure applications from attacks

AWS networking is mainly built around:

- VPC

- Subnets

- Route Tables

- Internet Gateway

- NAT Gateway

- Security Groups

- NACLs

- Load Balancers

- Route 53

- CloudFront

**What is Networking in AWS?**

Networking in AWS refers to the process of creating communication paths
between:

- Users and applications

- Applications and databases

- Services inside AWS

- On-premise and cloud environments

AWS networking allows cloud resources to communicate securely and
efficiently.

**Chapter 3 -- Three Tier Architecture**

**Build Secure AWS Network Infrastructure**

![](media/image2.png){width="6.874814085739283in"
height="4.9530949256342955in"}

**Internet User**

> -\> Public Application Load Balancer
>
> -\> Web Tier EC2 / Web ASG (public subnet, Nginx + React)
>
> -\> Internal Application Load Balancer
>
> -\> App Tier EC2 / App ASG (private subnet, Node.js on port 4000)
>
> -\> Database EC2 (private subnet, MySQL on port 3306)

**Core Concepts:**

**What is VPC (Virtual Private Cloud)?**

Amazon Virtual Private Cloud (Amazon VPC), you can launch AWS resources
in a logically isolated virtual network that you\'ve defined. This
virtual network closely resembles a traditional network that you\'d
operate in your own data center, with the benefits of using the scalable
infrastructure of AWS.

In this Project What are I did:

- Created custom VPC

- Defined CIDR block

- Example: VPC CIDR: 10.0.0.0/16

Why it is needed:

- Isolates resources

- Controls networking

- Enables custom routing and security

**Create Public & Private Subnets**

A *subnet* is a range of IP addresses in your VPC. You can create AWS
resources, such as EC2 instances, in specific subnets.

Each subnet must reside entirely within one Availability Zone and cannot
span zones. By launching AWS resources in separate Availability Zones,
you can protect your applications from the failure of a single
Availability Zone.

![](media/image3.png){width="6.295378390201225in"
height="1.3370877077865266in"}

Public Subnet:

A Public Subnet is a subnet that is directly connected to the Internet
via an Internet Gateway. Anyone on the internet CAN reach resources in
this subnet.

Private Subnet:

A Private Subnet is a subnet that has NO direct connection to the
Internet. No one from the internet can directly reach resources here.

Subnet routing:

Routing is the process of deciding where network traffic should go.

**Create Internet Gateway**

Internet Gateway (IGW) allows communication between VPC and internet.

What I did:

- Created Internet Gateway

- Attached IGW to VPC

Why Needed

Without IGW:

- public subnet cannot access internet

- users cannot access application

**Configure NAT Gateway**

NAT Gateway allows private subnet instances to access internet securely.

What I Did:

- Created NAT Gateway in public subnet

- Attached Elastic IP

- Added routing from private subnet

Why Needed

Application servers and DB servers:

- should not have public IPs

- still need outbound internet access

**Configure Route Tables:**

An AWS route table is a logical set of rules within a Virtual Private
Cloud (VPC) that acts as a traffic controller, directing network traffic
from subnets or gateways to their destinations. Each rule (route)
defines a destination IP address range and a target, such as an Internet
Gateway, NAT Gateway, or VPC peering connection.

![](media/image4.png){width="6.281321084864392in"
height="1.0329363517060368in"}

1\. Public Route Table

A public route table is a route table that contains a route to the
Internet Gateway (IGW). Because of this route, resources inside the
subnet can communicate directly with the internet.

2\. Private Route Table

A private route table does NOT directly connect to the Internet Gateway.
Instead, it uses a NAT Gateway for outbound internet access. This keeps
resources private and secure.

![](media/image5.png){width="6.268055555555556in"
height="3.0923075240594926in"}

**Configure Security Groups:**

A security group in AWS acts as a virtual firewall for your Amazon EC2
instances and other network-related resources, controlling both inbound
(incoming) and outbound (outgoing) traffic. It operates at the instance
level---rather than the subnet level---to allow or deny traffic based on
rules, protocols, and port ranges.

![](media/image6.png){width="6.268055555555556in"
height="1.242361111111111in"}

What is a Port?

A Port is like a door number on a server. Every service/application
listens on a specific port number.

Example

Server = Apartment Building

Port = Door/Flat Number

Traffic = Delivery arriving at specific flat

**Classic Ports:**

![](media/image7.png){width="6.272962598425197in"
height="1.9476771653543308in"}

![](media/image8.png){width="6.268055555555556in"
height="1.5680555555555555in"}

**Launch EC2 Instances:**

![](media/image9.png){width="6.268055555555556in"
height="0.91875in"}

EC2 (Elastic Compute Cloud) is an IaaS (Infrastructure as a Service)
offering from AWS that provides resizable, on-demand virtual machines
running on AWS\'s global infrastructure using hardware virtualization
technology.

**How EC2 Gets Network Access**

When EC2 launches:

- It is attached to a subnet

- Subnet decides network access

- Security group controls traffic

**1. Web Tier - React + Nginx**

Run on Web EC2:

> sudo apt update
>
> sudo apt install nginx git nodejs npm -y
>
> git clone https://github.com/rajcocvs/Three-Tier.git
>
> cd Three-Tier/application-code/web-tier
>
> npm install
>
> npm run build
>
> sudo rm -rf /var/www/html/\*
>
> sudo cp -r build/\* /var/www/html/
>
> sudo systemctl enable nginx

Configure Nginx to serve React and proxy /api/ calls to the Internal
ALB. Replace the DNS with your actual Internal ALB DNS.

sudo nano /etc/nginx/sites-available/default

server {

listen 80;

server_name \_;

root /var/www/html;

index index.html;

location / {

try_files \$uri /index.html;

}

location /api/ {

proxy_pass
http://internal-Internal-ALB-837007420.ap-south-1.elb.amazonaws.com/;

proxy_set_header Host
internal-Internal-ALB-837007420.ap-south-1.elb.amazonaws.com;

proxy_set_header X-Real-IP \$remote_addr;

proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;

proxy_set_header X-Forwarded-Proto \$scheme;

}

}

sudo nginx -t

sudo systemctl restart nginx

Verify from Web EC2:

curl http://localhost

curl http://localhost/api/health

curl http://localhost/api/transaction

**2.App Tier - Node.js Backend:**

SSH to the App EC2 from the Web EC2 bastion, then run:

sudo apt update

sudo apt install nodejs npm git mysql-client -y

git clone https://github.com/rajcocvs/Three-Tier.git

cd Three-Tier/application-code/app-tier

npm install

npm install mysql2

sed -i \"s/require(\'mysql\')/require(\'mysql2\')/g\"
TransactionService.js

Configure database connection in DbConfig.js. Replace the DB host with
your DB EC2 private IP.

sudo nano DbConfig.js

module.exports = Object.freeze({

DB_HOST : \'10.0.21.234\',

DB_USER : \'webapp\',

DB_PWD : \'YourStrongPassword123!\',

DB_DATABASE : \'webappdb\'

})

Start the backend with PM2 and save it for reboot/AMI/ASG use:

sudo npm install -g pm2

pm2 delete all \|\| true

pkill node \|\| true

pm2 start index.js \--name app-tier

pm2 save

pm2 startup

\# Run the command printed by pm2 startup, then run:

pm2 save

Verify app and database access from App EC2:

curl http://localhost:4000/health

mysql -h 10.0.21.234 -u webapp -p webappdb -e \"SELECT \* FROM
transactions;\"

curl -X POST http://localhost:4000/transaction -H \"Content-Type:
application/json\" -d \'{\"amount\":\"500\",\"desc\":\"app tier
test\"}\'

curl http://localhost:4000/transaction

**3.Database Tier - MySQL EC2**

Run these commands on the DB EC2 instance.

sudo apt update

sudo apt install mysql-server -y

sudo systemctl enable mysql

sudo systemctl start mysql

Allow MySQL to listen on the private network:

sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf

\# Set this under \[mysqld\]

bind-address = 0.0.0.0

sudo systemctl restart mysql

sudo ss -tulnp \| grep 3306

Create database, app user, and table. Use subnet-based users so Auto
Scaling app instances can connect.

sudo mysql

CREATE DATABASE IF NOT EXISTS webappdb;

CREATE USER IF NOT EXISTS \'webapp\'@\'10.0.11.%\' IDENTIFIED BY
\'YourStrongPassword123!\';

CREATE USER IF NOT EXISTS \'webapp\'@\'10.0.12.%\' IDENTIFIED BY
\'YourStrongPassword123!\';

GRANT ALL PRIVILEGES ON webappdb.\* TO \'webapp\'@\'10.0.11.%\';

GRANT ALL PRIVILEGES ON webappdb.\* TO \'webapp\'@\'10.0.12.%\';

FLUSH PRIVILEGES;

USE webappdb;

CREATE TABLE IF NOT EXISTS transactions (

id INT NOT NULL AUTO_INCREMENT,

amount DOUBLE NOT NULL,

description VARCHAR(255) NOT NULL,

PRIMARY KEY (id)

);

SHOW TABLES;

SELECT user, host FROM mysql.user WHERE user=\'webapp\';

EXIT;

**Chapter 3 --- High Availability**

High Availability (HA) means your system keeps running even when
individual components fail. The goal is to eliminate every single point
of failure so that users never experience downtime. In AWS terms, HA is
achieved by spreading everything across multiple Availability Zones
(AZs) --- physically separate data centers within the same region.

Here\'s how HA works across each tier of your 3-tier architecture ---
first a normal traffic diagram, then what happens when AZ A fails
completely.

**External Load Balancer:**

![](media/image10.png){width="6.268055555555556in"
height="1.0333333333333334in"}

**Internal Load Balancer:**

![](media/image11.png){width="6.268055555555556in"
height="1.3576388888888888in"}

During normal operation, the External ALB splits traffic equally --- 50%
goes to AZ A, 50% to AZ B. Both tiers handle live traffic
simultaneously. Now here\'s the critical part --- what happens the
moment AZ A goes down entirely:

![](media/image13.svg){width="6.268055555555556in"
height="3.611111111111111in"}

The user sends a request as normal --- they have no idea anything is
wrong. The request arrives at the entry point of your infrastructure
just like any other day.

External ALB --- The Brain of Failover:

This is where failover actually begins. The ALB continuously pings every
registered EC2 target with health checks. When AZ A goes down:

- ALB sends a health check to Web EC2 in AZ A --- no response

- After 2 consecutive failures → marks AZ A targets as unhealthy

- Automatically stops routing traffic to AZ A

- All traffic redirected to AZ B --- no human involved

**Test High Availability:**

- Stopped one EC2 instance manually.

- ALB health check detected failure.

- Traffic redirected automatically to healthy instance.

**Chapter 4 --- Auto Scaling Web Application:**

Auto Scaling in AWS automatically adjusts the number of EC2 instances
based on application traffic and workload.

Purpose:

- maintain application availability

- improve performance

- reduce manual intervention

- optimize cost

This project extends the Highly Available Architecture by adding
automatic scalability.

![](media/image14.png){width="6.268055555555556in"
height="3.013888888888889in"}

**Launch Template:**

A Launch Template stores EC2 configuration used by Auto Scaling Group to
launch new instances automatically.

**AMI, Launch Template, and Auto Scaling:**

Create AMIs only after each tier is fully working.

![](media/image15.png){width="6.268055555555556in"
height="0.6277777777777778in"}

\# App AMI verification before Create Image

pm2 list

systemctl is-enabled pm2-root

curl http://localhost:4000/health

curl <http://localhost:4000/transaction>

For each new AMI, create a new Launch Template version and update the
ASG:

![](media/image16.png){width="6.268055555555556in"
height="1.0659722222222223in"}

**Final Verification Checklist**

![](media/image17.png){width="6.268055555555556in"
height="1.6388888888888888in"}

**Chapter 5 -- CLI for network components**

\# Configure AWS CLI

aws configure

\# Create EC2 Instance

aws ec2 run-instances \\

\--image-id ami-07a00cf47dbbc844c \\

\--instance-type t2.micro \\

\--key-name Key \\

\--subnet-id subnet-0dec8e731918ded40 \\

\--security-group-ids sg-09a9785aaa5de4cc2 \\

\--associate-public-ip-address \\

\--count 1

\# View Instances

aws ec2 describe-instances

\# Start Instance

aws ec2 start-instances \--instance-ids i-xxxxxxxx

\# Stop Instance

aws ec2 stop-instances \--instance-ids i-xxxxxxxx

\# Reboot Instance

aws ec2 reboot-instances \--instance-ids i-xxxxxxxx

\# Terminate Instance

aws ec2 terminate-instances \--instance-ids i-xxxxxxxx

CUSTOM VPC:

aws ec2 create-vpc \--cidr-block 10.0.0.0/16 \--tag-specification
\'ResourceType=vpc,Tags=\[{Key=Name,Value=Pavi-vpc}\]\'

CREATE INTERNET GATEWAY (IGW)

> aws ec2 create-internet-gateway
>
> aws ec2 create-tags \--resources igw-0613339b7f7f05dc6 \--tags
> Key=Name,Value=Pavi-IG
>
> aws ec2 attach-internet-gateway \--internet-gateway-id
> igw-0613339b7f7f05dc6 \--vpc-id vpc-0c1771f0b78fb968e
>
> aws ec2 describe-internet-gateways

CREATE SUBNET IN AMAZON WEB SERVICES USING AWS CLI

aws ec2 create-subnet \--vpc-id vpc-0c1771f0b78fb968e \--cidr-block
10.0.1.0/24 \--availability-zone ap-south-1a

aws ec2 create-tags \--resources subnet-0828c21526b16498d \--tags
Key=Name,Value=Public-Subnet1

Create Route Table in Amazon Web Services Using AWS CLI

aws ec2 create-route-table \--vpc-id vpc-0c1771f0b78fb968e

aws ec2 create-tags \--resource rtb-0c472489a69e81be1 \--tags
Key=Name,Value=Public-routetable

Add Internet Route -Public

aws ec2 create-route \--route-table-id rtb-0c472489a69e81be1
\--destination-cidr-block 0.0.0.0/0 \--gateway-id igw-0613339b7f7f05dc6

Associate Route Table with Subnet

aws ec2 associate-route-table \--route-table-id rtb-0c472489a69e81be1
\--subnet-id subnet-0828c21526b16498d

Add Internet Route -Private

aws ec2 create-route \--route-table-id rtb-09381255b1520383b
\--destination-cidr-block 0.0.0.0/0 \--nat-gateway-id
nat-023ae43a7af7fefb5

aws ec2 associate-route-table \--route-table-id rtb-09381255b1520383b
\--subnet-id subnet-01a2370b8834886a2

Create NAT Gateway in Amazon Web Services Using AWS CLI:

aws ec2 allocate-address \--domain vpc

aws ec2 create-nat-gateway \--subnet-id subnet-0828c21526b16498d
\--allocation-id eipalloc-0b336a534ddb5975b

aws ec2 create-tags \--resources nat-023ae43a7af7fefb5 \--tags
Key=Name,Value=Pavi-NAT

Create Security Group in Amazon Web Services Using AWS CLI

aws ec2 create-security-group \--group-name Bastion-SG \--description
\"Security group for Bastion host\" \--vpc-id vpc-0c1771f0b78fb968e

aws ec2 create-tags \--resources
[sg-09c93199dfac8e7b5](https://ap-south-1.console.aws.amazon.com/vpcconsole/home?region=ap-south-1#SecurityGroup:groupId=sg-09c93199dfac8e7b5)
\--tags Key=Name,Value=Bastion-SG

aws ec2 authorize-security-group-ingress \--group-id
sg-09c93199dfac8e7b5 \--protocol tcp \--port 22 \--cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \--group-id
sg-09c93199dfac8e7b5 \--protocol tcp \--port 80 \--cidr 0.0.0.0/0

Instance Creation

aws ec2 run-instances \--image-id ami-07a00cf47dbbc844c \--instance-type
t2.micro \--key-name Key \--subnet-id
[subnet-0828c21526b16498d](https://ap-south-1.console.aws.amazon.com/vpcconsole/home?region=ap-south-1#SubnetDetails:subnetId=subnet-0828c21526b16498d)
\--security-group-ids sg-09c93199dfac8e7b5
\--associate-public-ip-address \--count 1 \--tag-specifications
\'ResourceType=instance,Tags=\[{Key=Name,Value=Pavi-EC2}\]\'

**Chapter 6 - AWS Application Load Balancer (ALB)**

An Application Load Balancer (ALB) is a Layer 7 load balancer provided
by Amazon Web Services.

It distributes HTTP/HTTPS traffic across multiple backend targets such
as:

- EC2

- Containers

- ECS

- EKS

- Lambda

- IP targets

ALB makes routing decisions based on:

- URL path

- Hostname

- HTTP headers

- Query strings

- Source IP

------------------------------------------------------------------------

Why ALB is Used

Benefits

- High availability

- Auto scaling support

- SSL termination

- Intelligent routing

- Microservices support

- Health checks

- Multi-AZ architecture

**ALB Routing Types:**

**1. Path-Based Routing**

Traffic is routed based on URL path.

Example

/api/\* → Backend API Servers\
/admin/\* → Admin Servers\
/images/\* → Image Service

Demo Architecture

User Request:\
medicojobs.online/api/users\
\
ALB Listener:\
IF path = /api/\*\
THEN forward to API Target Group

**2. Host-Based Routing**

Routes traffic based on domain name.

**Example**

api.medicojobs.online → API Servers\
admin.medicojobs.online → Admin Servers\
app.medicojobs.online → Frontend

**Demo**

IF Host Header = api.medicojobs.online\
THEN forward to API Target Group

**3. Query String Routing**

Routes traffic using URL query parameters.

**Example**

example.com?version=v1\
example.com?env=prod

**Demo**

IF query string version=v2\
THEN route to Version2 Target Group

**5. Source IP Routing:**

Routes requests based on client IP address.

Example

192.168.1.0/24 → Internal Application

Use Cases

- Office-only apps

- Regional routing

- Security filtering

**Chapter 7 - AWS Route 53**

Amazon Web Services Route 53 is a highly available and scalable DNS
(Domain Name System) web service.

It is used to:

- Register domain names

- Manage DNS records

- Route internet traffic

- Perform health checks

- Enable failover and load balancing

------------------------------------------------------------------------

Why It Is Called Route 53

- Route → Routes internet traffic

- 53 → DNS uses port 53

------------------------------------------------------------------------

What Is DNS?

DNS converts domain names into IP addresses.

Example

google.com → 142.250.183.14

Without DNS:

- Users must remember IP addresses.

With DNS:

- Users use easy domain names.

**1. Domain Registration**

You can purchase domains using Route 53.

**Example Domains**

- medicojobs.online

- example.com

- company.in

**2. Hosted Zones**

A hosted zone stores DNS records for a domain.

Types

Public Hosted Zone

Accessible from the internet.

Example:

medicojobs.online

Private Hosted Zone

Used only inside VPCs.

Example:

internal.medicojobs.local

**3. DNS Records**

Records map domains to AWS resources.

------------------------------------------------------------------------

**Common Record Types**

  ------------------------------------
  **Record**   **Purpose**
  ------------ -----------------------
  A            Maps domain → IPv4

  AAAA         Maps domain → IPv6

  CNAME        Maps one domain →
               another

  MX           Mail server records

  TXT          Verification/security

  NS           Name servers

  PTR          Reverse DNS

  SOA          Zone authority info
  ------------------------------------

------------------------------------------------------------------------

**A Record**

medicojobs.online → 3.110.20.15

Maps domain to IPv4 address.

------------------------------------------------------------------------

**CNAME Record**

api.medicojobs.online\
↓\
backend.elb.amazonaws.com

Maps domain to another domain.

**Alias Record**

AWS-specific feature.

Used to connect:

- ALB

- CloudFront

- S3 static websites

- API Gateway

Example

medicojobs.online\
↓\
ALB DNS Name

Benefits

- Free queries

- Automatic IP updates

- Better AWS integration

**Route 53 Routing Policies**

1\. Simple Routing

Single resource.

Example

example.com → One ALB

------------------------------------------------------------------------

2\. Weighted Routing

Distributes traffic by percentage.

Example

80% → Server A\
20% → Server B

Use Cases

- Blue/Green deployment

- Canary testing

------------------------------------------------------------------------

3\. Latency-Based Routing

Routes users to nearest AWS region.

Example

India User → Mumbai Region\
US User → Virginia Region

Benefits:

- Lower latency

- Faster response

------------------------------------------------------------------------

4\. Failover Routing

Used for disaster recovery.

Example

Primary Server Healthy?\
YES → Use Primary\
NO → Use Backup

Requires health checks.

------------------------------------------------------------------------

5\. Geolocation Routing

Routes traffic based on user location.

Example

India → Indian Website\
US → US Website

------------------------------------------------------------------------

6\. Geoproximity Routing

Routes based on geographic distance.

Can shift traffic using bias.

------------------------------------------------------------------------

7\. Multi-Value Routing

Returns multiple healthy IPs.

Provides:

- Basic load balancing

- High availability
