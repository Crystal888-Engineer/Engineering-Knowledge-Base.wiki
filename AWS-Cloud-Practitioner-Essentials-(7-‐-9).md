# AWS Cloud Practitioner Essentials (7 ‐ 9)

***
## Relational Database Services

## Introduction

AWS provides **fully managed relational database services** that reduce the amount of database administration you need to perform while providing strong availability, security, and scalability.

AWS supports widely used relational database engines such as:

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- MariaDB

This makes it easier to migrate existing relational databases to AWS without completely changing the database technology your applications use.

### Key Concept

> **Managed relational database = AWS handles much of the infrastructure and routine database administration for you.**

---

## Amazon Relational Database Service (Amazon RDS)

**Amazon Relational Database Service (Amazon RDS)** is a managed relational database service.

AWS handles many routine database administration tasks, including:

- Hardware provisioning
- Database patching
- Automated backups
- Infrastructure management
- Monitoring

RDS provides different **DB instance classes** that can be selected based on workload requirements such as:

- Memory
- Compute performance
- Input/output (I/O)

---

## RDS Backup and Resilience

Amazon RDS provides several options for protecting databases and improving availability.

## Multi-AZ Deployments

With **Multi-AZ**, RDS maintains a standby database instance in a different **Availability Zone**.

Data is automatically replicated to the standby.

If the primary database becomes unavailable because of:

- Hardware failure
- Maintenance
- Availability Zone disruption

RDS can automatically **fail over to the standby instance**.

### Remember

> **Multi-AZ = High availability + automatic failover**

---

## Automated Backups

RDS can automatically create backups of your database.

These backups help protect against data loss and support database recovery.

---

## DB Snapshots

You can also create **DB snapshots manually**.

An RDS DB snapshot is a backup of the database instance that can be useful for:

- Point-in-time recovery scenarios
- Creating additional database environments
- Long-term backup requirements

### Important Distinction

> **RDS automated backups = automated recovery protection**

> **DB snapshot = manually created database backup**

---

## RDS Scaling

Amazon RDS can scale resources to accommodate changing workloads.

Scaling can include:

- Increasing compute resources
- Increasing storage capacity
- Using read replicas to help handle read-heavy workloads

### Vertical Scaling

Increase the resources available to the database instance.

```
Smaller DB Instance
       ↓
Larger DB Instance
       ↓
More CPU / Memory / I/O
```
---

## NoSQL Database Services

## Introduction

NoSQL databases are also commonly called **non-relational databases** because they organize data differently from traditional relational databases such as Amazon RDS.

Rather than relying on traditional relationships between rows and columns, NoSQL databases can organize information using **key-value pairs**.

With a key-value model, each item is identified by a **unique key** and has one or more associated attributes or values that describe the data.

A simple way to understand this is to think about a dictionary:

- The **key** is like the word being looked up.
- The **value** is like the definition associated with that word.

One of the major advantages of this approach is that every item does **not** have to contain exactly the same attributes.

Attributes can be added or removed as the application's requirements change.

---

## Key-Value Data Model

The following example demonstrates how information can be represented using a key-value structure.

| Key | Value / Attributes |
|---|---|
| **1** | Name: John Doe<br>Address: 123 Any Street<br>Favorite drink: Medium latte |
| **2** | Name: Mary Major<br>Address: 100 Main Street<br>Birthday: July 5, 1994 |

Notice that the two items do not contain exactly the same attributes.

- Item **1** contains Name, Address, and Favorite drink.
- Item **2** contains Name, Address, and Birthday.

This flexibility is one of the important characteristics of NoSQL databases.

### Key Concept

> **NoSQL databases can use flexible data structures where different items can contain different attributes.**

---

## Amazon DynamoDB

**Amazon DynamoDB** is a fully managed **NoSQL database service** provided by AWS.

DynamoDB supports both:

- **Key-value data structures**
- **Document data structures**

It is designed to provide **fast and predictable performance at scale**, making it well suited to applications that require high performance and flexible data structures.

DynamoDB is particularly useful for applications that need:

- Flexible schemas
- High performance
- Automatic scalability
- Large amounts of data
- Consistent response times
- High availability

As your application's data and workload increase, DynamoDB can scale with those requirements without requiring you to manage the underlying database servers.

DynamoDB also provides built-in security capabilities and automatically distributes data across multiple servers to support availability and performance.

### Key Concept

> **DynamoDB is a fully managed, scalable NoSQL database designed for key-value and document workloads.**

---

## DynamoDB Use Cases

DynamoDB is suitable for applications that need fast and predictable performance while supporting large or rapidly changing workloads.

Common use cases include:

### Gaming Platforms

Gaming applications can use DynamoDB for high-volume workloads where players and game systems require fast access to data.

### Financial Services

Financial applications can use DynamoDB for workloads that require highly available and consistently fast data access.

### Mobile Applications

DynamoDB is well suited to mobile applications, particularly applications with large or global user bases.

### Global Applications

Applications serving users around the world can benefit from DynamoDB's ability to scale and provide consistent performance.

---

## DynamoDB Benefits

## 1. Scalability With Provisioned Capacity

DynamoDB can automatically adjust its throughput based on actual application usage.

You can specify **target utilization levels**, allowing DynamoDB to automatically provision capacity to maintain those targets.

This reduces the amount of manual capacity management required.

DynamoDB tables can also accommodate very large amounts of data without requiring you to manually manage the underlying storage infrastructure.

### Benefits

- Automatic scaling
- Less manual capacity management
- Supports growing applications
- Can respond to changing workloads
- Reduces the need for capacity planning

### Key Point

> **DynamoDB can automatically scale throughput according to workload requirements.**

---

## 2. Consistent High Performance

DynamoDB is designed to provide **single-digit millisecond response times**, even as workloads increase.

It maintains consistent performance by automatically distributing data across multiple servers and SSD-based storage.

This makes DynamoDB particularly useful for applications where fast and predictable response times are important.

### Suitable Workloads

- High-performance applications
- Gaming applications
- Mobile applications
- Real-time applications
- High-traffic systems
- Applications requiring predictable low latency

### Key Point

> **DynamoDB is designed for single-digit millisecond performance at scale.**

---

## 3. High Availability and Durability

DynamoDB provides high availability and durability by automatically replicating data across **three distinct facilities within an AWS Region**.

This built-in replication helps protect data if an individual facility experiences a failure.

DynamoDB can also maintain copies of data across **multiple AWS Regions** when configured for multi-Region requirements.

This provides additional protection and supports applications that require geographically distributed data.

### Benefits

- High availability
- Fault tolerance
- Data durability
- Protection against infrastructure failures
- Multi-Region capabilities

### Key Point

> **DynamoDB automatically replicates data to provide high availability and durability.**

---

## 4. Data Encryption

DynamoDB provides encryption capabilities to protect data both:

- **At rest**
- **In transit**

Data is automatically encrypted before it is written to the storage layer.

DynamoDB also provides different encryption-key options, giving organizations flexibility over how encryption keys are managed.

This allows organizations to select an encryption approach that fits their security and compliance requirements.

### Encryption at Rest

Protects data while it is stored within DynamoDB.
---

## In-Memory Caching Services

## In-Memory Caches

An **in-memory cache** is a high-speed storage layer that temporarily stores frequently accessed data in a computer's **main memory (RAM)**.

Because data is stored in RAM, it can be processed and retrieved extremely quickly. Accessing data from RAM can be **hundreds or even thousands of times faster** than retrieving data from traditional disk-based storage systems.

When an application needs specific information, it can first check the cache before requesting the data from the original data source.

This approach helps to:

- Reduce the workload on primary databases
- Improve application response times
- Provide faster access to frequently requested information
- Improve the overall experience for end users

In-memory caches are particularly useful for information that applications need to access repeatedly.

Common examples include:

- **Session data**
- **API responses**
- **Database query results**
- Other frequently requested application data

---

## Amazon ElastiCache

**Amazon ElastiCache** is a fully managed **in-memory caching service** designed to reduce the complexity of deploying and administering in-memory caching systems.

ElastiCache allows you to continue using familiar caching technologies and configurations while AWS manages much of the underlying infrastructure.

ElastiCache supports:

- **Redis**
- **Valkey**
- **Memcached**

It can also automatically detect and replace failed nodes, making it well suited to applications that require **consistent high performance and availability**.

---

## Use Cases

Amazon ElastiCache can be used in several common application scenarios.

### Session Data Management

ElastiCache can store **session data** in memory, allowing applications to retrieve user session information quickly.

### Database Query Enhancement

Frequently requested database query results can be stored in the cache.

When the same information is requested again, the application can retrieve it from the cache instead of repeatedly querying the primary database.

This helps reduce database workload and improve response times.

### Gaming Leaderboards

Gaming applications often need to retrieve frequently changing leaderboard information very quickly.

ElastiCache can store leaderboard data in memory, allowing applications to provide fast access to player rankings and scores.

---

## Benefits of Amazon ElastiCache

### High Performance for Redis, Valkey, and Memcached Instances

ElastiCache simplifies the deployment and ongoing maintenance of in-memory caching environments.

It provides high availability for **Redis, Valkey, and Memcached** while AWS automatically manages important infrastructure tasks such as:

- Hardware provisioning
- Software patching
- Monitoring
- Infrastructure maintenance

ElastiCache also provides seamless scalability.

As application demand changes, you can **add or remove cache nodes** to match the workload requirements.

This means you do not need to manually manage the underlying hardware and infrastructure required to operate the caching environment.

---

## High Availability

ElastiCache provides high availability by continuously monitoring **primary nodes** for potential failures.

When a problem is detected with a primary node, ElastiCache can automatically promote a **replica node** to become the new primary.

This failover process does not require manual intervention.

The recovery process typically completes within **minutes**, helping to:

- Minimize downtime
- Maintain application availability
- Preserve application operations during infrastructure failures
- Reduce the impact of failed cache nodes

### High Availability Process

```
Primary Node
     |
     | Failure detected
     v
Replica Node
     |
     | Automatically promoted
     v
New Primary Node
```
---

## Additional Database Services

### Amazon DocumentDB

**Amazon DocumentDB (with MongoDB compatibility)** is a fully managed database service designed for working with **semi-structured data**.

Semi-structured data is information that does not follow a strict relational structure, such as the fixed rows and columns commonly used in relational databases.

Amazon DocumentDB is **MongoDB-compatible** and is designed to work with **JSON-like documents** that can use flexible or dynamic schemas.

This makes DocumentDB well suited to applications where:

- Data structures change frequently
- Applications work with document-oriented data
- Developers need to iterate quickly without depending on rigid predefined schemas
- JSON data needs to be stored, queried, and indexed

Amazon DocumentDB provides these capabilities while also offering managed AWS features such as:

- Automatic storage scaling
- Continuous backups
- Enterprise-grade security

### Use Cases

Common use cases for Amazon DocumentDB include:

- **Content management systems**
- **Catalog and inventory management**
- **User profile and personalization systems**

### Benefits

#### MongoDB Compatibility

Amazon DocumentDB is designed to be compatible with **MongoDB workloads** and supports MongoDB:

- APIs
- Drivers
- Tools

This allows organizations to make use of existing MongoDB knowledge and application development skills.

Existing MongoDB applications can also be migrated to Amazon DocumentDB with **minimal changes to application code**.

> **Exam memory:** MongoDB workload → Think **Amazon DocumentDB**

---

#### Performance and Scalability

Amazon DocumentDB automatically scales its storage capacity according to application requirements.

Storage can scale up to **64 TB**, increasing in **10 GB increments**.

The service can handle **millions of requests per second** while maintaining consistent performance.

Compute resources can also be scaled up or down when application requirements change.

This allows DocumentDB to accommodate workloads that grow over time without requiring manual management of the underlying storage infrastructure.

> **Exam memory:** DocumentDB = automatic storage scaling + scalable compute

---

#### Increased Read Throughput

Amazon DocumentDB can improve read performance for applications that handle high volumes of read requests.

You can create up to **15 replica instances** that share the same underlying storage.

```
                    DocumentDB
                        |
              Shared Underlying Storage
                        |
          +-------------+-------------+
          |             |             |
       Primary       Replica       Replica
                       ...
                  Up to 15 Replicas
```
---

## Introduction to AI and Machine Learning

## Artificial Intelligence (AI)

**Artificial Intelligence (AI)** is a broad field of technology focused on developing **intelligent computer systems** that can perform tasks that typically require human-like intelligence.

AI systems can be designed to perform tasks such as:

- Understanding information
- Recognizing patterns
- Making decisions
- Solving problems
- Learning from information
- Performing human-like tasks

### Key Concept

> **AI = The broader field of creating intelligent computer systems capable of performing human-like tasks.**

---

## Machine Learning (ML)

**Machine Learning (ML)** is a branch of **Artificial Intelligence** that enables machines to perform complex tasks **without being explicitly programmed with every instruction or rule**.

Instead of manually defining every rule, machine learning systems are **trained using historical data**.

During training, the ML system analyzes large amounts of historical data to identify **patterns and relationships** within that data.

These learned patterns are used to create an **ML model**.

The trained model can then be applied to **new, previously unseen data** to make predictions or decisions based on the patterns it learned during training.

### Machine Learning Process

