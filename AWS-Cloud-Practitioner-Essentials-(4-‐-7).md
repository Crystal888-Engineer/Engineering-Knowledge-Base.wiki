# AWS Cloud Practitioner Essentials (4 ‐ 7)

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

