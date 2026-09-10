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

The AWS AI/ML stack is composed of the following three tiers of solutions:

* AI services - pre-built models that are already trained to perform specific functions
* ML services - a more customized approach with Amazon SageMaker AI where you build, train, and deploy your own ML models with fully managed infrastructure
* ML frameworks and infrastructure - a completely custom approach to building models using purpose-built chips that integrate with popular ML frameworks

## AWS AI/ML Solutions

AWS provides AI and machine learning solutions at different levels of customization.

The three main tiers are:

1. **Tier 1 — Pre-built AWS AI services**
2. **Tier 2 — Machine Learning services**
3. **Tier 3 — ML frameworks and infrastructure**

The higher the tier, the more control and customization you have over the machine learning solution.

---

## Tier 1: Pre-built AWS AI Services

The **AWS AI services tier** provides pre-built machine learning models that have already been trained to perform specific functions.

These are **ready-to-use, fully managed services**, allowing organizations to solve common business problems quickly without having to build and train their own ML models.

The main groups of AWS AI services covered in this tier are:

- **Language services**
- **Computer vision and search services**
- **Conversational AI and personalization services**

---

## Language Services

AWS language services are designed for situations where applications need to **understand text or speech and transform that information into useful results**.

### Amazon Comprehend

**Amazon Comprehend** uses **Natural Language Processing (NLP)** to analyze documents and extract useful insights.

It can identify information such as:

- Key phrases
- Language
- Sentiment
- Other common elements within documents

#### Use Cases

- Content classification
- Customer sentiment analysis
- Compliance monitoring

> **Exam Memory:**  
> **Comprehend = Understand and analyze text**

---

### Amazon Polly

**Amazon Polly** converts written **text into lifelike speech**.

It supports:

- Multiple languages
- Different voices and genders
- A variety of accents

#### Use Cases

- Virtual assistants
- E-learning applications
- Accessibility solutions for visually impaired users

> **Exam Memory:**  
> **Polly = Text → Speech**

---

### Amazon Transcribe

**Amazon Transcribe** converts **spoken audio into text**.

It supports multiple languages and provides features including:

- Speaker identification
- Custom vocabulary
- Real-time transcription

#### Use Cases

- Customer call transcription
- Automated subtitling
- Metadata generation for media content

> **Exam Memory:**  
> **Transcribe = Speech → Text**

---

### Amazon Translate

**Amazon Translate** is a machine translation service for converting text from one language to another.

It supports:

- Real-time translation
- Batch translation
- Multiple languages

This makes it useful for applications and organizations that need to communicate with users around the world.

#### Use Cases

- Document translation
- Multi-language application integration
- Global communication

> **Exam Memory:**  
> **Translate = Text → Another Language**

---

## Computer Vision and Search Services

These AWS AI services help applications **understand and search different types of content**, including:

- Documents
- Images
- Videos
- Enterprise information

They can be used to extract information, answer questions, identify objects, and search large collections of content.

---

## Amazon Kendra

**Amazon Kendra** is an intelligent enterprise search service that uses **Natural Language Processing (NLP)** to find answers within large collections of enterprise content.

Rather than simply matching keywords, Kendra understands the **context and meaning of a query**.

This allows it to provide more relevant answers instead of simply returning a list of documents containing matching keywords.

#### Use Cases

- Intelligent enterprise search
- Chatbots
- Search integration within applications

> **Exam Memory:**  
> **Kendra = Intelligent enterprise search**

---

## Amazon Rekognition

**Amazon Rekognition** is a computer vision and video analysis service.

It can analyze images and videos to identify:

- Objects
- People
- Text
- Scenes
- Activities

Rekognition can analyze content stored in services such as **Amazon S3**.

#### Use Cases

- Content moderation
- Identity verification
- Media analysis
- Home automation experiences

> **Exam Memory:**  
> **Rekognition = Analyze images and videos**

---

## Amazon Textract

**Amazon Textract** automatically detects and extracts information from documents.

It can recognize:

- Typed text
- Handwritten text
- Forms
- Tables

This allows information contained within documents to be extracted and processed by applications.

#### Use Cases

- Financial document processing
- Healthcare form processing
- Government document processing
- Automated extraction of text from forms and tables

> **Exam Memory:**  
> **Textract = Extract text and structured information from documents**

---

## Conversational AI and Personalization Services

These services allow applications to interact with users using **text and voice conversations**.

They can also use customer data and historical information to provide **personalized recommendations**.

The two services covered here are:

- **Amazon Lex**
- **Amazon Personalize**

---

### Amazon Lex

**Amazon Lex** allows developers to add **voice and text conversational interfaces** to applications.

It uses technologies including:

- **Natural Language Understanding (NLU)**
- **Automatic Speech Recognition (ASR)**

These capabilities allow applications to understand user input and create more natural conversational experiences.

#### Use Cases

- Virtual assistants
- Natural-language FAQ search
- Automated application bots
- Voice and text-based conversational interfaces

> **Exam Memory:**  
> **Lex = Build conversational interfaces**

---

### Amazon Personalize

**Amazon Personalize** uses **historical data** to create intelligent applications that provide personalized recommendations to customers.

The service can analyze user behavior and historical information to help generate recommendations tailored to individual users.

#### Use Cases

- Personalized streaming recommendations
- Personalized product recommendations
- Trending recommendations

> **Exam Memory:**  
> **Personalize = Customer data → Personalized recommendations**

---

## Tier 2: Machine Learning Services

The **ML services tier** provides a more customized approach for organizations that need greater control over their machine learning solutions but **do not want to manage the underlying infrastructure themselves**.

A key AWS service in this tier is:

- **Amazon SageMaker AI**

---

### Amazon SageMaker AI

**Amazon SageMaker AI** is a fully managed machine learning service that allows you to:

- Build ML models
- Train ML models
- Deploy ML models

without having to manage the underlying infrastructure yourself.

SageMaker AI provides an integrated development environment (**IDE**) that gives ML teams simplified access control and greater visibility into their machine learning projects.

Within the environment, you can:

- Track model training experiments
- Visualize data
- Debug ML workflows
- Monitor workflows
- Manage ML development activities

SageMaker AI also provides access to **hundreds of pre-trained models** that can be deployed in a few steps.

---

## Key Benefits of SageMaker AI

## #Choice of ML Tools

SageMaker AI provides different tools for different types of users.

For example:

- **Data scientists** can work within the integrated development environment.
- **Business analysts** can use a no-code interface.

This flexibility allows different teams to participate in machine learning development without requiring everyone to have the same technical skill set.

### Key Benefit

> **Different users can use different ML tools according to their skills and requirements.**

---

### Fully Managed Infrastructure

SageMaker AI provides the underlying infrastructure required for machine learning workloads.

This allows teams to focus on **developing and improving ML models** instead of managing infrastructure.

SageMaker AI provides high-performance and cost-effective infrastructure for machine learning workloads.

### Key Benefit

> **SageMaker AI = Focus on ML development while AWS manages the infrastructure.**

---

### Repeatable ML Workflows

SageMaker AI can help organizations automate and standardize their **MLOps practices and governance**.

This allows enterprises to create repeatable machine learning workflows across the organization.

Standardized workflows can improve:

- Transparency
- Governance
- Auditability
- Consistency
- Operational efficiency

### Key Benefit

> **Repeatable ML workflows = Standardized MLOps + governance + auditability**

---

## Tier 3: ML Frameworks and Infrastructure

Some organizations have highly specialized machine learning requirements and need **complete control over the ML development and training process**.

For these situations, organizations can combine:

- In-house ML expertise
- Machine learning frameworks
- AWS infrastructure

to build their own customized machine learning solutions.

This tier provides the **highest level of control and flexibility**, but it also requires more technical expertise and management.

---

### ML Frameworks

An **ML framework** is a software library or tool that provides experienced machine learning practitioners with **pre-built and optimized components** for developing machine learning models.

AWS supports machine learning frameworks such as:

- **PyTorch**
- **Apache MXNet**
- **TensorFlow**

These frameworks give ML practitioners greater control over how models are developed and trained.

### Key Concept

> **ML frameworks = Tools and libraries for building custom machine learning models**

---

## AWS ML Infrastructure

AWS provides infrastructure that can support custom and advanced machine learning workloads.

Examples include:

- **Amazon EC2 ML-optimized instances**
- **Amazon EMR**
- **Amazon ECS**

These services provide the **performance, flexibility, and infrastructure control** needed for specialized ML workloads.

Organizations can combine this infrastructure with ML frameworks and their own expertise to create highly customized ML solutions.

---

### AWS AI/ML Tier Comparison

| Tier | Solution | Level of Control | Infrastructure Management |
|---|---|---|---|
| **Tier 1** | Pre-built AI Services | Low | AWS managed |
| **Tier 2** | SageMaker AI / ML Services | Medium | AWS managed |
| **Tier 3** | ML Frameworks + AWS Infrastructure | High | Customer manages more |

---

### AWS AI/ML Mental Model

```
                    AWS AI/ML
                        |
        +---------------+---------------+
        |               |               |
      Tier 1          Tier 2          Tier 3
        |               |               |
   Pre-built AI      ML Services    Frameworks +
    Services         SageMaker AI   Infrastructure
        |               |               |
   Use existing      Build/train/   Build highly
   AI capabilities   deploy models  customized ML
        |               |               |
     Least           More control     Most control
     control
```
---

# Introduction to Generative AI on AWS

## Deep Learning

**Deep Learning (DL)** is a subset of **Machine Learning (ML)** where models are trained using layers of artificial neurons that are inspired by the way the human brain processes information.

Each layer within a neural network processes and summarizes information before passing it to the next layer. This process continues through the network until the final model is produced.

---

## Generative AI

**Generative AI** is a type of deep learning that is powered by extremely large machine learning models called **Foundation Models (FMs)**.

Foundation Models are **pre-trained using vast collections of data**.

Traditional machine learning models are generally trained to perform a specific task. In contrast, Foundation Models can be adapted and used to perform **multiple different tasks**.

### Large Language Models

**Large Language Models (LLMs)** are a popular type of Foundation Model that are trained to work with **human language**.

Foundation Models are not limited to language-based applications. They can also be used to generate different types of content, including:

- **Videos**
- **Images**
- **Music**
- **Text**
- Other types of content

---

## Generative AI on AWS

AWS provides several solutions for building and working with generative AI applications.

The main AWS generative AI solutions covered here are:

- **Amazon SageMaker JumpStart**
- **Amazon Bedrock**
- **Amazon Q**

### Amazon SageMaker JumpStart

**Amazon SageMaker JumpStart** is an **ML hub** that provides access to Foundation Models and pre-built machine learning solutions.

These models and solutions can be deployed with just a few clicks, making it easier to quickly begin working with existing ML capabilities.

### Amazon Bedrock

**Amazon Bedrock** is a **fully managed AWS service** that allows you to adapt and deploy Foundation Models.

It provides access to Foundation Models from:

- **Amazon**
- Other **leading AI companies**

This allows organizations to work with Foundation Models without having to manage the underlying infrastructure themselves.

### Amazon Q

**Amazon Q** is an **interactive AI assistant** that can be integrated with a company's information repositories.

This allows users to interact with organizational information through an AI-powered assistant.

---

## AWS Generative AI Solutions

| AWS Service | Description |
|---|---|
| **Amazon SageMaker JumpStart** | An ML hub containing Foundation Models and pre-built ML solutions that can be deployed with a few clicks. |
| **Amazon Bedrock** | A fully managed service for adapting and deploying Foundation Models from Amazon and other leading AI companies. |
| **Amazon Q** | An interactive AI assistant that can be integrated with a company's information repositories. |

---

## Key Concepts

- **Deep Learning (DL)** is a subset of Machine Learning that uses layers of artificial neurons.
- **Generative AI** is a type of deep learning powered by large Foundation Models.
- **Foundation Models (FMs)** are pre-trained on vast collections of data and can be adapted for multiple tasks.
- **Large Language Models (LLMs)** are Foundation Models trained to work with human language.
- Foundation Models can also generate **images, videos, music, and other content**.
- **Amazon SageMaker JumpStart** provides Foundation Models and pre-built ML solutions.
- **Amazon Bedrock** provides a fully managed way to adapt and deploy Foundation Models.
- **Amazon Q** provides an interactive AI assistant that can work with company information.

---

## Exam Memory

> **Deep Learning → Layers of artificial neurons**

> **Generative AI → Deep Learning + Foundation Models**

> **Foundation Model → Pre-trained on huge amounts of data + adaptable to multiple tasks**

> **LLM → Foundation Model focused on human language**

> **SageMaker JumpStart → ML hub + Foundation Models + pre-built solutions**

> **Amazon Bedrock → Adapt and deploy Foundation Models**

> **Amazon Q → Interactive AI assistant + company information**# Introduction to Generative AI on AWS

## Deep Learning

**Deep Learning (DL)** is a subset of **Machine Learning (ML)** where models are trained using layers of artificial neurons that are inspired by the way the human brain processes information.

Each layer within a neural network processes and summarizes information before passing it to the next layer. This process continues through the network until the final model is produced.

---

## Generative AI

**Generative AI** is a type of deep learning that is powered by extremely large machine learning models called **Foundation Models (FMs)**.

Foundation Models are **pre-trained using vast collections of data**.

Traditional machine learning models are generally trained to perform a specific task. In contrast, Foundation Models can be adapted and used to perform **multiple different tasks**.

### Large Language Models

**Large Language Models (LLMs)** are a popular type of Foundation Model that are trained to work with **human language**.

Foundation Models are not limited to language-based applications. They can also be used to generate different types of content, including:

- **Videos**
- **Images**
- **Music**
- **Text**
- Other types of content

---

## Generative AI on AWS

AWS provides several solutions for building and working with generative AI applications.

The main AWS generative AI solutions covered here are:

- **Amazon SageMaker JumpStart**
- **Amazon Bedrock**
- **Amazon Q**

### Amazon SageMaker JumpStart

**Amazon SageMaker JumpStart** is an **ML hub** that provides access to Foundation Models and pre-built machine learning solutions.

These models and solutions can be deployed with just a few clicks, making it easier to quickly begin working with existing ML capabilities.

### Amazon Bedrock

**Amazon Bedrock** is a **fully managed AWS service** that allows you to adapt and deploy Foundation Models.

It provides access to Foundation Models from:

- **Amazon**
- Other **leading AI companies**

This allows organizations to work with Foundation Models without having to manage the underlying infrastructure themselves.

### Amazon Q

**Amazon Q** is an **interactive AI assistant** that can be integrated with a company's information repositories.

This allows users to interact with organizational information through an AI-powered assistant.

---

## AWS Generative AI Solutions

| AWS Service | Description |
|---|---|
| **Amazon SageMaker JumpStart** | An ML hub containing Foundation Models and pre-built ML solutions that can be deployed with a few clicks. |
| **Amazon Bedrock** | A fully managed service for adapting and deploying Foundation Models from Amazon and other leading AI companies. |
| **Amazon Q** | An interactive AI assistant that can be integrated with a company's information repositories. |

---

## Key Concepts

- **Deep Learning (DL)** is a subset of Machine Learning that uses layers of artificial neurons.
- **Generative AI** is a type of deep learning powered by large Foundation Models.
- **Foundation Models (FMs)** are pre-trained on vast collections of data and can be adapted for multiple tasks.
- **Large Language Models (LLMs)** are Foundation Models trained to work with human language.
- Foundation Models can also generate **images, videos, music, and other content**.
- **Amazon SageMaker JumpStart** provides Foundation Models and pre-built ML solutions.
- **Amazon Bedrock** provides a fully managed way to adapt and deploy Foundation Models.
- **Amazon Q** provides an interactive AI assistant that can work with company information.

---

## Exam Memory

> **Deep Learning → Layers of artificial neurons**

> **Generative AI → Deep Learning + Foundation Models**

> **Foundation Model → Pre-trained on huge amounts of data + adaptable to multiple tasks**

> **LLM → Foundation Model focused on human language**

> **SageMaker JumpStart → ML hub + Foundation Models + pre-built solutions**

> **Amazon Bedrock → Adapt and deploy Foundation Models**

> **Amazon Q → Interactive AI assistant + company information**

# AWS Generative AI Solutions

AWS provides several generative AI solutions that can help organizations build, customize, deploy, and use AI applications.

This includes:

- **Amazon SageMaker JumpStart** — Helps accelerate machine learning model development.
- **Amazon Bedrock** — Provides access to high-performing Foundation Models (FMs) through a unified API.
- **Amazon Q** — Connects with existing information repositories to answer questions, generate insights, and create new content.

---

## Amazon SageMaker JumpStart

**Amazon SageMaker JumpStart** is a machine learning hub within **Amazon SageMaker AI** that helps accelerate the process of:

- Building ML models
- Training ML models
- Deploying ML models

SageMaker JumpStart provides a library of **pre-built machine learning solutions** covering areas such as:

- Computer vision
- Natural Language Processing (NLP)
- Tabular data

These pre-trained models can be **fine-tuned using your own requirements and data** and then deployed with just a few clicks.

### Common Use Cases for SageMaker JumpStart

#### Rapid ML Model Deployments

SageMaker JumpStart allows organizations to quickly deploy **pre-trained models** without requiring extensive machine learning expertise.

#### Custom Fine-Tuned Solutions

Pre-trained **Foundation Models (FMs)** can be fine-tuned using **domain-specific data** so that they are better suited to a particular business requirement.

#### ML Experiments and Prototypes

SageMaker JumpStart can be used to experiment with different models and **compare their performance** before selecting the most appropriate approach.

---

## Amazon Bedrock

**Amazon Bedrock** is a fully managed AWS service designed specifically for working with **large Foundation Models (FMs)** and building **generative AI applications**.

Bedrock provides access to Foundation Models from:

- **Amazon**
- **Leading AI companies and startups**

Examples include models such as **Claude** and **Stable Diffusion**.

These models can be accessed through a **single, unified API**.

With Amazon Bedrock, you can:

- Experiment with Foundation Models
- Fine-tune models using your own data
- Integrate Foundation Models into AWS applications
- Build generative AI applications

### Common Use Cases for Amazon Bedrock

#### Enterprise-Grade Generative AI

Amazon Bedrock can be used to build **production-ready generative AI applications** with enterprise-level capabilities for:

- Security
- Privacy
- Scalability

#### Multimodal Content Generation

Bedrock can be used to create applications capable of generating **multiple types of content**.

For example:

- Text
- Images

This makes it suitable for applications that require multimodal generative AI capabilities.

#### Advanced Conversational AI

Amazon Bedrock can be used to develop advanced **conversational AI agents** that connect to enterprise data.

These agents can use organizational information to provide more accurate and relevant responses.

---

## Amazon Q Products

**Amazon Q** is a generative AI assistant designed to help organizations:

- Streamline business processes
- Reach decisions faster
- Improve employee productivity
- Gain insights from organizational data
- Accelerate everyday tasks

Amazon Q consists of two main products:

1. **Amazon Q Business**
2. **Amazon Q Developer**

---

## Amazon Q Business

**Amazon Q Business** is a generative AI assistant that can answer questions, help solve problems, and perform actions using information and expertise contained within an organization's **information repositories**.

It provides tailored assistance through secure connections to commonly used business systems.

This allows employees to interact with organizational information using natural language rather than manually searching through multiple systems.

### Use Cases

- Information requests
- Automated workflows
- Insight extraction

### Key Concept

> **Amazon Q Business = AI assistant for business information, questions, workflows, and insights**

---

## Amazon Q Developer

**Amazon Q Developer** is a generative AI assistant designed to help developers write code and accelerate software development.

It provides **code recommendations** for programming languages and applications including:

- C#
- Java
- JavaScript
- Python
- TypeScript

Amazon Q Developer integrates with multiple **Integrated Development Environments (IDEs)**.

It can help developers write code faster by generating:

- Individual code suggestions
- Complete functions
- Logical blocks of code

### Key Concept

> **Amazon Q Developer = Generative AI assistant for software development and coding**

---

## AWS Generative AI Solutions — Quick Comparison

| AWS Service | Primary Purpose | Key Capability |
|---|---|---|
| **Amazon SageMaker JumpStart** | Accelerate ML development | Pre-trained models, ML solutions, fine-tuning, experimentation |
| **Amazon Bedrock** | Build generative AI applications | Access and customize Foundation Models through a unified API |
| **Amazon Q Business** | Assist business users | Questions, business data, workflows, insights |
| **Amazon Q Developer** | Assist developers | Code recommendations, functions, and code generation |

---

## Exam Memory

> **SageMaker JumpStart → Pre-built ML models + Fine-tuning + Rapid deployment**

> **Amazon Bedrock → Foundation Models + Unified API + Generative AI applications**

> **Amazon Q Business → Business information + Questions + Insights + Workflows**

> **Amazon Q Developer → Coding + Code recommendations + Software development**

### Simple Mental Model

```
AWS Generative AI
        |
        +----------------------+
        |                      |
        v                      v
SageMaker JumpStart        Amazon Bedrock
        |                      |
        v                      v
Pre-built ML models       Foundation Models
Fine-tuning               Generative AI apps
Rapid deployment          Unified API
                               |
                               v
                         Amazon Q
                         /       \
                        /         \
                       v           v
                 Q Business   Q Developer
                    |              |
              Business AI       Coding AI

```
## Introduction to Data Analytics

### Data Pipelines for ETL Processes

Both AI/ML and traditional data analytics need clean and accessible data in a format that can be effectively used by analytics tools and AI algorithms.

**ETL (Extract, Transform, Load)** processes are commonly used to prepare data for these purposes.

With ETL, you perform the following steps:

1. **Extract** the data from various sources and store it.
2. **Transform** the data into a consistent, usable format for downstream tools to consume.
3. **Load** the transformed data into a destination system, such as a data warehouse or analytics platform.

### Data Pipelines

Data pipelines are automated workflows that make the ETL process more efficient, consistent, and repeatable.

AWS provides a suite of integrated services that can be combined to build and operate data pipelines.

---

### Data Analytics

Data analytics is the process of transforming raw historical data to uncover valuable **insights, patterns, and trends**.

Traditional data analysis can be applied to many important use cases, including:

- Loan companies explaining lending decisions to customers.
- Medical researchers analyzing clinical trial data through hypothesis testing.
- Insurance companies making their risk assessment models transparent to regulators.

---

### AWS Data Pipeline Services

Let's look at the AWS services commonly used within a typical AWS data pipeline.

---

## Data Ingestion Services

**Data ingestion** involves moving data from source systems into a chosen storage solution.

The type of ingestion depends on how quickly the data needs to be available:

- **Real-time ingestion** is used when data is needed immediately.
- **Batch ingestion** is used when some latency or delay is acceptable.

### Amazon Kinesis Data Streams

**Amazon Kinesis Data Streams** can be used for real-time ingestion of terabytes of data from sources such as:

- Applications
- Data streams
- Sensors

Kinesis Data Streams is a **serverless service** that can provide automatic provisioning and scaling when operating in on-demand mode.

> **Key Concept:** Kinesis Data Streams is primarily used for **real-time data ingestion and streaming** at large scale.

### Amazon Data Firehose

**Amazon Data Firehose** is an option for **near-real-time data ingestion**.

This fully managed service provides automatic provisioning and scaling. It can also deliver data within seconds to destinations such as:

- Data lakes
- Data warehouses
- Analytics services

> **Key Concept:** Data Firehose is designed for **near-real-time data delivery** into analytics and storage destinations.

### Kinesis Data Streams vs. Data Firehose

| Service | Primary Purpose | Data Delivery |
|---|---|---|
| **Amazon Kinesis Data Streams** | Real-time data ingestion and streaming | Real-time |
| **Amazon Data Firehose** | Managed delivery of streaming data | Near real-time |

---

## Data Storage Services

Data can originate from many different sources.

To gain useful insights, organizations commonly consolidate data into a central storage location.

Two common storage approaches are:

- **Data lakes** — Flexible storage for large amounts of raw data.
- **Data warehouses** — More structured storage optimized for business intelligence and analytics.

### Data Lakes

Flexible **data lakes** can store vast amounts of raw data.

They can contain different types of data, including structured, semi-structured, and unstructured information.

### Data Warehouses

More structured **data warehouses** are designed and optimized for business intelligence and analytical workloads.

---

### Amazon S3

**Amazon S3** is a popular choice for building data lakes.

S3 is an **object storage service** that can securely store virtually any amount of:

- Structured data
- Semi-structured data
- Unstructured data

Amazon S3 is also **fully elastic**, automatically scaling as data is added or removed.

> **Key Concept:** Amazon S3 is commonly used as the storage layer for a **data lake**.

---

### Amazon Redshift

**Amazon Redshift** is a fully managed **data warehouse service** that can store petabytes of structured and semi-structured data.

Its scalability and pay-as-you-go pricing model allow organizations to analyze large datasets cost-effectively.

> **Key Concept:** Amazon Redshift is primarily a **data warehouse for large-scale analytics**.

---

## Data Cataloging Services

### AWS Glue Data Catalog

**AWS Glue Data Catalog** provides a centralized, scalable, and managed **metadata repository**.

It enhances **data discovery** and improves the overall efficiency of data pipelines by providing metadata to different data stores and analytics services.

Metadata can help describe information about datasets, including their structure, location, and characteristics.

> **Key Concept:** AWS Glue Data Catalog = **centralized metadata repository and data discovery**.

---

## Data Processing Services

### AWS Glue

**AWS Glue** is a fully managed **ETL service** that makes data preparation:

- Simpler
- Faster
- More cost-effective

AWS Glue ETL jobs can use the **AWS Glue Data Catalog** to access metadata about data sources.

This metadata can help inform the transformations defined within the ETL script.

> **Key Concept:** AWS Glue = **managed ETL and data preparation**.

---

### Amazon EMR

**Amazon EMR** is designed for **large-scale data processing** and is particularly suitable for organizations with existing big data expertise.

Amazon EMR automatically handles:

- Infrastructure provisioning
- Cluster management
- Scaling

Amazon EMR supports popular big data frameworks such as:

- **Apache Spark**
- **Apache Hadoop**
- **Apache Hive**

> **Key Concept:** Amazon EMR = **large-scale big data processing using frameworks such as Spark, Hadoop, and Hive**.

---

### Amazon Athena

With **Amazon Athena**, you can run SQL queries to analyze data from:

- Relational data sources
- Nonrelational data sources
- Object data sources
- Custom data sources

Athena is a **fully managed, serverless service**.

It can access data hosted in environments such as:

- Amazon S3
- On-premises environments
- Multi-cloud environments

Athena provides a cost-effective approach to data analysis because you pay for the queries you run rather than managing dedicated query infrastructure.

> **Key Concept:** Amazon Athena = **serverless SQL querying and analysis across different data sources**.

---

### Amazon Redshift

**Amazon Redshift** is a fully managed **data warehouse solution**.

Its architecture uses:

- **Columnar storage**
- **Massively parallel processing (MPP)**

These capabilities make Redshift well suited for analyzing large datasets.

You can use Redshift to perform complex SQL queries against large datasets for **frequent, high-performance analytical workloads**.

> **Key Concept:** Amazon Redshift = **high-performance analytics and complex SQL over large datasets**.

---

### Amazon QuickSight

**Amazon QuickSight** allows both technical and non-technical users to quickly create modern, interactive:

- Dashboards
- Reports
- Data visualizations

QuickSight can use data from various sources without requiring users to manage the underlying infrastructure.

### Amazon Q in QuickSight

**Amazon Q in QuickSight** provides **natural language query capabilities**.

Business analysts and other users can use natural language to:

- Build insights
- Discover insights
- Explore data
- Share meaningful insights

This allows users to work with analytical information and generate insights within seconds.

> **Key Concept:** QuickSight = **interactive dashboards and business intelligence**.

> **Key Concept:** Amazon Q in QuickSight = **natural language interaction with analytics and insights**.

---

### Amazon OpenSearch Service

**Amazon OpenSearch Service** allows users to search for relevant content using:

- Precise keyword matching
- Natural language queries

OpenSearch Service also provides **unified dashboards** for real-time data visualization.

You can use these capabilities to analyze and monitor:

- Logs
- Traces
- Metrics
- Application data

This makes OpenSearch Service useful for searching, monitoring, analyzing, and visualizing operational data from applications.

> **Key Concept:** Amazon OpenSearch Service = **search, visualization, and analysis of logs, traces, metrics, and other operational data**.

---

# AWS Data Analytics Pipeline

A typical AWS data analytics pipeline can be understood as a series of stages:

```
Data Sources
     |
     v
Data Ingestion
(Kinesis Data Streams / Data Firehose)
     |
     v
Data Storage
(S3 / Redshift)
     |
     v
Data Cataloging
(Glue Data Catalog)
     |
     v
Data Processing
(AWS Glue / Amazon EMR)
     |
     v
Data Analytics
(Athena / Redshift)
     |
     v
Visualization & Insights
(QuickSight / Amazon Q)
     |
     v
Search & Monitoring
(OpenSearch Service)

```

# Data Analytics and AI/ML

## Data Analytics and AI/ML Architecture Diagram

### Delivering Customer Data for Analysis and ML Model Training

Let's review the solution discussed in the video.

An e-commerce company uses an **automated data pipeline** to ingest, process, and deliver data to multiple stakeholders.

As a result, **data scientists** and **ML engineers** can use the same dataset for:

- Data analysis
- ML model training

### Core Concept

The automated data pipeline ensures that customer data can be collected, processed, and made available to different teams from a common data source.

<img width="1680" height="576" alt="AWS VPC and Gateways" src="https://github.com/user-attachments/assets/d3268754-18de-4bf4-82b7-8f4e31dfd0fd" />
---

# Introduction to Security on AWS

## Authentication and Authorization

**Authentication** is the process of verifying the identity of a user or entity by using credentials such as a username and password combination.

- **Use case:** An employee logs in to an employee portal.

**Authorization** determines what access rights and permissions an authenticated user has. These permissions define which actions the user is allowed to perform within a system or application.

- **Use case:** An employee can only access their own employee records within the employee portal.

---

## AWS Shared Responsibility Model

Cloud security is a **shared responsibility** between the customer and AWS.

The **AWS Shared Responsibility Model** defines which security responsibilities belong to AWS and which belong to the customer.

### Customers: Security *in* the Cloud

When using AWS services, customers maintain complete control over their content.

As a result, customers are responsible for securing the resources, data, systems, and applications that they create and manage in the AWS Cloud.

Customer responsibilities include:

- Managing the security of data, systems, and applications.
- Deciding which data and workloads to store or run in AWS.
- Determining which AWS services to use.
- Controlling who has access to environments and resources.

> **Key Concept:** Customers are responsible for **security in the cloud**.

### AWS: Security *of* the Cloud

AWS is responsible for **security of the cloud**.

AWS operates, manages, and controls the underlying components across the different layers of AWS infrastructure.

AWS responsibilities include securing:

- The foundational software that powers AWS services.
- The virtualization layer.
- The hardware and global infrastructure supporting AWS data centers.
- AWS Regions.
- Availability Zones.
- Edge locations.

This includes protecting the physical and foundational infrastructure on which AWS services operate.

> **Key Concept:** AWS is responsible for **security of the cloud**.

---

## AWS Security Controls

AWS provides multiple security mechanisms and controls that help protect cloud resources.

These security controls can help organizations:

- **Prevent** security incidents through appropriate permission and access management.
- **Protect** networks, applications, and data.
- **Detect and respond** to security incidents as they occur.

### Core Security Objectives

---

# AWS Identity and Access Management (IAM)

> **Securely manage identities and access to AWS services and resources.**

One of the most effective ways to prevent security incidents before they occur is through proper **permission and access management**.

**AWS Identity and Access Management (IAM)** allows you to control who can access AWS resources and what actions they are permitted to perform.

By default, **all actions are denied**. You must explicitly grant permissions to a user, group, or role before they can perform actions within your AWS account.

## Principle of Least Privilege

When granting permissions, you should provide access only when it is **needed** and only to the resources and actions required.

This concept is known as the **principle of least privilege**.

![AWS IAM Principle of Least Privilege](https://skillbuilder.aws/cds/c914d245-52a1-4bdf-9b26-2233b735b3c6/scormcontent/assets/M09_AWSSecurityControls_pr.png)

> **Principle of Least Privilege:** Only give people and systems access to the resources and actions they need — and nothing more.

### Why Least Privilege Matters

The principle of least privilege helps reduce security risks by limiting unnecessary access.

Instead of giving users broad permissions, provide only the permissions required to perform their specific responsibilities.

<img width="1525" height="675" alt="M09_IAMIdentities" src="https://github.com/user-attachments/assets/80ca3288-03fe-4431-8f75-91d64b92e1b8" />

### Additional Access Management Services

Let's examine some additional AWS services that can help enforce the **principle of least privilege** across AWS environments.

Collectively, these services help streamline the administration of AWS environments while strengthening security practices.

---

## AWS IAM Identity Center

![AWS IAM Identity Center](https://skillbuilder.aws/cds/c914d245-52a1-4bdf-9b26-2233b735b3c6/scormcontent/assets/Icon_AWSIAM_IdentityCenter.png)

**AWS IAM Identity Center** centralizes identity and access management across:

- AWS accounts
- Applications
- Connected AWS services

IAM Identity Center can also connect to an existing **identity source** and provide your workforce with **single sign-on (SSO)** access to connected AWS services and accounts.

This approach is known as **federated identity management**.

### Federated Identity Management

> **Federated identity management** is a system that allows users to access multiple applications, services, or domains using a single set of credentials.

### Key Concept

**IAM Identity Center → Centralized identity management + Single Sign-On + Multiple AWS accounts/applications**

---

## AWS Secrets Manager

![AWS Secrets Manager](https://skillbuilder.aws/cds/c914d245-52a1-4bdf-9b26-2233b735b3c6/scormcontent/assets/Icon_AWSSecretsManager.png)

**AWS Secrets Manager** provides a secure way to manage, rotate, and retrieve sensitive credentials and other secrets throughout their lifecycle.

It can be used to manage information such as:

- Database credentials
- API keys
- Passwords
- Other sensitive secrets

Using Secrets Manager helps keep applications, services, and IT resources secure.

### Secrets

> **Secrets** are confidential or private information intended to be known only by specific individuals or groups.

Examples include:

- Passwords
- Database credentials
- API keys

### Key Concept

**Secrets Manager → Store + Retrieve + Rotate sensitive credentials and secrets**

---

## AWS Systems Manager

![AWS Systems Manager](https://skillbuilder.aws/cds/c914d245-52a1-4bdf-9b26-2233b735b3c6/scormcontent/assets/Icon_AWSSystemsManager.png)

**AWS Systems Manager** provides a centralized view of nodes across:

- AWS accounts
- AWS Regions
- Multi-cloud environments
- Hybrid environments

With Systems Manager, you can quickly access information about nodes, including:

- Node IDs
- Operating system details

You can also use Systems Manager to automate administrative and security-related tasks, such as:

- Registry edits
- User management
- Security patching

### What Are Nodes?

> **Nodes** are connection points within a network, system, or structure.

In AWS Systems Manager, nodes can represent managed computing resources that you need to monitor, manage, and maintain.

### Key Concept

**Systems Manager → Centralized management + Automation + Patching**

---

# Additional Access Management Services — Quick Reference

| AWS Service | Primary Purpose | Key Features |
|---|---|---|
| **AWS IAM Identity Center** | Centralized identity and access management | Single Sign-On, federated identity, multiple AWS accounts and applications |
| **AWS Secrets Manager** | Secure management of secrets | Store, retrieve, and rotate credentials, API keys, and passwords |
| **AWS Systems Manager** | Centralized management of computing nodes | Node information, automation, user management, registry edits, security patching |

---

# Exam Memory

> **IAM Identity Center** → **Identity + SSO + Multiple AWS accounts**

> **Secrets Manager** → **Passwords + Database credentials + API keys + Rotation**

> **Systems Manager** → **Manage nodes + Automation + Patching**

### Simple Mental Model

```
AWS IAM Identity Center
        |
        v
WHO can access AWS?
        |
        v
Single Sign-On / Federated Identity


AWS Secrets Manager
        |
        v
WHAT sensitive credentials are being used?
        |
        v
Store / Retrieve / Rotate Secrets


AWS Systems Manager
        |
        v
WHAT resources need to be managed?
        |
        v
Manage / Automate / Patch Nodes
```

---

# Protecting Networks and Applications

## Network and Application Attacks

Network and application protection is another vital component of a secure environment on AWS.

In the previous video, you learned about **Denial of Service (DoS)** attacks that might be used against your enterprise.

Let's review how these denial of service attacks work.

### DoS Attacks

In a **Denial of Service (DoS)** attack, an attacker floods a web application with excessive network traffic.

If the web application becomes overloaded and can no longer respond, legitimate customer requests may be denied.

### DDoS Attacks

In a **Distributed Denial of Service (DDoS)** attack, an attacker can use multiple infected computers, sometimes called **zombie bots**, to unknowingly send excessive traffic to a web application.

Because the traffic comes from multiple systems, it can be more difficult to distinguish the attack traffic from legitimate requests.

---

## AWS Network and Application Protection

AWS automatically provides protection against many low-level, brute-force attacks, including DDoS attacks, through its built-in infrastructure and network architecture.

AWS infrastructure extends across the globe and includes:

- **AWS Regions**
- **Availability Zones**
- **Edge locations**

This distributed infrastructure is designed to make it difficult for attackers to overwhelm AWS systems.

Let's review some of the ways AWS infrastructure and services provide network and application protection.

---

## AWS Protection Through Infrastructure

### Security Groups

**Security groups** control which network traffic is allowed to reach AWS resources.

They operate at the AWS network level and can help absorb and manage large amounts of traffic by taking advantage of the capacity available within an AWS Region.

> **Key Concept:** Security Groups help control which network traffic is allowed to reach your resources.

### Elastic Load Balancing (ELB)

**Elastic Load Balancing (ELB)** receives incoming traffic before forwarding it to your application servers.

It distributes traffic across available resources so that a single frontend or application server is less likely to become overwhelmed.

Like security groups, ELB operates at the **AWS Region level**.

```
Users
  |
  | Incoming Traffic
  v
+---------------------------+
| Elastic Load Balancing    |
|          (ELB)            |
+-------------+-------------+
              |
        +-----+-----+
        |           |
        v           v
   Application  Application
     Server 1     Server 2
```
# Data Encryption

Much of what you do on AWS is driven by data. Keeping your data secure is important for ensuring that applications operate reliably and for maintaining customer trust.

**Encryption** is a key component of data protection. It helps prevent unauthorized users from accessing sensitive information.

Let's review how data encryption works.

## Encryption Basics

Data encryption works similarly to a **lock-and-key mechanism**.

If you have the correct key, you can access the encrypted data. Without the appropriate key, the encrypted information cannot be accessed in its usable form.

For example, imagine that you need to protect a customer's profile information.

An **encryption key** is used to transform the customer's profile information into a randomized and unreadable set of characters.

When the application needs to access the customer's information, such as their name, a **decryption key** is used to convert the encrypted data back into a usable form.

# AWS Data Protection

AWS provides a variety of methods for protecting data. These include **built-in data protection features** within AWS storage services, as well as dedicated services designed to provide enhanced data protection.

Let's review some of the key AWS data protection methods.

![AWS Data Protection](https://skillbuilder.aws/cds/c914d245-52a1-4bdf-9b26-2233b735b3c6/scormcontent/assets/UyFy-e/M09_AWSSecurityControls_pr.png)

---

## AWS Built-in Data Protection

AWS services include built-in features that help protect data.

### Amazon S3

By default, all new **Amazon S3 buckets** have encryption configured, and all objects uploaded to S3 are encrypted **at rest**.

> **Key Concept:** Amazon S3 provides encryption at rest for uploaded objects.

### Amazon EBS

**Amazon EBS volumes and snapshots** can be encrypted at rest.

This includes both:

- Boot volumes
- Data volumes

of an **Amazon EC2 instance**.

> **Key Concept:** EBS supports encryption at rest for both volumes and snapshots.

### Amazon DynamoDB

**Amazon DynamoDB** provides server-side encryption at rest for all table data.

The encryption keys are stored and managed through **AWS Key Management Service (AWS KMS)**.

> **Key Concept:** DynamoDB table data is encrypted at rest using server-side encryption, with encryption keys stored in AWS KMS.

---

# AWS Data Protection Services

AWS also provides dedicated services that help organizations protect and manage their data.

---

## AWS Key Management Service (AWS KMS)

![AWS KMS](https://skillbuilder.aws/cds/c914d245-52a1-4bdf-9b26-2233b735b3c6/scormcontent/assets/Icon_AWSKMS.png)

**AWS Key Management Service (AWS KMS)** allows you to create and manage **cryptographic keys**.

These keys can be used to:

- Encrypt data.
- Decrypt data.
- Control how encryption keys are used across AWS services.
- Control how encryption keys are used by applications.

You can also control which identities are allowed to manage your keys.

For example, you can specify which:

- IAM users
- IAM roles

are permitted to manage encryption keys.

Your keys remain within **AWS KMS** and do not leave the service.

You can also temporarily disable keys so that they can no longer be used.

### Cryptographic Keys

> **Cryptographic keys** are random strings of characters used to lock (encrypt) and unlock (decrypt) data.

# Detecting and Responding to Security Incidents

## Detection and Response Services

Preventing and protecting against security threats are important methods for securing your AWS resources.

However, you should also be prepared to **detect and respond to security incidents** that may occur.

AWS provides a variety of services that can help you identify threats, investigate security incidents, and respond to them.

The key services covered in this section are:

- **Amazon Inspector**
- **Amazon GuardDuty**
- **Amazon Detective**
- **AWS Security Hub**

---

## Amazon Inspector

**Amazon Inspector** helps improve the security and compliance of applications by performing **automated security assessments**.

Inspector can assess:

- **Amazon EC2 instances**
- **Containers**
- **AWS Lambda functions**

It checks applications and workloads for:

- Security vulnerabilities
- Deviations from security best practices
- Open or unintended access to EC2 instances
- Vulnerable software versions

### Security Findings

You can view completed assessments in the **Amazon Inspector console**.

These assessments provide a list of security findings that are:

- Identified by Amazon Inspector
- Prioritized according to severity
- Accompanied by detailed descriptions
- Provided with recommendations for remediation

The findings can also be retrieved programmatically through an **API**.

> **Key Concept:** Amazon Inspector performs **automated security assessments** to identify vulnerabilities and security issues.

### Inspector Mental Model

```text
EC2 / Containers / Lambda
           |
           v
   Amazon Inspector
           |
           v
Automated Security Assessment
           |
           v
  Security Vulnerabilities
           |
           v
 Prioritized Findings
           |
           v
 Remediation Recommendation
```

