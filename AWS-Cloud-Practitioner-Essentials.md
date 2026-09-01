# AWS Cloud Practitioner Essentials

## Introduction

**AWS Cloud Practitioner Essentials** is the foundational starting point for understanding **Amazon Web Services (AWS)** and cloud computing.

The purpose of this learning module is not to become an AWS specialist, but to establish the core knowledge required to understand how cloud infrastructure, services, security, pricing, and architecture work.

For a future **Data Engineer and AI Engineer**, this foundation is important because modern data and AI platforms increasingly rely on cloud infrastructure. AWS provides services for storage, databases, compute, networking, data processing, analytics, machine learning, security, and monitoring.

## Learning Objective

By completing this module, I should be able to:

- Explain the fundamental concepts of cloud computing.
- Understand the AWS global infrastructure.
- Identify the purpose of major AWS services.
- Understand core AWS security and identity concepts.
- Explain the AWS Shared Responsibility Model.
- Understand basic AWS pricing and cost-management concepts.
- Recognize common cloud architecture principles.
- Identify AWS services that are particularly relevant to Data Engineering.
- Understand how AWS fits into modern data and AI architectures.

## Relevance to My Engineering Path

This module forms the **AWS foundation** for my broader engineering roadmap:

**Data Analysis → Data Engineering → AI Engineering**

The focus is therefore on **understanding**, rather than memorizing, AWS services.

Particular attention should be given to services and concepts that will become important later in the Data Engineering path, including:

**S3 → Glue → Athena → Redshift → Kinesis → EMR → IAM → VPC → CloudWatch**

This knowledge will provide the foundation for progressing to more advanced AWS data engineering technologies and eventually designing and building production-grade cloud data and AI architectures.

## Knowledge Base Principle

> **Understand the problem first, then understand which AWS service solves it.**

The objective of this module is to develop **cloud engineering thinking**, not simply AWS service recognition.

---

### Definition of Cloud Computing

Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing. 

### Cloud Deployment Types

* Cloud-based Deployment
* On-premises Deployment
* Hybrid Deployment

### The Six Advantages of Cloud Computing

AWS identifies six key advantages of cloud computing:

**1. Trade Capital Expense for Variable Expense**

Instead of making large upfront investments in physical infrastructure and data centers (**CAPEX**), cloud computing allows you to pay for computing resources as you use them (**variable expense / OPEX**).

**2. Benefit from Massive Economies of Scale**

Cloud providers such as AWS aggregate the usage of many customers. This allows AWS to achieve economies of scale and offer lower variable costs than most organizations could achieve by operating their own infrastructure.

**3. Stop Guessing About Capacity**

Cloud computing eliminates the need to predict infrastructure capacity years in advance. Resources can be scaled up or down based on actual demand, reducing both over-provisioning and capacity shortages.

**4. Increase Speed and Agility**

Cloud resources can be provisioned within minutes instead of requiring weeks or months to purchase, install, and configure physical infrastructure. This allows organizations to experiment, develop, and deploy much faster.

**5. Stop Spending Money Running and Maintaining Data Centers**

AWS manages the underlying physical infrastructure, allowing organizations to spend less time and money on activities such as maintaining servers, hardware, power, cooling, and physical data centers.

**6. Go Global in Minutes**

AWS provides a global infrastructure that allows applications and workloads to be deployed across multiple geographic locations quickly. This can improve availability, reduce latency, and provide a better experience for users around the world.

### Quick Memory Aid

**CAPEX → SCALE → CAPACITY → SPEED → DATA CENTERS → GLOBAL**

1. **Trade CAPEX for variable expense**
2. **Massive economies of scale**
3. **Stop guessing capacity**
4. **Increase speed and agility**
5. **Stop maintaining data centers**
6. **Go global in minutes**

### AWS Regions and Availability Zones

AWS Global Infrastructure consists of physical locations around the world that contain groups of data centers. To learn more about the design of AWS Regions and Availability Zones, choose each of the following two numbered markers. Availability Zones (AZs) are configured as isolated resources, and they are each equipped with independent power, networking, and connectivity.

### AWS Shared Responsibility Model

### Overview

The **AWS Shared Responsibility Model** defines how security and compliance responsibilities are divided between **AWS and the customer**.

AWS is responsible for **security of the cloud**, while the customer is responsible for **security in the cloud**.

The exact responsibilities of the customer depend on the AWS services being used. The more AWS manages on behalf of the customer, the less infrastructure the customer needs to manage themselves.

### 1. AWS Responsibility — Security of the Cloud

AWS is responsible for protecting the infrastructure that runs AWS Cloud services.

This includes:

- Physical data centers
- Physical security
- Hardware
- Networking infrastructure
- AWS infrastructure software
- Virtualization layer
- Facilities where AWS services operate

AWS operates, manages, and controls the underlying infrastructure used to provide AWS services. 

### AWS Example

If an AWS customer uses Amazon EC2, AWS is responsible for the physical server, data center, networking infrastructure, and virtualization layer that support the EC2 service.

### 2. Customer Responsibility — Security in the Cloud

The customer is responsible for securing their use of AWS services.

Customer responsibilities can include:

- Customer data
- Identity and access management
- IAM permissions
- Application security
- Operating system security
- Security configurations
- Network configuration
- Encryption
- Security group configuration
- Patching, where applicable
- Compliance requirements

The customer's responsibilities vary depending on which AWS services are selected. :contentReference[oaicite:2]{index=2}

### 3. Responsibility Depends on the Service

One of the most important concepts is:

> **The customer does not have the same security responsibilities for every AWS service.**

AWS manages more of the underlying infrastructure when customers use highly managed or abstracted services.

For example:

### Amazon EC2

With EC2, the customer has greater responsibility because the customer manages the guest operating system and applications.

The customer may be responsible for:

- Operating system updates
- Security patches
- Applications
- Network configuration
- Security groups
- Access permissions

AWS remains responsible for the underlying infrastructure. :contentReference[oaicite:3]{index=3}

### Amazon S3

With Amazon S3, AWS manages the underlying infrastructure, operating system, and platform.

The customer is responsible for aspects such as:

- Data
- Data classification
- Access permissions
- Encryption configuration
- IAM policies

This demonstrates how responsibility changes depending on the service being used. :contentReference[oaicite:4]{index=4}

### 4. Security of the Cloud vs Security in the Cloud

The easiest way to remember the model is:

| AWS | Customer |
|---|---|
| **Security of the Cloud** | **Security in the Cloud** |
| Physical infrastructure | Customer data |
| Data centers | IAM |
| Hardware | Applications |
| Networking infrastructure | Operating systems where applicable |
| Virtualization | Security configuration |
| AWS infrastructure | Encryption and permissions |

### 5. Why the Model Matters

The Shared Responsibility Model allows AWS to manage the underlying infrastructure while customers retain control over the security of their workloads and data.

This reduces the customer's operational burden because AWS manages many infrastructure-level security controls. However, using AWS does **not** mean that AWS is responsible for all security.

The customer must understand which responsibilities remain theirs for every AWS service they use. :contentReference[oaicite:5]{index=5}

### Key Principle

> **AWS secures the cloud. The customer secures what they put in the cloud.**

A more precise AWS interpretation is:

**AWS = Security of the Cloud**

**Customer = Security in the Cloud**

The division of responsibility changes depending on the AWS service being used.

### Cloud Practitioner Exam Focus

Remember these three points:

1. **AWS is responsible for security of the cloud.**
2. **The customer is responsible for security in the cloud.**
3. **Customer responsibilities vary depending on the AWS services used.**

### Memory Aid

```
                 AWS CLOUD
                     │
        ┌────────────┴────────────┐
        │                         │
     AWS                         CUSTOMER
        │                         │
 Security OF                  Security IN
  the Cloud                    the Cloud
        │                         │
 Infrastructure                Data
 Hardware                      IAM
 Networking                    Applications
 Data Centers                  Configuration
 Virtualization                Permissions
```

## Amazon Elastic Compute Cloud (Amazon EC2)

### Overview

**Amazon Elastic Compute Cloud (Amazon EC2)** is an AWS service that provides **resizable compute capacity in the cloud**.

EC2 allows you to run virtual servers, called **instances**, without having to purchase or maintain physical servers.

> **EC2 = Virtual servers in the AWS Cloud**

---

### What Does EC2 Provide?

An EC2 instance provides computing resources such as:

- **CPU** — Processing power
- **Memory (RAM)** — Working memory
- **Storage** — Data storage options
- **Networking** — Connectivity to other systems and the internet
- **Operating System** — Such as Linux or Windows

You can select an instance configuration based on the workload you need to run.

---

### Why Use EC2?

EC2 provides several important capabilities:

- **Elasticity** — Increase or decrease compute capacity as demand changes.
- **Scalability** — Run more or larger instances as workloads grow.
- **Flexibility** — Choose different instance types, operating systems, and configurations.
- **Pay-as-you-go pricing** — Pay for compute resources according to the pricing model selected.
- **Control** — Customers have significant control over the operating system and software running on the instance.

---

### EC2 and the Shared Responsibility Model

EC2 is a good example of how the **AWS Shared Responsibility Model** works.

### AWS Manages

- Physical servers
- Data centers
- Physical networking
- Physical security
- Underlying virtualization infrastructure

### Customer Manages

Depending on the configuration, the customer is responsible for:

- Guest operating system
- Operating-system patches
- Applications
- Installed software
- Security configuration
- Customer data
- Access permissions

Therefore, EC2 generally gives the customer **more management responsibility** than highly managed services such as Amazon S3.

---

### EC2 Instance Types

AWS provides different instance families designed for different workloads.

### General Purpose

Provides a balance of:

- Compute
- Memory
- Networking

### Compute Optimized

Designed for workloads requiring significant **CPU processing power**.

### Memory Optimized

Designed for workloads requiring large amounts of **RAM**.

### Storage Optimized

Designed for workloads requiring high-performance **local storage**.

### Accelerated Computing

Designed for workloads that benefit from specialized hardware such as:

- GPUs
- Other hardware accelerators

---

### EC2 in a Data Engineering Architecture

EC2 can be used to run engineering tools and workloads such as:

```text
                 AWS Cloud
                     │
                    EC2
                     │
        ┌────────────┼────────────┐
        │            │            │
      Python       Apache       Airflow
                    Spark
        │            │            │
        └────────────┼────────────┘
                     │
                    S3
                     │
              Data Lake / Storage

```

## EC2 Instance Types

EC2 instance types are grouped into **five main categories**, each optimized for different workloads:

- **General Purpose** — Balanced compute, memory, and networking for a wide range of workloads.
- **Compute Optimized** — High-performance processors for compute-intensive workloads.
- **Memory Optimized** — Designed for workloads that require large amounts of memory.
- **Accelerated Computing** — Uses hardware accelerators such as GPUs for specialized workloads.
- **Storage Optimized** — Designed for workloads requiring high, fast access to local storage.

### Memory Aid

**General → Compute → Memory → Accelerated → Storage**

---

## Interacting with AWS Services

### Introduction

AWS provides several ways to interact with and manage cloud resources. Whether you are launching an EC2 instance, stopping an instance, or changing its configuration, these actions are ultimately performed through **AWS API requests**.

An **API (Application Programming Interface)** provides predefined methods that allow applications, tools, and users to interact with AWS services.

There are **three main ways to interact with AWS APIs**:

1. **AWS Management Console**
2. **AWS Command Line Interface (AWS CLI)**
3. **AWS Software Development Kits (AWS SDKs)**

Understanding these methods is important because they provide different ways to manage and automate AWS resources.

---

### Learning Objectives

By completing this lesson, you should be able to:

- Explain how to use the **AWS Management Console**, **AWS CLI**, and **AWS SDK** to interact with AWS services.
- Describe the responsibilities of the **customer and AWS** when using virtual machines.
- Explain the difference between **managed and unmanaged services**.

---

## 1. AWS Management Console

The **AWS Management Console** is a web-based graphical user interface (GUI) that allows you to interact with AWS services.

You can use the console to:

- Launch EC2 instances
- Configure AWS resources
- View resources
- Modify settings
- Monitor services
- Manage permissions

It is generally the easiest way for beginners to interact with AWS because it provides a visual interface rather than requiring commands or programming.

```text
User
  │
  ▼
AWS Management Console
  │
  ▼
AWS APIs
  │
  ▼
AWS Services
```
---

## Amazon Machine Images

AMIs are pre-built virtual machine images that have the basic components for what is needed to start an instance. 

### AMI components

An AMI includes the operating system, storage setup, architecture type, permissions for launching, and any extra software that is already installed. You can use one AMI to launch several EC2 instances that all have the same setup.

### Three ways to use AMIs

**AMIs can be used in three ways. **
1. You can create your own by building a custom AMI with specific configurations and software tailored to your needs. 
2. You can use pre-configured AWS AMIs, which are set up for common operating systems and software. 
3. You can purchase AMIs from the AWS Marketplace, where third-party vendors offer specialized software designed for specific use cases.

---

## AWS Pricing Options

## Overview

AWS offers different pricing options to help customers choose the most cost-effective way to use cloud resources.

For **Amazon EC2**, the appropriate pricing option depends mainly on:

- How long the workload will run
- Whether usage is predictable or variable
- Whether the workload can tolerate interruptions
- How much flexibility is required

The main EC2 pricing options covered in AWS Cloud Practitioner training are:

---

## 1. On-Demand Instances

**On-Demand** allows you to pay for compute capacity without making a long-term commitment.

### Best for

- Short-term workloads
- Unpredictable workloads
- Testing and development
- Applications where flexibility is important

### Key idea

> **Pay for what you use, with no long-term commitment.**

**Trade-off:** Highest flexibility, but generally higher cost than commitment-based options.

---

## 2. Reserved Instances

**Reserved Instances** provide a discount when you commit to a consistent amount of EC2 usage for a specified period.

They are suitable when you know that you will need an instance for a long period.

### Best for

- Predictable workloads
- Long-running applications
- Stable production workloads

### Key idea

> **Commit to usage → receive a discount.**

---

## 3. Savings Plans

**Savings Plans** provide discounted pricing in exchange for a commitment to a consistent amount of compute usage over a specified period.

They provide more flexibility than traditional Reserved Instances because the discount can apply across eligible compute usage.

### Best for

- Consistent compute usage
- Long-term workloads
- Organizations wanting commitment-based savings with greater flexibility

### Key idea

> **Commit to compute spending → receive discounted rates.**

---

## 4. Spot Instances

**Spot Instances** allow you to use unused EC2 capacity at significantly discounted prices.

However, AWS can interrupt the instance when the capacity is needed.

### Best for

- Flexible workloads
- Batch processing
- Data processing
- Testing
- Workloads that can tolerate interruptions

### Key idea

> **Very low cost, but the workload must tolerate interruption.**

---

## 5. Dedicated Hosts

A **Dedicated Host** is a physical EC2 server dedicated to a single customer.

This provides greater control over the physical server and can help organizations meet specific licensing or compliance requirements.

### Best for

- Specific licensing requirements
- Compliance requirements
- Workloads requiring dedicated physical infrastructure

### Key idea

> **Dedicated physical server for your AWS workloads.**

---

## Scaling Amazon EC2

**Scalability**
Scalability refers to the ability of a system to handle an increased load by adding resources. You can scale up by adding more power to existing machines, or you can scale out by adding more machines. Scalability focuses on long-term capacity planning to make sure that the system can grow and accommodate more users or workloads as needed.

**Elasticity**
Elasticity is the ability to automatically scale resources up or down in response to real-time demand. A system can then rapidly adjust its resources, scaling out during periods of high demand and scaling in when the demand decreases. Elasticity provides cost efficiency and optimal resource usage at any given moment.

### Amazon EC2 Auto Scaling

Amazon EC2 Auto Scaling automatically adjusts the number of EC2 instances based on changes in application demand, providing better availability. It offers two approaches. Dynamic scaling adjusts in real time to fluctuations in demand. Predictive scaling preemptively schedules the right number of instances based on anticipated demand.

### EC2 Auto Scaling

With EC2 Auto Scaling, you maintain the desired amount of compute capacity for your application by dynamically adjusting the number of EC2 instances based on demand. You can create Auto Scaling groups, which are collections of EC2 instances that can scale in or out to meet your application’s needs.

---

## Directing Traffic with Elastic Load Balancing

## Overview

**Elastic Load Balancing (ELB)** is an AWS service that automatically distributes incoming application traffic across multiple resources, such as EC2 instances.

The purpose of load balancing is to prevent a single EC2 instance from handling all the traffic and to improve the **availability, scalability, and reliability** of an application.

> **ELB = Distribute incoming traffic across multiple resources.**

---

### How Elastic Load Balancing Works

Instead of users connecting directly to individual EC2 instances, they connect to the **load balancer**. The load balancer then distributes incoming requests across the available EC2 instances.

```
                 Users
                   │
                   ▼
          Elastic Load Balancer
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
       EC2 #1   EC2 #2   EC2 #3
          │        │        │
          └────────┼────────┘
                   ▼
              Application
```
### Routing methods

To optimize traffic distribution, ELB uses several routing methods: Round Robin, Least Connections, IP Hash, and Least Response Time. These routing strategies work together for efficient traffic management and optimal application performance.

* **Round Robin** Distributes traffic evenly across all available servers in a cyclic manner.
* **Least Connections** Routes traffic to the server with the fewest active connections, maintaining a balanced load.
* **IP Hash** Uses the client’s IP address to consistently route traffic to the same server.
* **Least Response Time** Directs traffic to the server with the fastest response time, minimizing latency.

### EventBridge

EventBridge is a serverless service that helps connect different parts of an application using events, helping to build scalable, event-driven systems. With EventBridge, you route events from sources like custom apps, AWS services, and third-party software to other applications. EventBridge simplifies the process of receiving, filtering, transforming, and delivering events, so you can quickly build reliable applications.

### Amazon SQS

Amazon SQS is a message queuing service that facilitates reliable communication between software components. It can send, store, and receive messages at any scale, making sure messages are not lost and that other services don't need to be available for processing. In Amazon SQS, an application places messages into a queue, and a user or service retrieves the message, processes it, and then removes it from the queue.

### Amazon SNS

Amazon SNS is a publish-subscribe service that publishers use to send messages to subscribers through SNS topics. In Amazon SNS, subscribers can include web servers, email addresses, Lambda functions, and various other endpoints. You will learn about Lambda in more detail later.