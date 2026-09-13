# AWS Cloud Practitioner Essentials (10 ‐ 13)

## Introduction to Monitoring, Compliance, and Governance in the AWS Cloud

### Monitoring Your Resources in the AWS Cloud

To effectively monitor your **Amazon Web Services (AWS) Cloud** solutions, you need ways to:

- Gain visibility into **resource utilization**
- Identify **potential issues**
- Detect unusual or unexpected activity
- Support **proactive problem resolution**

A typical progression for managing AWS environments is:

1. **Securing systems** — Protect resources, data, and workloads.
2. **Monitoring activities** — Observe resource usage, performance, and activity.
3. **Conducting audits** — Review configurations, activity, and security controls.
4. **Ensuring compliance** — Confirm that systems and processes meet required standards and policies.

### Key Concept

> **Secure → Monitor → Audit → Comply**

This progression helps organizations maintain secure, reliable, and well-managed AWS environments.

### Exam Memory

> **Monitoring = Visibility + Detection + Proactive Problem Resolution**

### ***Secure***

Protect **data, systems, and infrastructure** from:

- Unauthorized access
- Unauthorized use
- Unauthorized disclosure
- Disruption
- Modification
- Destruction

### ***Monitor***

Continuously observe and analyze:

- System activity
- Network traffic
- Security events

The goal is to detect **potential threats, unusual activity, or anomalies** as early as possible.

### ***Audit***

Periodically review and assess:

- The effectiveness of security controls
- Whether required security requirements are being met
- Whether security policies and procedures are being followed

### ***Compliance***

Help ensure that an organization's **security practices and controls** meet the requirements of:

- Relevant regulations
- Industry standards
- Contractual obligations

### 🧠 Core Mental Model

> **Secure → Monitor → Audit → Compliance**

- **Secure** → Protect the environment
- **Monitor** → Watch what is happening
- **Audit** → Review and assess
- **Compliance** → Ensure requirements and standards are met

## Amazon CloudWatch

### Watch Over Your Resources and Applications

**Amazon CloudWatch** is a monitoring and observability service that monitors your **AWS resources** and the **applications running on AWS in real time**.

With CloudWatch, you gain system-wide visibility into:

- **Resource utilization**
- **Application performance**
- **Operational health**

CloudWatch provides several features that work together to help you monitor, analyze, and respond to events in your AWS environment.

### CloudWatch Features

- **CloudWatch Metrics** — Collect and monitor measurements such as CPU utilization, network traffic, and other resource or application metrics.
- **CloudWatch Alarms** — Monitor metrics and trigger actions when defined thresholds are reached.
- **CloudWatch Dashboards** — Create customized views to visualize metrics and other monitoring information in one place.
- **CloudWatch Logs** — Collect, store, and analyze logs from applications and AWS resources.

## Benefits

CloudWatch helps organizations:

- **Visualize and analyze resources**
- **Operate efficiently through automation**
- **Use an integrated view of their environment**
- **Proactively monitor resources and applications**
- **Gain insights into performance and operational issues**

## Use Case

CloudWatch can be used to **monitor and troubleshoot infrastructure and applications** running in AWS.

## Example

A retail company uses Amazon CloudWatch to monitor an application running on **Amazon Elastic Compute Cloud (Amazon EC2)** instances.

CloudWatch can:

1. **Collect metrics**
   - Automatically collect metrics such as EC2 utilization.

2. **Collect application logs**
   - Collect logs to monitor application performance and identify errors.

3. **Create alarms**
   - Configure an alarm when EC2 utilization remains above a defined threshold for an extended period.

4. **Automate actions**
   - Configure an action that automatically increases the number of EC2 instances when the alarm is triggered.

5. **Create dashboards**
   - Build a custom dashboard to visualize monitoring information in one place.

6. **Analyze performance**
   - Analyze logs and metrics to identify performance problems or application errors.

### Example Flow

```
AWS Resources / Applications
            |
            v
   +-------------------+
   | Amazon CloudWatch |
   +-------------------+
      |      |      |
      v      v      v
   Metrics  Logs  Dashboards
      |
      v
    Alarms
      |
      v
 Automated Action
      |
      v
Scale EC2 Instances
```

## AWS CloudTrail

### Importance of Auditing

Imagine a financial company with a **hybrid cloud environment** that needs to determine what happened after changes were made to resources in the cloud and on premises.

The company needs this information to:

- Troubleshoot issues
- Track changes
- Identify who performed an action
- Determine when an action occurred
- Maintain detailed records for compliance

This is where **AWS CloudTrail** can help.

### AWS CloudTrail

**AWS CloudTrail** tracks **user activity and API usage** in AWS and can provide visibility into activity involving AWS resources and supported external environments.

CloudTrail provides a detailed history of **API calls and other account activity**, helping you track changes and identify:

- **What** action was performed
- **Who** performed the action
- **When** the action occurred
- **Which resource** was affected

This helps organizations understand what actions were taken within their AWS environment.

### Benefits

CloudTrail provides:

- **Auditing** — Maintain a history of activity and changes.
- **Security monitoring** — Identify suspicious or unusual activity.
- **Operational troubleshooting** — Investigate changes and problems.
- **Compliance support** — Provide records that can help demonstrate compliance.
- **Improved security posture** — Gain greater visibility into activity within the environment.

### Use Cases

CloudTrail can be used for:

- **Compliance and auditing**
- **Identifying security incidents**
- **Troubleshooting operational issues**
- **Tracking changes to AWS resources**
- **Investigating user and API activity**

---

## CloudTrail Events

CloudTrail events capture details about actions performed within your AWS account, including:

- **API calls**
- **AWS Management Console actions**
- Other supported AWS activities

### Event History

CloudTrail **Event History** provides a:

- Viewable record
- Searchable record
- Downloadable record
- Immutable record

of the past **90 days of management events** in an AWS Region.

> **There are no additional CloudTrail charges for viewing Event History.**

### 🧠 Exam Memory

> **CloudTrail Events = What happened, who did it, and when?**

---

## CloudTrail Logs

CloudTrail can monitor events and deliver those events as **log files to an Amazon Simple Storage Service (Amazon S3) bucket**.

CloudTrail logs provide a persistent record of activity that can be used for:

- Auditing
- Security investigations
- Operational troubleshooting
- Compliance requirements

Because CloudTrail logs can be securely stored in Amazon S3, they can help organizations provide evidence for compliance with regulations and standards such as:

- **Payment Card Industry (PCI)**
- **Health Insurance Portability and Accountability Act (HIPAA)**

### 🧠 Exam Memory

> **CloudTrail Logs → Store activity records in S3 for auditing and compliance.**

---

## CloudTrail Insights

**CloudTrail Insights** analyzes normal patterns of:

- **API call volume**
- **API error rates**

CloudTrail Insights can identify when these patterns deviate from normal behavior.

When unusual activity is detected, CloudTrail Insights generates **Insights events**.

You can enable CloudTrail Insights in:

- **Trails**
- **Event data stores**

This helps detect:

- Anomalous behavior
- Unusual API activity
- Unexpected changes in API call volume
- Abnormal API error rates

### 🧠 Exam Memory

> **CloudTrail Insights = Detect unusual API activity by analyzing normal patterns.**

---

## CloudTrail Core Mental Model

```
AWS Account Activity
        |
        v
+-------------------+
|   AWS CloudTrail  |
+-------------------+
        |
        +------------------+
        |                  |
        v                  v
   CloudTrail          CloudTrail
     Events               Logs
        |                  |
        v                  v
  Event History       Amazon S3
        |                  |
        +--------+---------+
                 |
                 v
       Auditing & Compliance
                 |
                 v
       Security Investigations
                 |
                 v
      Operational Troubleshooting
```

## Compliance

## Benefits of Compliance with AWS

**Compliance** refers to ensuring that your cloud resources and data follow relevant:

- Regulations
- Industry standards
- Internal security policies
- Data protection requirements

AWS provides services, controls, and resources that can help organizations meet their compliance goals and requirements.

### How AWS Helps with Compliance

AWS helps organizations meet compliance requirements by providing:

1. **Inherited security controls**
   - Customers can benefit from the latest security controls that AWS uses to protect its own infrastructure.

2. **Third-party validation**
   - AWS undergoes independent assessments against thousands of global security and compliance requirements.

3. **Streamlined and automated compliance**
   - AWS services and tools can help organizations simplify and automate compliance activities.

4. **On-demand compliance reports**
   - Customers can access AWS compliance documentation and reports when needed.

---

## AWS Artifact

**AWS Artifact** provides **no-cost, on-demand access** to AWS security and compliance reports and selected online agreements.

### Benefits

AWS Artifact helps organizations:

- **Manage compliance at scale**
- **Save time** through on-demand access to compliance reports
- **Deploy with greater confidence**
- Access documentation needed for security and compliance assessments

### Use Cases

AWS Artifact can be used to:

- Manage selected online agreements with AWS
- Assess third-party security and compliance
- Obtain AWS compliance reports for audits and regulatory reviews

## AWS Artifact Types

AWS Artifact consists of two main types:

1. **AWS Artifact Agreements**
2. **AWS Artifact Reports**

---

## AWS Artifact Agreements

**AWS Artifact Agreements** allows organizations to review, accept, and manage agreements with AWS.

For example, a company may need to enter into an agreement with AWS regarding the use or handling of certain types of information through AWS services.

Through AWS Artifact Agreements, you can:

- Review agreements
- Accept agreements
- Manage agreements
- Apply agreements to an individual AWS account
- Manage agreements across accounts within **AWS Organizations**

Different agreements are available to address the needs of customers subject to specific regulations.

For example:

- **Health Insurance Portability and Accountability Act (HIPAA)** requirements

### 🧠 Exam Memory

> **Artifact Agreements = Manage agreements with AWS**

---

## AWS Artifact Reports

**AWS Artifact Reports** provides compliance reports created by **third-party auditors**.

These auditors independently test and verify AWS against a variety of:

- Global security standards
- Regional requirements
- Industry-specific standards
- Regulations

The reports are kept up to date as new compliance reports are released.

Organizations can provide AWS audit artifacts to:

- Internal auditors
- External auditors
- Regulators
- Compliance teams

These reports can be used as **evidence of AWS security controls**.

### Example

Suppose a member of a development team is building an application and needs information about AWS responsibilities for complying with a particular regulatory standard.

They can use **AWS Artifact Reports** to access relevant AWS compliance documentation and reports.

### 🧠 Exam Memory

> **Artifact Reports = Third-party audit and compliance reports**

---

## AWS Compliance Resources

The **AWS Compliance Portal** provides resources to help organizations learn more about AWS compliance.

Resources include:

- Customer compliance stories
- Compliance whitepapers
- Compliance documentation
- Security and compliance guidance
- Auditing resources
- Additional compliance resources

### Examples of Compliance Topics

AWS compliance resources can provide information about:

- AWS answers to key compliance questions
- AWS risk and compliance
- Auditing security checklists
- Compliance essentials and best practices
- Compliance guides and workbooks
- Compliance training

These resources can help organizations understand how AWS supports security, governance, risk management, auditing, and regulatory requirements.

---

## 🧠 Core Mental Model

```
             AWS Compliance
                   |
       +-----------+-----------+
       |                       |
       v                       v
Artifact Agreements     Artifact Reports
       |                       |
       v                       v
Manage AWS             Third-party audit
agreements             and compliance reports
       |                       |
       +-----------+-----------+
                   |
                   v
          Compliance Evidence
```
## Auditing AWS Resources for Compliance

Most organizations have specific **configuration guidelines** that must be followed when creating and managing AWS resources.

Organizations therefore need a way to:

- Assess AWS resource configurations
- Audit resources against defined rules
- Identify configuration changes
- Determine whether resources meet required standards
- Support troubleshooting and remediation

Two AWS services that help with these activities are **AWS Config** and **AWS Audit Manager**.

---

## AWS Config

**AWS Config** is a service used to **assess, audit, and evaluate the configurations of AWS resources**.

It helps organizations determine whether their AWS resources are configured according to a desired state or specific compliance requirements.

### Benefits

AWS Config helps organizations:

- **Evaluate configurations against a desired state**
- **Track and manage resource configuration changes**
- **Simplify troubleshooting**
- **Support remediation of configuration issues**

### Use Cases

AWS Config can be used to:

- Continually audit AWS resource configurations
- Support security monitoring and analysis
- Troubleshoot operational issues
- Manage configuration changes
- Identify resources that do not meet required configurations

### 🧠 Exam Memory

> **AWS Config = Resource Configuration**

Think:

**"Are my AWS resources configured correctly?"**

---

## AWS Audit Manager

**AWS Audit Manager** is a service that continually audits your **AWS usage** to simplify **risk and compliance assessments**.

It helps organizations:

- Collect evidence automatically
- Organize and manage audit data
- Assess compliance
- Support internal risk assessments

### Benefits

AWS Audit Manager helps organizations:

- **Save time** through automated evidence collection
- **Streamline collaboration** across teams
- **Maintain audit integrity** through read-only permissions

### Use Cases

AWS Audit Manager can be used to:

- Automate evidence collection
- Continually audit AWS usage for compliance
- Assess risk and compliance
- Perform internal risk assessments

### 🧠 Exam Memory

> **AWS Audit Manager = Audit Evidence + Compliance**

Think:

**"Can I collect the evidence I need to prove compliance?"**

---

### AWS Config vs AWS Audit Manager

| Service | Main Purpose | Exam Clue |
|---|---|---|
| **AWS Config** | Assess and audit AWS resource configurations | **Is the resource configured correctly?** |
| **AWS Audit Manager** | Collect evidence and support risk/compliance assessments | **Can I prove compliance?** |

## 🧠 Core Mental Model

```
AWS Resources
      |
      v
+----------------+
|   AWS Config   |
+----------------+
      |
      v
Check Resource
Configuration
      |
      v
Does it match
the desired state?
      |
      v
Identify Configuration
Issues / Changes
      |
      v
Troubleshoot & Remediate


AWS Usage & Activity
      |
      v
+---------------------+
|  AWS Audit Manager  |
+---------------------+
      |
      v
Collect Evidence
      |
      v
Organize Audit Data
      |
      v
Risk & Compliance
Assessment
```

## AWS Organizations

## AWS Organizations

**AWS Organizations** helps you centrally **manage and govern multiple AWS accounts** as your environment grows and scales.

It allows you to:

- Centrally manage multiple AWS accounts
- Organize accounts into groups
- Manage policies across groups of accounts
- Automate AWS account creation
- Control permissions using **Service Control Policies (SCPs)**
- Manage and optimize costs across AWS accounts

### Benefits

AWS Organizations provides several benefits, including:

- **Scalability**
  - Quickly scale your AWS environment by programmatically creating new AWS accounts for teams and resources.

- **Centralized permission management**
  - Use **Service Control Policies (SCPs)** to control which AWS services and actions accounts can use.

- **Cost management**
  - Manage and optimize costs across multiple AWS accounts and resources.

- **Centralized governance**
  - Apply consistent policies and controls across your AWS environment.

### Use Cases

AWS Organizations can be used for:

- Automating AWS account creation
- Providing tools and access for security teams
- Controlling user access to designated AWS services
- Sharing common resources across AWS accounts
- Applying centralized governance and policies

---

## Key Concepts of AWS Organizations

An **organization** is a collection of AWS accounts that can be **managed centrally**.

Accounts can be organized into a hierarchical, tree-like structure.

The structure consists of:

- **Organization root** — The top level of the organization
- **Organizational Units (OUs)** — Groups of AWS accounts
- **AWS accounts** — Individual accounts that can be placed directly under the root or inside an OU

### Organization Structure

```
                    AWS Organization
                           |
                         Root
                           |
              +------------+------------+
              |                         |
          OU: Security              OU: Finance
              |                         |
        +-----+-----+             +-----+-----+
        |           |             |           |
     Account A   Account B      Account C   Account D

```

<img width="1680" height="838" alt="M10_L08 OrgnizationsDiagram" src="https://github.com/user-attachments/assets/5ef42f81-c680-4807-b14f-51e372db1db8" />

## Governance

## Governance in the AWS Cloud

**Governance** in AWS helps organizations establish, manage, and enforce rules across their AWS environment.

In this lesson, you will review three AWS services that can help govern AWS services and accounts to meet organizational requirements:

- **AWS Control Tower**
- **AWS Service Catalog**
- **AWS License Manager**

---

## AWS Control Tower

**AWS Control Tower** is a service used to **enforce and manage governance rules** for:

- Security
- Operations
- Compliance

It helps organizations manage governance **at scale across multiple AWS accounts** within their AWS organization.

### Benefits

AWS Control Tower can help organizations:

- Save time when establishing governance
- Quickly set up **multi-account environments**
- Use **preconfigured controls**
- Automate governance using built-in capabilities
- Integrate third-party software at scale
- Apply consistent governance across accounts

### Use Cases

Use AWS Control Tower to:

- Quickly deploy applications
- Provision compliant AWS accounts
- Establish governance across multiple AWS accounts
- Apply consistent security and compliance controls

### 🧠 Exam Memory

> **Control Tower = Multi-account governance**

Think:

**"How do I govern many AWS accounts consistently?"**

→ **AWS Control Tower**

---

## AWS Service Catalog

Managing employee requests for new AWS services or resources can be time-consuming.

Organizations also want to prevent employees from guessing which services, configurations, or settings they should use.

**AWS Service Catalog** helps solve this problem.

With Service Catalog, you can **create, organize, and share a curated catalog of approved AWS resources**.

You can also use it to deploy standardized resources, such as:

- Baseline networking resources
- Security tools
- Approved cloud resources

This allows organizations to maintain consistent governance when provisioning resources, including when setting up new AWS accounts.

### Benefits

AWS Service Catalog:

- Saves time by making approved resources quick to find and deploy
- Provides **self-service access** to approved cloud resources
- Helps teams remain agile
- Improves governance across AWS resources
- Supports consistent resource provisioning across multiple accounts

### Use Cases

Service Catalog can be used to:

- Provision resources across AWS accounts
- Apply access controls
- Provide approved self-service resources
- Accelerate provisioning of **Continuous Integration and Continuous Delivery (CI/CD)** pipelines

### 🧠 Exam Memory

> **Service Catalog = Approved resources + Self-service provisioning**

Think:

**"What AWS resources are employees allowed and expected to deploy?"**

→ **AWS Service Catalog**

---

## AWS License Manager

When companies move workloads from **on premises to the cloud**, they need to determine how to manage their existing software licenses.

One option is the **Bring Your Own License (BYOL)** model.

With BYOL, organizations can use existing software licenses purchased directly from vendors, such as **Microsoft**, with supported AWS services.

Examples include:

- **Amazon EC2 Dedicated Hosts**
- **Amazon WorkSpaces**

Using existing licenses in the cloud can provide:

- Greater flexibility
- Potential cost savings
- Better use of existing software investments

**AWS License Manager** helps organizations manage and govern these software licenses.

---

## AWS License Manager

**AWS License Manager** is a service that helps organizations **manage software licenses and optimize licensing costs**.

### Benefits

License Manager provides:

- **Visibility and control** over software licenses
- License tracking and management
- Better control over license usage
- Reduced risk of license noncompliance
- Potentially optimized licensing costs

### Use Cases

License Manager can be used to:

- Streamline software license management
- Simplify the **Microsoft License Mobility through Software Assurance** experience
- Automate the distribution of software entitlements
- Automate activation of software entitlements
- Manage software licenses across multiple AWS accounts
- Control software license usage by end users

### License Compliance

Managing software licenses can be:

- Time-consuming
- Costly
- Difficult to enforce

License Manager helps reduce the risk of noncompliance by providing controls such as:

- Enforcing license usage limits
- Blocking new launches when limits are reached
- Tracking license consumption
- Controlling software entitlement usage

### 🧠 Exam Memory

> **License Manager = Software licenses + Usage limits + Compliance**

Think:

**"How do I manage and control my software licenses in AWS?"**

→ **AWS License Manager**

---

### Governance Services Comparison

| Service | Main Purpose | Exam Clue |
|---|---|---|
| **AWS Control Tower** | Govern and manage multiple AWS accounts | **Multi-account governance** |
| **AWS Service Catalog** | Provide approved AWS resources for self-service deployment | **Approved resources / provisioning** |
| **AWS License Manager** | Manage and control software licenses | **Software licenses / BYOL** |

## 🧠 Core Mental Model

```
                    AWS Governance
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
   Control Tower    Service Catalog   License Manager
          |               |               |
          v               v               v
   Govern Multiple    Approved AWS     Manage Software
      Accounts          Resources        Licenses
          |               |               |
          v               v               v
   Security +          Self-Service     Compliance +
   Compliance +        Provisioning      Cost Control
   Operations
```
## AWS Health

## Health of Your AWS Cloud Resources

### Notifications on Service Events

**AWS Health** is the primary data source for information about **events and changes that can affect the health of your AWS Cloud resources**.

It provides notifications about:

- **Service events**
- **Planned changes**
- **Account-specific notifications**

These notifications help you understand what is happening in your AWS environment so you can take appropriate action.

---

## AWS Health Dashboard

The **AWS Health Dashboard** provides **account-specific health information** and updates about AWS Health events.

You can use the dashboard to:

- View health information specific to your AWS account
- Receive updates about AWS Health events
- Understand events and changes affecting your resources
- Plan for upcoming changes
- Troubleshoot incidents

AWS Health can also be accessed **programmatically through the AWS Health API**, which is available with **AWS Premium Support**.

### Benefits

AWS Health Dashboard provides:

- **Timely information** about events and changes
- **Actionable guidance** to help resolve issues
- Visibility into **service health**
- An integrated way to manage health information
- Automation capabilities for managing health information at scale

### Use Cases

Use the **AWS Health Dashboard** to:

- View account-specific health information
- Plan for AWS lifecycle events
- Prepare for planned changes
- Troubleshoot incidents
- Respond to service events affecting your AWS resources

---

## AWS Trusted Advisor

## Continuously Evaluating Your AWS Environment

> **Trusted Advisor helps you continuously evaluate your AWS environment to improve cost optimization, performance, security, and resilience.**

---

## AWS Trusted Advisor

Optimizing a large-scale cloud environment is not a one-time task. AWS environments should be continuously reviewed to identify opportunities to improve:

- **Cost optimization**
- **Performance**
- **Security**
- **Resilience**
- **Service limits**

**AWS Trusted Advisor** continuously evaluates your AWS environment using best-practice checks across multiple categories.

All AWS Support plans provide access to **dozens of Trusted Advisor checks**. Business Support and other advanced support plans provide access to **hundreds of checks**.

### Benefits

Trusted Advisor helps you:

- Align your AWS environment with **AWS best practices**
- Identify optimization opportunities
- Prioritize recommendations
- Optimize AWS resources at scale
- Improve security and resilience
- Reduce unnecessary costs
- Monitor service limits

### Use Cases

Trusted Advisor can be used to:

- Optimize AWS costs
- Improve resource efficiency
- Identify security improvement opportunities
- Improve application and infrastructure performance
- Increase resilience
- Track AWS service limits

---

## IAM Access Analyzer

Although **Trusted Advisor** can evaluate aspects of AWS security, it is not designed to provide detailed, fine-grained analysis of IAM permissions.

For analyzing and refining IAM permissions, use **IAM Access Analyzer**.

**IAM Access Analyzer** helps you set, verify, and refine permissions by analyzing external access and validating that IAM policies match your organization's security requirements.

### Benefits

IAM Access Analyzer helps with:

- Refining permissions
- Validating IAM policies
- Supporting the **principle of least privilege**
- Automating IAM policy reviews
- Identifying overly broad permissions
- Improving permission management

### Use Cases

IAM Access Analyzer can be used to:

- Set fine-grained permissions
- Verify who can access what
- Identify external access
- Identify unused access
- Remove unnecessary permissions
- Reduce overly broad access
- Refine IAM policies

---

## Trusted Advisor vs IAM Access Analyzer

| Service | Primary Purpose | Key Question |
|---|---|---|
| **AWS Trusted Advisor** | AWS environment optimization | "How can I improve my AWS environment?" |
| **IAM Access Analyzer** | IAM permission analysis | "Who can access what, and are my permissions too broad?" |

---

## Introduction to Pricing and Support

### AWS Pricing, AWS Support, and Cost Optimization

Understanding AWS pricing is important when designing, deploying, and managing cloud solutions.

AWS pricing is based on several key principles that allow organizations to scale their infrastructure while controlling costs.

---

## Key Concepts of AWS Pricing

### 1. Pay As You Go

With the **Pay As You Go** pricing model, you pay for the AWS resources and services you actually use.

This allows you to:

- Adapt to changing business needs
- Avoid paying for unused capacity
- Reduce the risk of overprovisioning
- Scale resources up or down as requirements change

### Example

```
Business demand increases
        ↓
Use more AWS resources
        ↓
Pay for additional usage

Business demand decreases
        ↓
Use fewer AWS resources
        ↓
Pay less
```

## AWS Pricing and Billing Services

AWS provides several pricing and billing services and tools to help you:

- **Forecast** AWS costs
- **Track** AWS spending and usage
- **Manage** budgets and costs
- **View and analyze** AWS expenses
- **Estimate** the cost of AWS solutions

When you are new to AWS, these services can be difficult to distinguish because they all relate to AWS costs.

The easiest way to remember them is to focus on their **primary purpose**.

---

## AWS Pricing and Billing Services

### AWS Organizations

**AWS Organizations** provides centralized management and governance of your AWS environment.

With AWS Organizations, you can:

- Create AWS accounts
- Group accounts into **Organizational Units (OUs)**
- Centrally manage multiple accounts
- Apply organization-wide policies
- Apply security policies at the account level
- Consolidate billing for multiple AWS accounts
- Use a single payment method for multiple accounts

### Use Cases

- Consolidate multiple AWS accounts into one central organization.
- Implement organization-wide policies.
- Centrally manage and govern AWS accounts.
- Consolidate billing across multiple AWS accounts.

### Mental Model

```
AWS Organizations
        ↓
Multiple AWS Accounts
        ↓
Centralized Management
        ↓
Governance + Policies
        ↓
Consolidated Billing
```
# AWS Support Plans

## Types of AWS Support

AWS offers several support plans designed for different customer needs.

The plans range from **Basic Support** for customers getting started with AWS to **Enterprise Support** for organizations running complex, business-critical, and mission-critical workloads.

Each higher-level plan builds on the previous level by adding:

- More advanced support tools
- Faster response times
- More personalized technical guidance
- Additional Trusted Advisor checks
- Technical Account Management (TAM)

---

# AWS Support Plans

| Support Plan | Recommended For | Response Times | Trusted Advisor | Technical Account Management |
|---|---|---|---|---|
| **Basic Support** | All AWS customers | No technical support response SLA | Core checks | Not included |
| **Developer Support** | Experimenting and testing | < 24 hours for general guidance; < 12 hours when systems are impaired | Core checks | Not included |
| **Business Support** | Production workloads | < 4 hours when production is impaired; < 1 hour when production is down | Full set of checks | Not included |
| **Enterprise On-Ramp** | Production and business-critical workloads | < 30 minutes when a business-critical system is down | Full set of checks | Pool of TAMs |
| **Enterprise Support** | Business-critical and mission-critical workloads | < 15 minutes when a business- or mission-critical system is down | Full set + prioritized recommendations | Designated TAM |

---

# Basic Support

**Basic Support** is included with all AWS customers.

It provides access to foundational AWS resources such as:

- AWS documentation
- Whitepapers
- AWS re:Post
- Core AWS Trusted Advisor checks

Basic Support does not include Technical Account Management.

### Best For

> Customers who are getting started with AWS or managing workloads without requiring personalized technical support.

---

# Developer Support

**Developer Support** is recommended for customers who are:

- Experimenting with AWS
- Testing AWS services
- Developing applications

### Response Times

- **Less than 24 hours** for general guidance
- **Less than 12 hours** when systems are impaired

### Trusted Advisor

- Core AWS Trusted Advisor checks

### Technical Account Management

- Not included

### Best For

> **Development, experimentation, and testing.**

---

## Business Support

**Business Support** is the recommended minimum support tier for **production workloads**.

### Response Times

Includes the response times from the previous plan, plus:

- **Less than 4 hours** when a production system is impaired
- **Less than 1 hour** when a production system is down

### Trusted Advisor

- Full set of AWS Trusted Advisor checks

### Technical Account Management

- Not included

### Best For

> **Production workloads that require faster technical support.**

---

## Enterprise On-Ramp Support

**Enterprise On-Ramp Support** is recommended for:

- Production workloads
- Business-critical workloads

### Response Times

Includes previous plan response times, plus:

- **Less than 30 minutes** when a business-critical system is down

### Trusted Advisor

- Full set of AWS Trusted Advisor checks

### Technical Account Management

A **pool of Technical Account Managers (TAMs)** provides proactive guidance.

### Best For

> Organizations running **production and business-critical workloads** that need proactive technical guidance.

---

## Enterprise Support

**Enterprise Support** is recommended for:

- Business-critical workloads
- Mission-critical workloads

### Response Times

Includes previous plan response times, plus:

- **Less than 15 minutes** when a business-critical or mission-critical system is down

### Trusted Advisor

Includes:

- Full set of AWS Trusted Advisor checks
- Prioritized recommendations from the AWS account team

### Technical Account Management

A **designated Technical Account Manager (TAM)** provides:

- Consultative architectural guidance
- Operational guidance
- Proactive recommendations
- Best-practice guidance

### Best For

> Organizations running **business-critical and mission-critical workloads**.

## AWS Marketplace and AWS Partner Network

AWS provides two important ecosystems that help customers find software, solutions, services, and specialized expertise:

- **AWS Marketplace** → Find, test, and purchase software and solutions.
- **AWS Partner Network (APN)** → Work with AWS Partners that provide specialized solutions and services.

---

## AWS Marketplace

## What Is AWS Marketplace?

**AWS Marketplace** is a digital catalog containing **thousands of software listings from independent software vendors (ISVs)**.

Customers can use AWS Marketplace to:

- Find software that runs on AWS
- Evaluate and test software
- Purchase software
- Review pricing options
- Read reviews from other AWS customers
- Explore solutions by industry
- Explore solutions by use case

Each listing provides information about the available solution, including **pricing options and customer reviews**.

---

## Solutions Available in AWS Marketplace

AWS Marketplace provides solutions across many categories.

### Software as a Service (SaaS)

Examples include:

- Business applications
  - Project management tools
- Marketing tools
  - Customer engagement platforms
- Collaboration tools
  - File-sharing services

> **SaaS = Software applications delivered as a service.**

---

### Machine Learning and AI

AWS Marketplace includes ML and AI solutions such as:

- Prebuilt machine learning models
- Image recognition models
- Natural language processing models
- ML algorithms for training custom models

These solutions can help organizations add AI/ML capabilities without having to build everything from scratch.

---

### Data and Analytics

Examples include:

- Business intelligence platforms
- Data visualization and reporting tools
- Data integration tools

These solutions can help organizations collect, integrate, analyze, and visualize data.

---

## AWS Marketplace by Industry and Use Case

AWS Marketplace also allows customers to explore solutions based on their **industry** and **business requirements**.

### Example: Healthcare

A healthcare organization could use AWS Marketplace to find solutions for:

- Protecting patient records
- Managing sensitive healthcare information
- Analyzing medical data
- Using machine learning to analyze patient histories
- Predicting potential health risks

The key idea is that customers can search for **solutions to specific business problems**, rather than only searching for individual software products.

---

## AWS Partner Network (APN)

## What Is the AWS Partner Network?

The **AWS Partner Network (APN)** is a global community of organizations that use AWS technologies, programs, expertise, and tools to build solutions and services for customers.

AWS Partners work together with AWS to:

- Build innovative solutions
- Solve technical challenges
- Deliver specialized services
- Provide expertise
- Create solutions tailored to specific business needs

---

## Working With AWS Partners

Organizations can work with AWS Partners when they need specialized expertise or solutions.

### Example

A retail company might host its website on AWS.

The company could then work with an AWS Partner specializing in:

- Advanced analytics
- Machine learning
- Customer personalization

The AWS Partner could help improve the website's ability to personalize customer experiences.

