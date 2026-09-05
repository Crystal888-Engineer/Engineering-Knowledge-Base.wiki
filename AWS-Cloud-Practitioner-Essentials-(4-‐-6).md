# AWS Cloud Practitioner Essentials (4 ‐ 6)

## AWS Edge Locations, Infrastructure as Code & CloudFormation

### Introduction

In this lesson, you will learn how AWS delivers applications and content efficiently around the world and how infrastructure can be created and managed using code.

You will explore:

- **AWS Edge Locations** — Deliver content closer to users to reduce latency.
- **Infrastructure as Code (IaC)** — Define and manage infrastructure using code instead of manual configuration.
- **AWS CloudFormation** — AWS service that uses templates to automatically create and manage AWS resources.

> **Edge Locations = Performance**  
> **IaC = Automation**  
> **CloudFormation = Infrastructure Management**

## Choosing Regions

Key Considerations when choosing Regions are:

* Compliance
* Proximity
* Features
* Pricing

**Compliance**

Compliance is an important consideration when selecting Regions for deploying business resources. Different geographical locations have varying regulatory requirements and data protection laws that organizations must follow. For example, the General Data Protection Regulation (GDPR) is designed to protect the personal data and privacy of individuals within the European Union (EU). An online retail company operating in the EU would be required to meet GDPR compliance to protect customer data. GDPR compliance includes obtaining proper consent for data collection and providing mechanisms for data access and deletion.

**Proximity**

When selecting a Region, you also want to consider how to achieve low latency for your users. Regions closer to your user base minimize data travel time, which reduces latency and enhances application responsiveness. Choosing a Region or set of Regions farther away from customers could introduce delays, which might impact user satisfaction and overall system efficiency.

**Feature availability**

You also want to consider which specific features and services are available in each Region. AWS is constantly expanding features and services to multiple locations, but not all Regions contain all AWS offerings. For example, AWS GovCloud Regions are specifically designed to meet the compliance and security requirements of US government agencies and their contractors. These Regions have stringent physical, operational, and personnel security controls in place. These controls are only available in specific Regions to meet certain governmental regulatory requirements.

**Pricing**

When selecting a Region, pricing is also a factor that can influence your decision. Some Regions have lower operational costs than others. These operational costs can impact the overall expenses for hosting applications and services. Tax laws and regulations can also play a role in cost. Some Regions might offer tax incentives or have lower tax rates, which can affect customer pricing. Additionally, data sovereignty laws in certain Regions might require data to be stored locally, affecting both compliance and cost.

### Deploying multi-Region and multi-AZ resources

**High availability** 

High availability refers to the capability of a system to operate continuously without failing. In the context of AWS infrastructure, it means that your applications can handle the failure of individual components without significant downtime.

**Agility** 

Agility refers to the ability to quickly adapt to changing requirements or market conditions. With AWS infrastructure in place, you can modify and deploy services rapidly.

**Elasticity**

Elasticity refers to the ability of a system to scale resources up or down automatically in response to changes in demand. AWS infrastructure is set up for you to scale resources up and down on demand.

* **Edge Locations**: A physical location around the world where AWS operates multiple data centers

* **Availability Zone**: Separate, distinct locations with one or more data centers that are engineered to be isolated from failures in other areas.

* **AWS Region**: Locations that cache content to deliver data, video, and applications to users with lower latency.

## Infrastructure and Automation

### CloudFormation

CloudFormation is a service that helps you model and set up your AWS resources so that you can spend less time managing those resources and more time focusing on your applications that run in AWS. With CloudFormation, you can define your infrastructure as code. You create a template that describes all the AWS resources that you want (like Amazon Elastic Compute Cloud (Amazon EC2) instances), and CloudFormation takes care of provisioning and configuring those resources for you.

To learn more, refer to [AWS CloudFormation(opens in a new tab)](https://aws.amazon.com/cloudformation).

### Interacting with AWS resources

As you've learned, there are a number of ways you can operate in the AWS Cloud. To interact with AWS resources, you must invoke AWS APIs. To interact with these APIs, you can use the AWS SDKs, the AWS Command Line Interface (AWS CLI), the AWS Management Console, or IaC tools such as CloudFormation.

### Programmatic access

Programmatic access includes options like the AWS CLI and AWS SDKs. These options are best suited for developers and those familiar with coding languages.

With the AWS CLI, you manage multiple AWS services directly from the command line. You can automate tasks through scripts.

AWS SDKs can help integrate AWS services into your applications by providing APIs for various programming languages. AWS provides documentation and sample code to help you get started with using SDKs.

Use cases for AWS CLI actions and SDKs include the following:

* AWS CLI: Automate routine tasks. For example, you might write a script to provide routine backups for a service such as Amazon Elastic Block Store (Amazon EBS).

* SDKs: Invoke APIs for one part of an application process. For example, you might use an SDK to store user data in an AWS storage service such as Amazon Simple Storage Service (Amazon S3).

### AWS Management Console

The AWS Management Console is a web interface that you use for managing AWS services, offering quick access to services, search functionality, and simplified workflows. The console is a great option for those new to the cloud or users with minimal or no development experience.

Use cases for using the console include the following:

* Billing and cost optimization dashboards and visualizations
* Services focused on graphical representations, like Amazon QuickSight and Amazon Neptune

### Infrastructure as Code

With IaC tools such as CloudFormation, you can automate resource management across your organization with AWS service integrations offering efficient and repeatable resource creation and management.

Use cases for CloudFormation include the following:

* Managing infrastructure with DevOps such as continuous integration and delivery (CI/CD) pipelines
* Scaling resources such as Amazon EC2 instances to multi-Region applications in a consistent, repeatable way.

---

## Introduction to Networking

### Amazon Virtual Private Cloud (Amazon VPC)

An Amazon VPC lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define.

### Subnet

Subnets are used to organize your resources and can be made publicly or privately accessible. A private subnet is commonly used to contain resources like a database storing customer or transactional information. A public subnet is commonly used for resources like a customer-facing website.

### Organizing AWS Cloud Resources

When organizing your resources in the AWS Cloud, you need to be able to group certain functions together and isolate them from the public, or make them available to the public. You've been introduced to what Amazon VPCs do. Next, you will review the benefits.

**Amazon VPC**

With Amazon VPC, you can provision an isolated section of the AWS Cloud. In this isolated section, you can launch resources in a virtual network that you define. It provides three main benefits. It helps increase security because you can secure and monitor connections, screen traffic, and restrict instance access. Amazon VPC gives you full control over your resource placement, connectivity, and security. The convenience of using Amazon VPC means you will spend less time setting up, managing, and validating your virtual network when compared to on-premises network management.

**Benefits of Amazon VPC**
* Increase Security
* Save Time
* Environment Control

**Subnets**

Within an Amazon VPC, you can organize your resources into subsections or subnets. A subnet is a section of an Amazon VPC that can contain resources, such as Amazon EC2 instances. You will learn more about subnets in the next lesson.

**Connecting your resources with an internet gateway**

To allow public traffic from the internet to access your VPC, you attach an internet gateway to the VPC. An internet gateway is a connection between a VPC and the internet. You can think of an internet gateway as being similar to a doorway that customers use to enter the coffee shop. Without an internet gateway, no one can access the resources within your VPC.

**Virtual private gateways**

VPN creates a connection that is more like a secure tunnel through the internet. Using encryption, it hides and protects everything you send and receive from outside eyes. A virtual private gateway is the component in the AWS Cloud that makes it possible for you to connect this protected traffic to enter the VPC. With a VPN connection, your data travels privately and safely, hidden from others using the same route.

With a virtual private gateway, you can establish a VPN connection between your VPC and a private network, such as an on-premises data center or internal corporate network. A virtual private gateway allows traffic into the VPC only if it is coming from an approved network.

![AWS VPC Diagram](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L03_VirtualPrivateGateway.png)

### Virtual Private Cloud (VPC)
A **VPC** is a logically isolated virtual network in AWS where you can securely run and control your AWS resources.

### Virtual Private Gateway
A **Virtual Private Gateway (VGW)** is a VPC component that connects your VPC to another network, such as an on-premises network, through a VPN connection.

### Virtual Private Network (VPN)
A **VPN** creates an encrypted connection between networks or devices, allowing data to travel securely over the internet.

### Connecting to the AWS Cloud

**AWS Client VPN**

AWS Client VPN is a networking service you can use to connect your remote workers and on-premises networks to the cloud. It is a fully managed, elastic VPN service that automatically scales up or down based on user demand. Because it is a cloud VPN solution, you don’t need to install and manage hardware or try to estimate how many remote users to support at one time.

**Benefits:** AWS Client VPN provides advanced authentication, remote access. It is elastic and fully managed.
**Use case:** It can be used to quickly scale remote-worker access.

**AWS Site-to-Site VPN**

Site-to-Site VPN creates a secure connection between your data center or branch offices and your AWS Cloud resources.

**Benefits:** Site-to-Site VPN provides high availability, secure and private sessions, and accelerates applications.
**Use cases:** It can be used for application migration and secure communication between remote locations.

**AWS PrivateLink**

AWS PrivateLink is a highly available, scalable technology that you can use to privately connect your VPC to services and resources as if they were in your VPC. You do not need to use an internet gateway, NAT device, public IP address, Direct Connect connection, or AWS Site-to-Site VPN connection to allow communication with AWS services or resources from your private subnets. Instead, you control the specific API endpoints, sites, services, and resources that are reachable from your VPC.

**Benefits:** AWS PrivateLink helps you secure your traffic and connect with simplified management rules.
**Use case:** It is used for connecting your clients in your VPC to resources, other VPCs, and endpoints.

**AWS Direct Connect**

Direct Connect is a service that makes it possible for you to establish a dedicated private connection between your network and VPC in the AWS Cloud.

**Benefits**: AWS Direct Connect reduces network costs and increases amount of bandwidth.

![AWS Direct Connect](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L3_DirectConnect.png)

### Additional gateway services

**AWS Transit Gateway **

**AWS Transit Gateway** is used to connect your Amazon VPCs and on-premises networks through a central hub. As your cloud infrastructure expands globally, inter-Region peering connects transit gateways together using the AWS Global Infrastructure. To learn more, refer to [AWS Transit Gateways(opens in a new tab)](https://aws.amazon.com/transit-gateway/).

**Network Address Translation (NAT) Gateway**
A NAT gateway is a NAT service. You can use a NAT gateway so that instances in a private subnet can connect to services outside your VPC but external services can't initiate a connection with those instances. To learn more, refer to [NAT gateway(opens in a new tab)](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html).

**Amazon API Gateway**
You learned about Application Programming Interface (API)s earlier. Quick refresher, an API defines how different software systems can interact and communicate with each other. The Amazon API Gateway is an AWS service for creating, publishing, maintaining, monitoring, and securing APIs at any scale. To learn more, refer to [Amazon API Gateway(opens in a new tab)](https://aws.amazon.com/api-gateway/).

## Subnets, Security Groups, and Network Access Control Lists

### Network Traffic in a VPC

**Network traffic refers to the flow of data packets between systems and resources within or outside a network.**

When a user requests information from an application hosted in AWS, the request is transmitted as **data packets** across the network.

Within a **Virtual Private Cloud (VPC)**, traffic is routed through different networking components and is evaluated against security rules before reaching its destination.

For traffic entering or leaving a subnet, one of the controls involved is a **Network Access Control List (Network ACL)**.

A Network ACL contains rules that determine whether traffic should be **allowed or denied** based on factors such as:

- Source or destination
- IP address
- Protocol
- Port
- Direction of traffic

```
Internet
   │
   ▼
Internet Gateway
   │
   ▼
VPC
   │
   ▼
Network ACL
   │
   ▼
Subnet
   │
   ▼
AWS Resource
```
_**The VPC component that checks packet permissions for subnets is a network ACL.**_

![AWS VPC Diagram](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L3_PacketPermission.png)

### Network Access Control Lists (Network ACLs)

**A Network ACL is a virtual firewall that controls inbound and outbound traffic at the subnet level.**

Network ACLs act as a **stateless** layer of network security. This means that **each packet is evaluated independently** against the configured rules. Network ACLs perform **stateless packet filtering**. They remember nothing and check packets that cross the subnet border each way: inbound and outbound.

For example, if an inbound request is allowed, the response traffic is **not automatically allowed**. The outbound traffic must also satisfy the Network ACL's outbound rules.

### Stateless Behaviour

```
Inbound Request
      │
      ▼
Network ACL
      │
   ALLOW ✓
      │
      ▼
   Resource
      │
      ▼
Outbound Response
      │
      ▼
Network ACL
      │
   Checked Again
```
![ACL Diagram](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L3_NACL%20default.png)

![Statless Diagram](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L3_NACLsStateless.png)

When a packet response for that request comes back to the subnet, the network ACL does not remember your previous request. The network ACL checks the packet response against its list of rules to determine whether to allow or deny.

## Security Groups

**Security groups control inbound and outbound traffic at the resource level.**

A **Security Group** is a virtual firewall that protects AWS resources such as **Amazon EC2 instances**. Unlike Network ACLs, which operate at the **subnet level**, security groups operate directly at the **resource level**.

### Stateful Packet Filtering

Security groups are **stateful**.

This means that they **remember the state of network connections**. If an outbound request is allowed, the response traffic is automatically allowed back in, even if there is no separate inbound rule specifically allowing that response.

```
EC2 Instance
     │
     │ Outbound Request
     ▼
Security Group
     │
   ALLOW ✓
     │
     ▼
  Internet
     │
     │ Response
     ▼
Security Group
     │
   ALLOW ✓
     │
     ▼
EC2 Instance
```

![Security Groups](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L3_Security%20Group_Stateful.png)

**Which and How to use **
## Security Groups vs Network ACLs

| Feature | Security Groups | Network ACLs |
|---|---|---|
| **Scope** | Instance/resource level — attached to resources such as EC2 instances | Subnet level — associated with subnets |
| **State** | **Stateful** — remembers the state of connections | **Stateless** — does not remember the state of connections |
| **Rule Types** | Only **allow** rules | Both **allow** and **deny** rules |
| **Return Traffic** | Automatically allowed for an established connection | Must be explicitly allowed by the rules |
| **Uses** | Fine-grained traffic control for individual resources | Broad traffic control for subnets |

### Memory Aid

**Security Group → Resource → Stateful → Allow only**

**Network ACL → Subnet → Stateless → Allow + Deny**

## Global Networking

### Edge networking services

Secure and speedy networking for user-facing application data

Edge networking is the process of bringing information storage and computing abilities closer to the devices that produce that information and the users who consume it. Edge computing is important because organizations often need lower latency access to their data and content. By performing tasks or caching data locally or closer to users, organizations can deliver faster, more responsive experiences while maintaining better control over their infrastructure. There are also many different services that are hosted on the edge, like the DNS service, Amazon Route 53.

## Amazon Route 53

**Amazon Route 53** is a highly available and scalable **Domain Name System (DNS) web service** that helps route users to applications and resources.

Route 53 translates **domain names into the appropriate IP addresses or AWS resources**, allowing users to reach applications without needing to remember IP addresses.

### What Route 53 Does

Route 53 can:

- Route user requests to AWS resources such as **Amazon EC2** instances and **load balancers**.
- Route traffic to resources hosted **outside of AWS**.
- Manage **DNS records** for domain names.
- Register and manage domain names.
- Provide highly available and scalable DNS resolution.

## Amazon CloudFront

**Amazon CloudFront** is a **Content Delivery Network (CDN)** service that delivers websites, applications, videos, images, and other content to users with **low latency, high performance, and reliability**.

CloudFront uses a worldwide network of **Edge Locations** to store cached copies of frequently requested content closer to users. This reduces the distance that data needs to travel and can significantly improve loading times.

### How CloudFront Works

When a user requests content, CloudFront checks whether the requested content is already available at a nearby edge location.

- If the content is **cached**, CloudFront delivers it directly from the edge location.
- If the content is **not cached**, CloudFront retrieves it from the original **origin**, stores a copy at the edge location, and delivers it to the user.

The origin can be an AWS service or infrastructure outside AWS.

### Key Benefits

- **Faster content delivery** — Content is served from locations closer to users.
- **Reduced latency** — Less distance between users and the content they request.
- **Improved scalability** — CloudFront can handle large numbers of requests.
- **Reduced load on the origin** — Cached content does not need to be retrieved from the origin for every request.
- **Improved reliability** — Uses AWS's globally distributed edge network.
- **Cost optimization** — Caching can reduce the amount of data that needs to be transferred from the origin.

### Common Use Cases

#### Streaming Video

Video platforms can use CloudFront to deliver video content efficiently to users around the world, helping provide smooth playback even when many users access the content simultaneously.

#### E-commerce Websites

Online stores can use CloudFront to deliver product images, web pages, JavaScript, and other content quickly. This is particularly useful during periods of high traffic such as major sales events.

#### Mobile Applications

Mobile applications can use CloudFront to deliver application assets, images, maps, and other content with reduced latency, providing a faster experience for users.

### CloudFront and Edge Locations

CloudFront uses **AWS Edge Locations** to cache and deliver content closer to end users.

The more geographically distributed the edge network is, the more likely users are to access content from a location relatively close to them.

### CloudFront and Route 53

**Amazon Route 53** and **Amazon CloudFront** can work together.

- **Route 53** provides DNS and can route users to the appropriate destination.
- **CloudFront** delivers content through AWS's global edge network.

### Key Concept

> **Amazon CloudFront is a CDN that uses globally distributed edge locations and caching to deliver content to users faster and more reliably.**

**Memory Aid:**

**CloudFront → CDN → Edge Locations → Cache → Faster Delivery**

![Route and Cloud Front Image](https://skillbuilder.aws/cds/51e472f9-7e3b-43c2-be8b-8bc24e37a68b/assets/M05_L6_CloudFrontand53.png)

## AWS Global Accelerator

**AWS Global Accelerator** is a networking service that uses the **AWS global network** to improve the **availability, performance, and reliability** of applications for users around the world.

Instead of relying entirely on the public internet, Global Accelerator routes application traffic through the highly available AWS global network. It uses intelligent traffic routing to direct users toward healthy and optimal application endpoints.

> **Global Accelerator = Faster, more reliable global application traffic.**

### How Global Accelerator Works

Global Accelerator provides users with static IP addresses that act as a fixed entry point to an application.

When users connect, Global Accelerator determines an appropriate AWS endpoint and routes their traffic through the AWS global network.

Traffic can be directed to application endpoints such as:

- Amazon EC2 instances
- Elastic Load Balancing load balancers
- AWS Regions
- Other supported AWS resources

### Key Benefits

- **Improved performance** — Traffic can enter the AWS network close to the user and travel across AWS's private global network.
- **Lower latency** — Intelligent routing can help direct traffic through efficient network paths.
- **High availability** — Traffic can be directed to healthy application endpoints.
- **Fast failover** — If an endpoint becomes unhealthy, traffic can be redirected to another healthy endpoint.
- **Global reach** — Helps applications provide a consistent experience to users in different geographic locations.
- **Static IP addresses** — Provides fixed IP addresses that remain the same even when application endpoints change.

### Global Application Example

#### Online Gaming

A global gaming company can use Global Accelerator to reduce latency and improve responsiveness for players in different regions.

Players in locations such as Tokyo, London, and New York can have their traffic routed through AWS's global network toward an appropriate application endpoint.

This can help provide a more consistent gaming experience.

#### Financial Services

A financial services application can use Global Accelerator to improve the availability and performance of critical applications.

If network conditions or an application endpoint in one location become unavailable, traffic can be redirected to a healthy endpoint.

This helps customers maintain access to services such as:

- Account information
- Balance enquiries
- Financial transactions
- Banking applications

### CloudFront vs Global Accelerator

These services are related but solve different problems:

**CloudFront** is primarily used to **deliver and cache content closer to users**.

**Global Accelerator** is primarily used to **optimize network traffic to applications** through the AWS global network.

> **CloudFront → Content delivery and caching**

> **Global Accelerator → Application traffic and network performance**

### Key Concept

> **AWS Global Accelerator improves global application performance and availability by intelligently routing traffic through the AWS global network and providing fast failover when endpoints become unhealthy.**

**Memory Aid:**

**Global Accelerator → Global Network → Intelligent Routing → Lower Latency → Fast Failover**
---

# Introduction to Storage

# Introduction to AWS Storage

## Overview

AWS provides several storage services designed for different types of data and workloads.

The main storage models are:

- **Block Storage** — Storage volumes used like hard drives.
- **Object Storage** — Storage for large amounts of files and unstructured data.
- **File Storage** — Shared file systems that can be accessed by multiple systems.
- **Additional Storage Services** — Services for hybrid storage and disaster recovery.

Choosing the correct storage type depends on how the application needs to **store, access, share, and process data**.

---

## 1. Block Storage

**Block storage** provides storage volumes that can be attached to compute resources such as EC2 instances.

The storage behaves similarly to a physical hard drive and is well suited to applications that require **low-latency access to data**.

Block storage can support capabilities such as:

- Persistent storage
- Encryption
- Backups through snapshots
- Different performance options
- Resizing in supported configurations

### Amazon EC2 Instance Store

**Amazon EC2 Instance Store** provides high-performance block storage that is physically attached to the host running an EC2 instance.

It is primarily intended for **temporary data** because the data is not persistent if the instance or underlying host is stopped, terminated, or otherwise loses the instance store.

> **Instance Store = High performance + Temporary storage**

### Amazon Elastic Block Store (EBS)

**Amazon Elastic Block Store (Amazon EBS)** provides **persistent block storage volumes** that can be attached to EC2 instances.

EBS offers different volume types designed for different performance and workload requirements.

> **EBS = Persistent block storage for EC2**

---

## 2. Object Storage

**Object storage** stores data as individual objects rather than traditional files and blocks.

Each object contains the data itself along with metadata and a unique identifier.

Object storage is particularly useful for storing large amounts of **unstructured data** and can scale to very large datasets.

Common examples include:

- Images
- Videos
- Documents
- Backups
- Log files
- Data lake data

### Amazon Simple Storage Service (S3)

**Amazon S3 (Simple Storage Service)** is AWS's primary object storage service.

S3 is designed to store and retrieve large amounts of data from virtually anywhere.

It is commonly used for:

- Data lakes
- Backups
- Static website content
- Application files
- Analytics data
- Machine learning datasets

> **S3 = Scalable object storage**

---

## 3. File Storage

**File storage** provides shared file systems that can be accessed by multiple users, applications, or compute resources over a network.

It is useful when applications need to work with data using a traditional **file and directory structure**.

> **File storage = Shared files and directories**

### Amazon Elastic File System (EFS)

**Amazon EFS** is a fully managed, scalable file system that uses the **Network File System (NFS)** protocol.

It can be accessed by multiple AWS resources and can also support certain hybrid use cases involving on-premises environments.

> **EFS = Scalable shared file system for AWS**

### Amazon FSx

**Amazon FSx** provides fully managed file systems designed for specific file system technologies.

Examples include:

- **Windows File Server**
- **Lustre**
- **NetApp ONTAP**
- **OpenZFS**

> **FSx = Managed file systems for specialized workloads**

---

## 4. Additional AWS Storage Services

Some AWS storage-related services do not fit neatly into block, object, or file storage but are important for cloud architectures.

## AWS Storage Gateway

**AWS Storage Gateway** is a hybrid-cloud storage service that connects on-premises environments with AWS storage.

It allows organizations to integrate existing on-premises applications and storage environments with AWS Cloud storage.

> **Storage Gateway = Connect on-premises storage with AWS**

---

## AWS Elastic Disaster Recovery

**AWS Elastic Disaster Recovery** helps organizations recover servers and applications into AWS following a disruptive event.

It can support recovery scenarios involving:

- Physical servers
- Virtual servers
- Cloud-based servers

The service is designed to simplify and automate disaster recovery processes.

> **Elastic Disaster Recovery = Recover workloads into AWS**

---

# 5. AWS Storage Service Categories

AWS uses the **Shared Responsibility Model** to determine which security and administrative tasks are handled by AWS and which remain the customer's responsibility.

Storage services can generally be considered in terms of how much infrastructure management AWS performs:

### Fully Managed

AWS handles most of the underlying infrastructure management.

The customer primarily focuses on configuring and using the service.

### Managed

AWS manages significant portions of the service infrastructure, while the customer still has specific configuration and administrative responsibilities.

### Unmanaged

The customer has greater responsibility for managing the environment and underlying resources.

> **More AWS management = Less infrastructure management for the customer.**

---

# Storage Models at a Glance

| Storage Type | AWS Service | Primary Purpose |
|---|---|---|
| **Block** | Amazon EBS | Persistent storage for EC2 |
| **Block** | EC2 Instance Store | High-performance temporary storage |
| **Object** | Amazon S3 | Scalable storage for objects and unstructured data |
| **File** | Amazon EFS | Shared scalable file storage |
| **File** | Amazon FSx | Managed specialized file systems |
| **Hybrid** | AWS Storage Gateway | Connect on-premises environments with AWS storage |
| **Disaster Recovery** | AWS Elastic Disaster Recovery | Recover servers and applications into AWS |

---

### Quick Memory Guide

```
BLOCK
├── EBS
│   └── Persistent
│
└── EC2 Instance Store
    └── Temporary

OBJECT
└── S3
    └── Scalable object storage

FILE
├── EFS
│   └── Shared NFS file system
│
└── FSx
    └── Specialized file systems

ADDITIONAL
├── Storage Gateway
│   └── Hybrid cloud storage
│
└── Elastic Disaster Recovery
    └── Workload recovery
```

# EC2 Instance Store and Amazon Elastic Block Store (Amazon EBS)

## Overview

Amazon EC2 supports two important types of block storage:

- **EC2 Instance Store** — Temporary, high-performance storage physically attached to the EC2 host.
- **Amazon EBS** — Persistent block storage that remains available independently of the EC2 instance.

The most important difference is **data persistence**.

> **Instance Store = Temporary**

> **EBS = Persistent**

---

# 1. Amazon EC2 Instance Store

**EC2 Instance Store** provides block-level storage that is physically connected to the host computer running an EC2 instance.

It is designed for **temporary data** where persistence is not required.

### Key Characteristic: No Data Persistence

Data stored on an instance store volume is lost when the associated EC2 instance is **stopped or terminated**.

Therefore, it should not be used as the primary storage location for important data that needs to survive the lifecycle of an EC2 instance.

### Common Use Cases

Instance Store is well suited for temporary workloads such as:

- Caches
- Buffers
- Temporary files
- Scratch data
- Intermediate processing data

### Benefits

#### High Performance

Because the storage is physically attached to the host, it can provide **very low-latency and high I/O performance**.

#### Cost Effective

Instance Store storage is included with supported EC2 instance types, so there is no separate storage charge for the instance store itself.

#### Temporary Storage

It is useful when data only needs to exist while the EC2 instance is running.

### Remember

> **EC2 Instance Store = Fast + Temporary + Non-persistent**

---

## 2. Amazon Elastic Block Store (Amazon EBS)

**Amazon Elastic Block Store (Amazon EBS)** provides **persistent block-level storage volumes** that can be attached to Amazon EC2 instances.

An EBS volume works similarly to an external hard drive. Unlike Instance Store, the data on an EBS volume remains available when the associated EC2 instance is stopped.

### Key Characteristic: Data Persistence

If an EC2 instance is stopped, the data stored on an attached EBS volume remains available.

This makes EBS suitable for applications where data must be retained.

> **EBS = Persistent block storage for EC2**

### Common Use Cases

EBS is commonly used for:

- Databases
- File systems
- Application data
- Development environments
- Persistent application storage
- Backup and recovery

---

## EBS Snapshots

**Amazon EBS Snapshots** provide point-in-time backups of EBS volumes.

Snapshots can be used to:

- Back up data
- Restore volumes
- Create new EBS volumes
- Copy data between Availability Zones
- Support disaster recovery

EBS snapshots use **incremental backups**, meaning subsequent snapshots store only the blocks that have changed since the previous snapshot.

---

## Benefits of EBS

### Data Portability

EBS volumes can be detached from one EC2 instance and attached to another, subject to AWS attachment and Availability Zone requirements.

### Instance Changes

Because EBS storage is separate from the EC2 instance, you can change the instance configuration while keeping the data on the EBS volume.

### Disaster Recovery

EBS snapshots can be used to create backups and restore data when required.

Snapshots can also support copying data to other Availability Zones or Regions.

### Cost Optimization

EBS provides different volume types and sizes, allowing storage to be selected according to workload requirements and adjusted as needs change.

### Performance Tuning

Different EBS volume types provide different performance characteristics, allowing storage to be selected based on requirements such as:

- IOPS
- Throughput
- Latency
- Workload type

---

### Instance Store vs EBS

| Feature | EC2 Instance Store | Amazon EBS |
|---|---|---|
| **Storage Type** | Block storage | Block storage |
| **Persistence** | **Temporary** | **Persistent** |
| **Physical Location** | Attached to EC2 host | Separate EBS storage infrastructure |
| **Data after Stop** | Lost | Remains available |
| **Data after Termination** | Lost | Generally remains, depending on volume configuration |
| **Performance** | Very high | High and configurable |
| **Backups** | Not designed for persistent backup | EBS Snapshots |
| **Common Uses** | Cache, buffers, scratch data | Databases, applications, file systems |
| **Can detach and reattach** | No | Yes, subject to attachment requirements |

---

### Key Takeaway

The most important concept is **persistence**:

```
EC2 Instance Store
        ↓
Temporary Storage
        ↓
Data is lost when instance stops/terminates


Amazon EBS
        ↓
Persistent Storage
        ↓
Data remains when instance stops

```
## EBS Snapshots

## Overview

**Amazon EBS Snapshots** are point-in-time backups of **Amazon EBS volumes**. They can be used for several purposes, including **disaster recovery, data migration, resizing volumes, and maintaining consistent backups of production workloads**.

EBS snapshots use an **incremental backup approach**. After the initial snapshot, subsequent snapshots only store the blocks of data that have changed since the previous snapshot.

EBS snapshots can also be used to create multiple new EBS volumes. A volume created from a snapshot contains the same data represented by the original volume at the moment the snapshot was taken.

EBS volume snapshots are stored redundantly using **Amazon S3 across multiple Availability Zones**, providing durable storage for the backup data.

---

## Working with EBS Snapshots

Under the **AWS Shared Responsibility Model**, the customer is responsible for planning and managing EBS snapshots as part of their overall backup strategy.

This includes:

- Scheduling regular EBS snapshots.
- Managing snapshot retention.
- Monitoring snapshot-related storage costs.
- Removing snapshots that are no longer required.
- Ensuring sensitive data in snapshots is appropriately protected and encrypted.
- Verifying that snapshots are usable.
- Regularly testing the restoration process.

Effective snapshot management is important because creating backups alone does not guarantee that data can be successfully recovered when needed.

---

## Benefits of EBS Snapshots

### Data Protection and Recovery

EBS snapshots provide **point-in-time backups** that can be used to recover data following events such as:

- Data corruption
- Accidental deletion
- System failures
- Other application or infrastructure problems

This provides an important recovery mechanism for data stored on EBS volumes.

---

### Operational Flexibility

EBS snapshots provide flexibility for a number of storage and infrastructure operations.

They can be used for:

- Creating new EBS volumes.
- Cloning existing volumes.
- Migrating data between Regions.
- Resizing storage environments.
- Sharing data across AWS accounts.

Snapshots therefore provide more than just a backup mechanism; they can also help with infrastructure deployment and data management.

---

### Cost Effectiveness

EBS snapshots use **incremental backups**.

After the first snapshot, only the blocks that have changed since the previous snapshot need to be stored.

This can reduce the amount of storage required for subsequent backups and can help reduce backup storage costs and backup processing time.

> **Incremental snapshots = Store changes rather than creating a complete copy every time.**

---

## Amazon Data Lifecycle Manager

**Amazon Data Lifecycle Manager (Amazon DLM)** can be used to automate the creation, retention, and deletion of EBS snapshots.

Instead of managing snapshots manually, you can create lifecycle policies that determine when snapshots should be created and how long they should be retained.

Amazon DLM can be configured to:

- Create EBS snapshots on a defined schedule.
- Run snapshot creation during off-peak periods.
- Retain snapshots for a specified period.
- Automatically remove older snapshots.
- Help control snapshot storage costs.

Scheduling snapshots during quieter periods can help minimize the potential impact on workloads.

Amazon DLM is particularly useful for **large-scale environments**, where manually creating, tracking, and deleting snapshots would become time-consuming and could lead to configuration errors.

---

### EBS Snapshot Lifecycle

A typical automated snapshot strategy can follow this process:

1. **Create** — Generate an EBS snapshot according to a defined schedule.
2. **Retain** — Keep the snapshot for the required retention period.
3. **Manage** — Monitor backups and associated storage costs.
4. **Delete** — Automatically remove snapshots that are no longer required.

> **Amazon DLM = Automate the EBS snapshot lifecycle.**

---

### Key Concepts

| Concept | Explanation |
|---|---|
| **EBS Snapshot** | Point-in-time backup of an EBS volume |
| **Incremental** | Subsequent snapshots store only changed blocks |
| **Data Recovery** | Snapshots can be used to restore data |
| **Data Migration** | Snapshots can assist with moving data between environments |
| **Volume Creation** | Snapshots can be used to create new EBS volumes |
| **Amazon S3** | Provides the underlying storage for EBS snapshots |
| **Amazon DLM** | Automates snapshot creation, retention, and deletion |
| **Customer Responsibility** | The customer manages the snapshot and backup strategy |

---

### Key Takeaway

> **EBS Snapshots provide point-in-time, incremental backups of EBS volumes and can be used for data protection, recovery, migration, cloning, and storage management.**

**EBS Snapshot → Backup**

**Incremental → Changed blocks**

**Amazon DLM → Automated lifecycle management**

## Amazon Simple Storage Service (S3)

### Introduction

Amazon Simple Storage Service (**Amazon S3**) is a fully managed **object storage service** used to store and retrieve virtually any amount of data.

S3 is designed for **high durability and availability**, with a durability target of **99.999999999% (11 nines)**. It provides features such as:

- Versioning
- Lifecycle management
- Multiple storage classes
- Security and access controls
- Encryption
- Integration with other AWS services

S3 can be used for simple file backups as well as large-scale solutions such as **data lakes, application storage, archiving, and content delivery**.

---

### S3 Objects

An **object** is the basic unit of storage in Amazon S3.

When you upload a file to S3, AWS stores it as an **object**. Objects are stored durably across multiple facilities within the AWS Region where the bucket is located.

An S3 object generally consists of:

- **Data** – the actual file or information being stored
- **Metadata** – information describing the object
- **Key** – the unique identifier used to identify the object within its bucket

Objects can contain almost any type of data, including:

- Images
- Videos
- Documents
- Backups
- Application data
- Logs

Objects can range in size from a few bytes to several terabytes.

### Object Key

Every object has a unique **key** within its bucket.

The key can be thought of as the object's **file name or path**.

Objects can also have additional properties, including:

- Version ID
- Access control information
- User-defined metadata

### Key Point

> **S3 stores data as objects, not as traditional files or blocks.**

---

### S3 Buckets

A **bucket** is the container used to store objects in Amazon S3.

Think of the relationship as:

**Bucket → Objects → Data**

For example:

```
my-company-data
│
├── sales/
│   ├── january.csv
│   └── february.csv
│
├── images/
│   ├── product1.jpg
│   └── product2.jpg
│
└── backups/
    └── database-backup.zip
```

# Amazon S3 Storage Classes and S3 Lifecycle

## Introduction

Amazon S3 provides several **storage classes**, each designed for different combinations of:

- Data access frequency
- Performance requirements
- Availability and resiliency
- Retrieval requirements
- Storage costs
- Data residency requirements
- Archival and long-term retention needs

Choosing the appropriate storage class allows you to balance **performance, availability, and cost** based on how your data is actually used.

---

# Amazon S3 Storage Classes

## 1. S3 Standard

**S3 Standard** is the general-purpose S3 storage class.

It is suitable for data that is accessed frequently and requires high performance.

### Common use cases

- Cloud applications
- Dynamic websites
- Content distribution
- Mobile applications
- Gaming applications
- Big data analytics

When you upload an object without selecting a storage class, **S3 Standard is used by default**.

### Remember

> **S3 Standard = General-purpose, frequently accessed data**

---

## 2. S3 Intelligent-Tiering

**S3 Intelligent-Tiering** is designed for data where access patterns are **unknown, unpredictable, or constantly changing**.

S3 monitors how objects are accessed and automatically moves them between storage tiers to help reduce storage costs.

The tiers include:

- **Frequent Access**
- **Infrequent Access**
- **Archive Instant Access**

### Best use case

Use Intelligent-Tiering when you don't know exactly how often your data will be accessed or when its access frequency changes over time.

### Remember

> **Intelligent-Tiering = AWS automatically optimizes the storage tier based on access patterns.**

---

## 3. S3 Standard-Infrequent Access (Standard-IA)

**S3 Standard-IA** is designed for data that is accessed less frequently but still needs **rapid access when required**.

It provides:

- High durability
- High throughput
- Low latency
- Lower storage cost than S3 Standard
- A retrieval fee when data is accessed

### Common use cases

- Long-term backups
- Disaster recovery data
- Other data that is rarely accessed but must remain quickly available

### Remember

> **Standard-IA = Infrequently accessed + fast retrieval**

---

## 4. S3 One Zone-Infrequent Access (One Zone-IA)

**S3 One Zone-IA** stores data in **a single Availability Zone**.

Because it does not provide the same multi-AZ storage model as Standard-IA, it can be less expensive.

It is appropriate when the data:

- Is accessed infrequently
- Does not require high availability
- Can be recreated or has another copy elsewhere

### Common use cases

- Secondary backups
- Easily recreatable data
- Infrequently accessed data where multi-AZ resiliency is not required

### Remember

> **One Zone-IA = Infrequent access + lower cost + single AZ**

---

## 5. S3 Express One Zone

**S3 Express One Zone** stores data in a **single Availability Zone** and is designed for applications that require extremely fast access to frequently used data.

It provides consistent **single-digit millisecond access** for latency-sensitive workloads.

Compared with S3 Standard, it can provide:

- Up to **10x faster data access**
- Up to **80% lower request costs**

### Best use cases

- Frequently accessed data
- Latency-sensitive applications
- Workloads requiring very fast object access

### Remember

> **S3 Express One Zone = Very high performance + single AZ**

---

## S3 Glacier Storage Classes

S3 Glacier storage classes are designed primarily for **archiving and long-term data retention**.

---

## 6. S3 Glacier Instant Retrieval

**S3 Glacier Instant Retrieval** is intended for data that is **rarely accessed** but still needs **millisecond retrieval** when required.

It can provide significant storage savings compared with S3 Standard-IA while maintaining similar latency and throughput performance.

### Best use cases

- Rarely accessed archives
- Data that must remain immediately retrievable
- Long-term storage where occasional instant access is required

### Remember

> **Glacier Instant Retrieval = Archive data + millisecond retrieval**

---

## 7. S3 Glacier Flexible Retrieval

**S3 Glacier Flexible Retrieval** provides low-cost storage for archived data that might only be accessed **once or twice per year**.

Data can be retrieved using different retrieval options.

### Retrieval times

- **Expedited retrieval:** as little as **1–5 minutes**
- **Bulk retrieval:** approximately **5–12 hours**

Bulk retrievals can be performed at no additional retrieval cost.

### Common use cases

- Backup
- Disaster recovery
- Offsite data storage
- Archives that occasionally need to be retrieved within minutes

### Remember

> **Glacier Flexible Retrieval = Very infrequent access + flexible retrieval times**

---

## 8. S3 Glacier Deep Archive

**S3 Glacier Deep Archive** is the **lowest-cost S3 storage class**.

It is designed for data that must be retained for very long periods but is rarely accessed.

Data may typically be accessed **once or twice per year**, with a default retrieval time of approximately **12 hours**.

It is particularly useful for organizations that need to retain data for **7–10 years or longer**.

### Common use cases

- Regulatory compliance
- Long-term data retention
- Digital preservation
- Financial records
- Healthcare records
- Public-sector archives

### Remember

> **Glacier Deep Archive = Lowest cost + very long-term retention + slow retrieval**

---

## 9. Amazon S3 on Outposts

**Amazon S3 on Outposts** provides S3 object storage within an organization's **on-premises AWS Outposts environment**.

It uses S3 APIs and features while keeping the data close to applications running on-premises.

### Best use cases

- Local data residency requirements
- Applications that need data to remain on-premises
- Workloads where low latency to local applications is important

### Remember

> **S3 on Outposts = S3 object storage in your on-premises Outposts environment**

---

## S3 Storage Class Mental Model

A useful way to think about the storage classes is:

```
Frequently accessed
        │
        ▼
S3 Standard
        │
        ├── Unknown/changing access
        │       ↓
        │   Intelligent-Tiering
        │
        ├── Infrequent but fast access
        │       ↓
        │   Standard-IA
        │
        ├── Infrequent + single AZ
        │       ↓
        │   One Zone-IA
        │
        └── Very fast, latency-sensitive
                ↓
            Express One Zone


Rarely accessed / Archived
        │
        ├── Millisecond retrieval
        │       ↓
        │   Glacier Instant Retrieval
        │
        ├── Retrieval in minutes/hours
        │       ↓
        │   Glacier Flexible Retrieval
        │
        └── Long-term archive
                ↓
            Glacier Deep Archive

```
## Amazon Elastic File System (Amazon EFS)

## Introduction

**Amazon Elastic File System (EFS)** is a fully managed, scalable **file storage service** that can be used with AWS services and on-premises resources.

EFS uses the **Linux Network File System (NFS) protocol** and automatically adjusts its storage capacity as files are added or removed.

It can scale to **petabytes of data** without requiring you to manually provision storage or interrupt applications.

One of the most important characteristics of EFS is that **multiple EC2 instances can access the same file system at the same time**.

### Key Concept

> **EFS = Managed, scalable shared file storage for Linux workloads.**

---

## Amazon EFS Benefits

## 1. Multi-AZ Redundancy

Amazon EFS can automatically replicate data across **multiple Availability Zones within an AWS Region**.

This provides:

- High availability
- Built-in redundancy
- Protection against an Availability Zone failure
- Continuous access to the file system

### Remember

> **EFS Standard = Multi-AZ file storage and high availability**

---

## 2. Shared Access

EFS allows **multiple EC2 instances to connect to and use the same file system simultaneously**.

It supports thousands of concurrent NFS connections.

This makes EFS particularly useful for:

- Distributed applications
- Shared application data
- Collaborative workloads
- Applications running across multiple EC2 instances

### Example

```
             Amazon EFS
                 │
       ┌─────────┼─────────┐
       │         │         │
       ▼         ▼         ▼
    EC2 #1     EC2 #2     EC2 #3
       │         │         │
       └──── Shared Files ─┘
```

## Amazon FSx

### Introduction

**Amazon FSx** is a fully managed AWS service for launching, running, and scaling **high-performance file systems** in the cloud.

Unlike Amazon EFS, which primarily uses the **NFS protocol**, Amazon FSx supports several different file-system technologies and protocols.

Amazon FSx supports:

- **Windows File Server**
- **NetApp ONTAP**
- **OpenZFS**
- **Lustre**

AWS manages much of the underlying infrastructure, including:

- Hardware provisioning
- Patching
- Backups
- Scaling and infrastructure management

This makes FSx useful when an application requires the features, compatibility, or performance of a particular file system without requiring you to manage the underlying infrastructure yourself.

### Key Concept

> **FSx = Fully managed, high-performance file systems for different workloads and file-system technologies.**

---

# Amazon FSx Benefits

## 1. File System Integration

FSx supports **industry-standard file-system protocols and technologies**.

This allows organizations to integrate existing:

- Applications
- Workflows
- Development tools
- File-based workloads

without necessarily having to redesign them for AWS.

---

## 2. Managed Infrastructure

Amazon FSx is a **fully managed service**.

AWS handles much of the infrastructure management, reducing the operational work required to run traditional file systems.

This includes activities such as:

- Hardware provisioning
- Patching
- Backups
- Infrastructure management

### Remember

> **FSx = AWS manages the underlying file-system infrastructure.**

---

## 3. Scalable Storage

Amazon FSx can dynamically adjust resources to accommodate changing workload requirements.

This reduces the need for:

- Complex capacity planning
- Manual infrastructure management
- Constant hardware provisioning

### Key Point

> **FSx can scale with workload requirements.**

---

## 4. Cost Effective

FSx provides pricing and storage-management capabilities designed to help control costs.

Automated tiering can move **infrequently accessed data to lower-cost storage tiers**.

This means organizations can optimize costs by keeping frequently accessed data on appropriate high-performance storage while moving less frequently used data to cheaper tiers.

### Remember

> **FSx = Managed performance + automated cost optimization**

---

## Amazon FSx File Systems

Amazon FSx provides four main file-system options.

```text
                    Amazon FSx
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
 Windows File       NetApp ONTAP      OpenZFS
 Server                                  │
        │               │                │
        └───────────────┼────────────────┘
                        ▼
                     Lustre
```
## AWS Storage Gateway

## Introduction

**AWS Storage Gateway** is a **hybrid cloud storage service** that connects on-premises environments with AWS Cloud storage.

It allows organizations to extend their existing local storage environment into AWS while maintaining **low-latency access to frequently used data**.

Storage Gateway is particularly useful when an organization wants to continue using existing on-premises applications and storage workflows while taking advantage of AWS Cloud storage.

### Common Hybrid Cloud Use Cases

- Moving backups to the cloud
- Using on-premises file shares backed by cloud storage
- Providing on-premises applications with low-latency access to data stored in AWS
- Archiving data in the cloud
- Supporting disaster recovery

### Key Concept

> **Storage Gateway = Bridge between on-premises storage and AWS Cloud storage.**

---

## Benefits of AWS Storage Gateway

## 1. Seamless Integration

Storage Gateway connects on-premises applications and existing workflows with AWS Cloud storage.

This allows organizations to adopt cloud storage while minimizing changes to their existing applications and processes.

---

## 2. Improved Data Management

Storage Gateway provides centralized management for hybrid storage environments.

It can help organizations improve:

- Data accessibility
- Storage management
- Security
- Compliance

---

## 3. Local Caching

Storage Gateway can maintain frequently accessed data locally.

This provides **low-latency access** to commonly used information while less frequently accessed data can remain in AWS Cloud storage.

### Mental Model

```
Frequently used data
        ↓
 Local cache
        ↓
 Fast local access

Less frequently used data
        ↓
 AWS Cloud storage

```
---

## AWS Elastic Disaster Recovery

## Introduction

**AWS Elastic Disaster Recovery (AWS DRS)** is a disaster recovery service that continuously replicates critical workloads to AWS.

It uses **block-level data replication** to copy server data to AWS, allowing workloads to be recovered quickly when a disruption occurs.

Elastic Disaster Recovery supports both:

- Physical servers
- Virtual servers

It is particularly useful for organizations where **system availability and rapid recovery are critical**.

### Key Concept

> **Elastic Disaster Recovery = Continuously replicate workloads to AWS so they can be rapidly recovered after a disruption.**

---

## How Elastic Disaster Recovery Works

At a high level:

```
Production Server
       │
       │ Continuous
       │ block-level replication
       ▼
      AWS
       │
       │ Disaster / outage
       ▼
Recovery Instances
       │
       ▼
Workload Restored
```