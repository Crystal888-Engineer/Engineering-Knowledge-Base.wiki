# Welcome to the Engineering-Knowledge-Base wiki!

# 📚 How to add a file to your repository

Files in GitHub can do a handful of things, but the main purpose of files is to store data and information about your project. To add a file to a repository, you need at least Write access.

Let’s review how to add a file to your repository.

* On GitHub.com, navigate to the main page of the repository.

* In your repository, browse to the folder where you want to create a file by selecting the creating a new file link or uploading an existing file.

* Once added, above the list of files select the Add file ᐁ drop-down menu. Then select Create new file.

* In the file name field, type the name and extension for the file. To create subdirectories, type the / directory separator.

* In the file contents text box, type content for the file.

* To review the new content, above the file contents, select Preview.

* Select Commit changes.

* In the Commit message field, type a short and meaningful commit message that describes the change you made to the file. You can attribute the commit to more than one author in the commit message.

* Below the Commit message fields, decide whether to add your commit to the current branch or to a new branch. If your current branch is the default branch, you should choose to create a new branch for your commit, and then create a pull request.

* Select Commit changes or Propose changes.

***

## 🌍 Forking and cloning Gists

[Creating Gists](https://docs.github.com/en/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists)

You can fork a gist to create a copy of someone else's gist in your account.

* Navigate to the gist you want to fork.
* Select Fork at the top-right of the gist page.

``git clone https://gist.github.com/your-gist-id.git``

***

## 🌍 Creating, editing, and deleting wiki pages

You can use the GitHub wiki to create and manage documentation for your project.

### To create a wiki page:

* Navigate to the repository.
* Select the Wiki tab.
* Select Create the first page if no pages exist, or New Page to add a page.
* Enter a title and content, then select Save Page.

### To edit a wiki page:

* Navigate to the wiki page you want to edit.
* Select Edit at the top-right.
* Make changes and select Save Page.

### To delete a wiki page:

Deleting a wiki page requires using Git. Clone the wiki repository, remove the file, and push the change.

Learn more about managing wikis in [GitHub Docs - Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).You can use the GitHub wiki to create and manage documentation for your project.

***

## 🌍 The GitHub flow

<img width="2100" height="671" alt="image" src="https://github.com/user-attachments/assets/2f906808-08dc-41c0-80d5-fab312e42826" />

The GitHub flow is a simple workflow that helps you safely make and share changes. It’s great for trying out ideas and collaborating with your team using branches, pull requests, and merges.

Have a look under _Github Exercise_.

***
## 🌍 Git flow

While GitHub Flow is a lightweight workflow designed for continuous delivery, Git flow is a more structured branching model often used in release-driven environments. Git flow has been around longer than GitHub Flow, and you may still see the term master used instead of main as the default branch.

<img width="1150" height="1524" alt="image" src="https://github.com/user-attachments/assets/660bedda-fb28-4548-a2ee-34be7f54582f" />

### Git flow Branch Types

Git flow uses several long-lived and temporary branches:

* **master**: Always reflects production-ready code.
* **develop**: Contains the latest development work for the next release.
* **feature**/*: Used to create new features; branched from develop and merged back when complete.
* **release**/*: Prepares a new production release from develop; allows final testing and minor bug fixes.
* **hotfix**/*: Used to quickly patch production issues; branched from master.

### How the Git flow Process Works

1. Developers create feature branches from develop to build new functionality.
2. When it's time for a release, a release branch is created from develop. This isolates release preparation work so development can continue uninterrupted.
3. Bug fixes can be added to the release branch, but major features should wait for a future release.
4. Once ready, the release branch is merged into master and tagged with a version number. GitHub can use these tags to help you generate release notes.
5. The same release branch should be merged back into develop to keep it in sync.
6. If a critical production bug arises, a hotfix branch is created from master. Once fixed, it’s merged into both master and develop.

***

## 🌍 Issues

GitHub Issues are used to track ideas, feedback, tasks, or bugs for work on GitHub. Issues can be created in various ways, so you can choose the most convenient method for your workflow.

This walkthrough covers how to create an issue from a repository. Issues can also be created from:

An item in a task list.
* A note in a project.
* A comment in an issue or pull request.
* A specific line of code.
* A URL query.

Have a look under _Github Exercise_ for step-by-step instructions.

***

## 🌍 Discussions

Discussions are designed for conversations that aren’t necessarily tied to code—such as Q&A, ideas, or general feedback. They support open, ongoing communication within a shared forum and can be public or private, depending on the repository's visibility.

Have a look under _Github Exercise_ for step-by-step instructions.

***

## 🌍 What are GitHub Pages?

Now let’s take a look at GitHub Pages. You can use GitHub Pages to publicize and host a website about yourself, your organization, or your project directly from a repository on GitHub.com.

GitHub Pages is a static site-hosting service that takes HTML, CSS, and JavaScript files straight from a repository on GitHub. Optionally, you can run the files through a build process and publish a website. You can specify a source branch and folder (e.g., /docs) for your Pages site, and GitHub will host the content publicly.

***

# 📚 GitHub accounts and plans

## 🌍 GitHub account types

It's important to understand that there's a difference between the types of GitHub accounts and the GitHub plans. Here are the three types of GitHub accounts:

* Personal
* Organization
* Enterprise

## 🌍 Personal accounts

**A GitHub personal account **(user account) is your identity on GitHub. It has a unique username and profile, and it owns resources such as repositories, projects, and packages. Any actions you perform—such as creating repositories, opening issues, or reviewing pull requests—are linked to your account. Personal accounts can use either GitHub Free or GitHub Pro.

## 🌍 Organization accounts

**GitHub Organization: **A shared account that allows multiple people to collaborate on repositories, projects, and packages. Users sign in with their own personal GitHub accounts, and all actions are attributed to those accounts. Members can be assigned different roles and permissions, while organization owners and administrators manage settings, security, and access.

## 🌍 Enterprise accounts

GitHub Enterprise Account: A central management account for multiple GitHub organizations. It enables enterprise owners to manage billing, security, policies, and access across all organizations, ensuring consistent governance and administration.

## 🌍 GitHub plans

There are several free GitHub products, in addition to the paid ones:

* GitHub Free for personal accounts and organizations
* GitHub Pro for personal accounts
* GitHub Team
* GitHub Enterprise

## 🌍 GitHub Free

GitHub Free provides the basics for individuals and organizations. Anyone can sign up for the free version of GitHub.

## 🌍 GitHub Free for personal accounts

Signing up for GitHub Free gives a new user a personal user account. A personal user account includes unlimited public and private repositories and unlimited collaborators.

With GitHub Free, a personal account includes:

* GitHub Community Support
* Dependabot alerts
* Two-factor authentication enforcement
* 500-MB GitHub Packages storage
* 120 GitHub Codespaces core hours per month
* 15-GB GitHub Codespaces storage per month
* GitHub Actions:
> * 2,000 minutes per month
> * Deployment protection rules for public repositories

## 🌍 GitHub Free for organizations:

With GitHub Free for organizations, you can work with unlimited collaborators on unlimited public repositories, with a full feature set. Or, unlimited private repositories with a limited feature set.

In addition to the features available with GitHub Free for personal accounts, GitHub Free for organizations includes:

* Team access controls for managing groups

## 🌍 GitHub Pro

GitHub Pro is similar to GitHub Free but comes with upgraded features. The plan is designed for individual developers (using their personal account) who want advanced tools and insight within their repositories but don't belong to a team.

GitHub Pro accounts include all of the features of a GitHub Free account, plus the following advanced features:

* GitHub Support via email
* 3,000 GitHub Actions minutes per month
* 2-GB GitHub Packages storage
* 180 GitHub Codespaces core hours per month
* 20-GB GitHub Codespaces storage per month
* Advanced tools and insights in private repositories:
* Required pull request reviewers
* Multiple pull request reviewers
* Protected branches
* Code owners
* Autolinked references
* GitHub Pages
* Wikis
* Repository insight graphs for pulse, contributors, traffic, commits, code frequency, network, and forks

## 🌍 GitHub Team

GitHub Team is designed for organizations that need enhanced collaboration, security, and workflow management features beyond what’s available in GitHub Free for organizations. While it includes more generous usage limits (like additional GitHub Actions minutes and Packages storage), the real value lies in the advanced features that support teams working together efficiently and securely.

Let's go over the extra features in GitHub Team that help with team collaboration:

* GitHub Support via email
* 3,000 GitHub Actions minutes per month
* 2-GB GitHub Packages storage
* Advanced tools and insights in private repositories:
* Required pull request reviewers
* Multiple pull request reviewers
* Draft pull requests
* Team pull request reviewers
* Protected branches
* Code owners
* Scheduled reminders
* GitHub Pages and Wikis for documentation and web content
* Insightful repository graphs (e.g., pulse, contributors, traffic, commits, network)
* Ability to enable or disable GitHub Codespaces for cloud development

## 🌍 GitHub Enterprise

GitHub Enterprise provides enhanced support, robust security, compliance capabilities, and advanced deployment controls for organizations at scale.

When you sign up for GitHub Enterprise, you create an enterprise account. As the enterprise owner, you can manage multiple organizations under a single umbrella, control administrator access, and enforce consistent security policies across your entire enterprise.

In addition to everything included in GitHub Team, GitHub Enterprise adds:

* Dedicated GitHub Enterprise Support
* Expanded security, compliance, and deployment capabilities
* Centralized user authentication and management through external identity providers
* Deployment protection rules for private or internal repositories
* GitHub Connect, which allows secure sharing of selected data between GitHub Enterprise Server and GitHub Enterprise Cloud—enabling unified contributions, centralized user identity, and greater visibility across environments
* Option to purchase GitHub Advanced Security for enhanced code and dependency protection

## 🌍 GitHub Enterprise options

There are two different GitHub Enterprise options:

* GitHub Enterprise Server (GHES)
* GitHub Enterprise Cloud (GHEC)

The significant difference between GitHub Enterprise Server (GHES) and GitHub Enterprise Cloud is that GHES is a self-hosted solution that allows organizations to have full control over their infrastructure.

The other difference between GHES and GitHub Enterprise Cloud is that GitHub Enterprise Cloud includes a dramatic increase in both GitHub Actions minutes and GitHub Packages storage.

Here are the extra features of GitHub Enterprise Cloud:

* 50,000 GitHub Actions minutes per month
* 50-GB GitHub Packages storage
* A service level agreement for 99.9% monthly uptime
* Option to centrally manage policy and billing for multiple GitHub.com organizations with an enterprise account
* Option to provision and manage the user accounts for your developers, by using Enterprise Managed Users

_GitHub Copilot is not included in any plan by default. However, Copilot Business and Copilot Enterprise can be added to eligible plans._

***

# 📚 GitHub Mobile and GitHub Desktop

## 🌍 GitHub Mobile

GitHub Mobile gives you a way to do high-impact work on GitHub quickly and from anywhere. GitHub Mobile is a safe and secure way to access your GitHub data through a trusted, first-party client application. GitHub Mobile is available for both iOS and Android devices.

With GitHub Mobile you can:

* Manage, triage, and clear notifications from github.com by marking them as read, muting threads, or filtering notifications by type.
* Read, review, and collaborate on issues and pull requests.
* Edit files in pull requests.
* Search for, browse, and interact with users, repositories, and organizations.
* Receive a push notification when someone mentions your username.
* Schedule your push notifications for specific custom hours.
* Secure your GitHub.com account with two-factor authentication.
* Verify your sign in attempts on unrecognized devices.
* Perform lightweight GitHub tasks when you're away from your desktop.

## 🌍 GitHub Desktop

GitHub Desktop is an open-source application that helps streamline your Git workflow. It facilitates collaboration between you and your team and the sharing of Git and GitHub best practices within your team. GitHub Desktop is available for Windows and macOS.

Here are a few of the many things you can do with GitHub Desktop:

* Add repositories to GitHub Desktop to manage existing projects locally.
* Clone repositories from GitHub to quickly set up projects locally and start working.
* Add changes to your commit interactively, making it easier to manage and review changes before committing.
* Quickly add coauthors to your commit, ensuring proper attribution in collaborative projects.
* Check out branches with pull requests to review and collaborate on code changes.
* View CI statuses to ensure code quality and streamline collaboration.
* Compare changed images to visually review updates in image files.

***

# 📚 GitHub billing

GitHub bills accounts based on type—personal, organization, or enterprise. Personal accounts and most organizations receive separate bills, while enterprise accounts can consolidate billing across multiple organizations or route charges to different cost centers based on internal configuration.

## 🌍 Pricing for GitHub Actions

GitHub Actions enable automation of workflows directly within repositories. Its pricing model varies based on repository visibility and account type:

* **Public repositories** – GitHub Actions usage is free for public repositories, providing unlimited minutes on GitHub-hosted runners.

* **Private repositories** – Each account receives a certain number of free minutes and storage for GitHub-hosted runners, depending on the account's plan. 

_For example, GitHub Free for personal accounts includes 2,000 CI/CD minutes per month. Usage beyond the included amounts is managed by spending limits._

## 🌍 Pricing and support options for organizations

GitHub offers various plans tailored to organizational needs, each with distinct features and support options:

**GitHub Free for Organizations Features:**

* Unlimited public/private repositories
* Community support
* 2,000 CI/CD minutes per month

**GitHub Team Features:**

* Everything in Free, plus:
> * More collaboration tools
> * Code owners
> * Required reviews
> * Enforced branch protections
> * Email support

**GitHub Enterprise Features:**

* Everything in Team, plus:
> * SAML (Security Assertion Markup Language) single sign-on
> * Advanced auditing
> * GitHub Connect
> * 24/7 support
> * Enterprise-level security features

For more information about available features and pricing tiers, see GitHub’s [pricing page](https://github.com/pricing).

## 🌍 Usage-based billing for licenses (metered billing)

With the enhanced billing platform, GitHub introduced a usage-based billing model for licenses:

* **Monthly billing **– Organizations are billed monthly for the exact number of GitHub Enterprise and GitHub Advanced Security licenses used.

* **Pro rata charges** – If a user starts consuming a license partway through the month, the organization is charged a pro rata amount for that user's usage.

* **Dynamic adjustments **– If a user stops consuming a license during the month, the billing for the following month reflects this change, ensuring organizations only pay for active users.

This model eliminates the need to purchase a predefined number of licenses in advance, offering flexibility, and cost efficiency.

## 🌍 Billing platform’s new capabilities

GitHub's enhanced billing platform provides improved tools for financial management:

* **Granular spending controls** – Administrators can set specific spending limits for services like GitHub Actions and GitHub Packages, preventing unexpected overages.

* **Detailed usage insights** – The platform offers in-depth visibility into product usage, allowing organizations to monitor consumption patterns and optimize resource allocation.

* **Automated reporting** – Features for automating usage reporting streamline financial oversight and facilitate internal chargebacks.

## 🌍 Additional considerations

* **GitHub Codespaces** – Using GitHub Codespaces incurs extra charges based on storage and compute time, depending on your plan.

* **Billing alerts** – Admins can receive alerts when approaching spending limits through the GitHub UI and by email notifications.

_Refer to GitHub Exercises for code samples_

***

## 🌍 License Usage Stats in Machine and Peripheral Devices

Tracking license usage is essential for cost optimization and security compliance. Machine accounts (used for automation) and peripheral services (such as CI/CD, integrations, and API consumers) can consume licenses, impacting enterprise costs and resource management.

## 🌍 Understanding Machine Accounts and Peripheral Services

### 🤖 Machine Accounts

A Machine Account is a GitHub account used by software or automation, rather than a person. It performs tasks automatically, such as running scripts, deploying applications, or integrating with external tools.

**Key Points**
* Used by automation, not human users.
* Runs scripts, deployments, and other automated workflows.
* Commonly used with CI/CD tools such as GitHub Actions, Jenkins, and CircleCI.
* Has its own GitHub account and credentials.
* Counts as a licensed GitHub user (consumes a GitHub license).

Think of it as: A dedicated GitHub user account that allows software to securely perform tasks on behalf of a team without using a person's account

### 🤖 Peripheral Services

**Peripheral Services** are **external tools and services** that connect to GitHub using its APIs. They extend GitHub's functionality by automating tasks, integrating workflows, and improving development processes.

#### Common Examples

* **CI/CD Tools** – GitHub Actions, GitHub Runners, Jenkins
* **Security Tools** – Dependabot, Snyk, CodeQL
* **Third-Party Integrations** – Slack, Jira, Datadog
* **Self-hosted GitHub Runners** – Execute workflows on your own infrastructure

#### Why They Matter

* Identify **unused integrations** and reduce unnecessary costs.
* Monitor connected services and automation.
* Detect **inactive or misconfigured** services that could create security risks.
* Ensure integrations continue to function correctly and securely.

> **Think of it as:** Peripheral services are the external tools that connect to GitHub to automate work, enhance security, and integrate with other systems.

## 🌍 Best Practices for Managing Machine Accounts & Peripheral Services Licenses

The following best practices will help you audit usage, enforce policies, and streamline your automation footprint:

* **Audit Machine Accounts Regularly:** Identify and deactivate unused machine accounts.
> * Over time, organizations accumulate unused or stale machine accounts that may still have access to repositories and systems.
> * Unused accounts increase security risks, as they can be exploited if compromised.
> * Regular audits ensure that only active and necessary machine accounts exist, reducing exposure to unauthorized access.

* **Monitor API Usage:** Track third-party tools consuming enterprise licenses.
> * Many third-party applications, CI/CD pipelines, and integrations consume GitHub API resources and enterprise licenses.
> * Excessive API calls can lead to rate limits, affecting developers' workflows.
> * Unauthorized or unknown API usage can expose sensitive data and security vulnerabilities.

* **Optimize Runner Usage:** Identify idle self-hosted runners and reduce GitHub-hosted runner costs.
> * Self-hosted and GitHub-hosted runners execute CI/CD workflows. Inefficient use leads to unnecessary costs.
> * Idle self-hosted runners waste computing resources and may expose organizations to security risks if left unmonitored.
> * GitHub-hosted runners operate on a pay-as-you-go basis, and optimizing usage can significantly reduce costs.

* **Restrict Machine Accounts:** Limit their permissions and enforce security policies.
> * Machine accounts should not have unnecessary access to repositories, reducing the risk of privilege escalation.
> * If compromised, machine accounts can be exploited to manipulate source code, deploy malicious changes, or expose secrets.
> * Enforcing security policies helps ensure compliance and minimizes potential breaches.

Tracking license usage for machine accounts and peripheral services is crucial for cost optimization, security, and compliance in GitHub Enterprise. Admins should leverage GitHub UI, GraphQL, and REST APIs to identify inactive accounts, optimize usage, and prevent unnecessary spending.

***

# 📚 Metered Usage Reports

GitHub provides detailed billing and consumption reports to track the usage of metered products. These reports help administrators monitor costs, allocate resources efficiently, and ensure compliance with organizational policies.

## 🌍 GitHub Actions Minutes

GitHub Actions is a CI/CD automation tool where workflows run on virtual machines. The minutes consumed in these workflows are metered based on repository type, runner type, and usage.

**Billing Details**
* Free Allocation:
> * Public repositories get unlimited free minutes.
> * Private repositories receive free minutes based on the plan:
> > * GitHub Free: 2,000 minutes/month
> > * GitHub Pro: 3,000 minutes/month
> > * GitHub Team: 3,000 minutes/month
> > * GitHub Enterprise: 50,000 minutes/month
* Pricing per Runner Type (as of 2024):
> * Linux: .008 per minute
> * Windows: .016 per minute
> * macOS: .08 per minute

**Optimization Strategies**
* Use self-hosted runners for high-volume workflows to reduce costs.
* Optimize workflow scripts by caching dependencies and reducing redundant jobs.
* Limit workflows to only trigger when necessary (e.g., push to main branch only).

## 🌍 Storage for GitHub Packages
GitHub Packages allows storing artifacts, container images, and dependencies. Storage is metered based on the volume of stored data and data transfer usage.

**Billing Details**
* Free Allocation:
> * Public repositories: Free storage and bandwidth.
> * Private repositories:
> * Storage up to 2GB
> * Data transfer up to 1GB per month

**Optimization Strategies**
* Regularly delete unused packages or enable retention policies.
* Store frequently accessed images in a centralized registry to reduce duplication.
* Use compressed formats to reduce storage consumption.

For details on storage limits and usage beyond the free allocation, see [GitHub’s pricing page](https://github.com/pricing).

**Go to GitHub Exercises for samples**

## 🌍 GitHub Enterprise (GHE) Licenses

**Billing Details**
> * Pricing Model:
> * Each user with access to private repositories consumes one license.
* Organizations pay per user annually or monthly.
* Inactive Users:
> * If an admin removes a user, the license remains assigned for the billing period but can be reallocated.

**Optimization Strategies**
* Audit inactive users and revoke access to free up licenses.
* Use SSO and SCIM provisioning to automate user management.

## 🌍 GitHub Advanced Security (GHAS) Licenses

**Billing Details**
> * Pricing Model:
> * Charged per unique committer per month.
* If a committer contributes to multiple repositories, they only count once.
* **Free Tier:** Not available (only for public repositories).

**Optimization Strategies**
* Restrict GHAS to repositories that truly need advanced security.
* Use branch protections to limit unnecessary scans on feature branches.

## 🌍 GitHub Copilot
GitHub Copilot provides AI-driven code completion and suggestions, billed per user.

**Billing Details**
* Access Model:
> * Available for individuals and businesses with different subscription options.
* Free Access:
> * Free for students and verified open-source maintainers.
> * Free for select enterprise customers (trial-based).

**Optimization Strategies**
* Regularly review and deactivate Copilot for users who don’t need it.
* Encourage developers to disable Copilot in projects where AI-generated code is unnecessary.

## 🌍 Large File Storage (LFS)

GitHub LFS is used for storing large binary files separately from Git repositories.

**Billing Details**
* Free Tier:
* 1GB of storage per account per month
* 1GB of bandwidth usage per month

For more information on Git Large File Storage (LFS) usage and limits, see [GitHub's LFS documentation](https://docs.github.com/en/github/managing-large-files/about-git-large-file-storage#about-storage-and-bandwidth-usage).

**Optimization Strategies**
* Use external storage services (e.g., AWS S3, Azure Blob Storage) for large files.
* Delete unused large files to optimize storage.
* Enable Git LFS file pruning to remove unreferenced objects.

***

# 📚 Github Code Scanning

This module introduces you to code scanning and its features. You'll learn how to implement code scanning using CodeQL, third-party tools, and GitHub Actions. You'll also learn about the different ways you can configure code scanning to optimize your experience.

## 🌍 What is code scanning?

Code scanning uses CodeQL to analyze the code in a GitHub repository to find security vulnerabilities and coding errors. Code scanning is available for all public repositories, and for private repositories owned by organizations where GitHub Advanced Security is enabled. If code scanning finds a potential vulnerability or error in your code, GitHub displays an alert in the repository's Security tab. After you fix the code that triggered the alert, GitHub closes the alert.

### 🤖 About code scanning with CodeQL

CodeQL is the code analysis engine GitHub developed to automate security checks. You can analyze your code using CodeQL and display the results as code scanning alerts. There are three main ways to set up CodeQL analysis for code scanning:

* Use default setup to quickly configure CodeQL analysis for code scanning on your repository. The default setup handles choosing the languages to analyze, query suite to run, and events that trigger scans with the option to manually configure the languages and query suites. This setup option runs code scanning as a GitHub Action.

* Use advanced setup to add the CodeQL workflow directly to your repository. Adding the CodeQL workflow directly into your repository generates a customizable workflow file, which uses the [github/codeql-action](https://github.com/github/codeql-action/) to run the CodeQL CLI as a GitHub Action.

* Run the CodeQL CLI directly in an external CI system and upload the results to GitHub.

CodeQL supports both compiled and interpreted languages, and it can find vulnerabilities and errors in code written in the following supported languages:

* C or C++
* C#
* Go
* Java/Kotlin
* JavaScript/TypeScript
* Python
* Ruby
* Swift

## 🌍 Enable code scanning with third party tools

Instead of running code scanning in GitHub, you can perform analysis elsewhere and then upload the results. Alerts for code scanning that you run externally are displayed in the same way as those you run within GitHub. You can upload **Static Analysis Results Interchange Format (SARIF)** files generated outside GitHub or with GitHub Actions to see code scanning alerts from third-party tools in your repository.

### 🤖 About SARIF file uploads for code scanning

GitHub creates code-scanning alerts in a repository using information from SARIF files. You can generate SARIF files using many static analysis-security testing tools, including CodeQL. The results must use **SARIF version 2.1.0.**

You can upload the results using the code-scanning API, the CodeQL CLI, or GitHub Actions. The best upload method will depend on how you generated the SARIF file.

### 🤖 Code-scanning API

The code-scanning API lets you retrieve information on code scanning alerts, analyses, databases, and default setup configuration from a repository. Additionally, you can update code-scanning alerts and the default setup configuration. You can use the endpoints to create automated reports for the code-scanning alerts in an organization or upload analysis results generated using offline code-scanning tools.

You can access the GitHub API over HTTPS from https://api.github.com. All data is sent and received as JSON. The API uses custom media types to let consumers choose the format of the data they wish to receive. Media types are specific to resources, allowing them to change independently and support formats that other resources don't.

There's one supported custom media type for the code scanning REST API, application/sarif+json.

You can use this media type with GET requests sent to the /analyses/{analysis_id} endpoint. When you use this media type with this operation, the response includes a subset of the actual data that was uploaded for the specified analysis, rather than the summary of the analysis that's returned when you use the default media type. The response also includes additional data such as the github/alertNumber and github/alertUrl properties. The data is formatted as SARIF version 2.1.0.

The following is an example cURL command using the API to list the code scanning alerts for an organization:

`
curl -L \ 

-H "Accept: application/vnd.github+json" \ 

-H "Authorization: Bearer <YOUR-TOKEN>" \ 

-H "X-GitHub-Api-Version: 2022-11-28" \ 

https://api.github.com/orgs/ORG/code-scanning/alerts

`
Review the [GitHub REST API docs](https://docs.github.com/rest/code-scanning/code-scanning) for more information about the using the code scanning API.

### 🤖 CodeQL CLI

The CodeQL CLI is a standalone product that you can use to analyze code. Its main purpose is to generate a database representation of a codebase, a CodeQL database. Once the database is ready, you can query it interactively, or you can run a suite of queries to generate a set of results in SARIF format and upload the results to GitHub.com. The CodeQL CLI is free to use on public repositories maintained on GitHub.com, and it's available to use on customer owned private repositories with an Code Security license. Download the CodeQL bundle from https://github.com/github/codeql-action/releases.

The bundle contains:

* CodeQL CLI product
* A compatible version of the queries and libraries from https://github.com/github/codeql
* Precompiled versions of all the queries included in the bundle

You should always use the CodeQL bundle, because this ensures compatibility and also gives much better performance than a separate download of the CodeQL CLI and checkout of the CodeQL queries.

### 🤖 Code-scanning analysis with GitHub Actions

To use GitHub Actions to upload a third-party SARIF file to a repository, you'll need a GitHub Actions workflow. A GitHub Actions workflow is an automated process, made up of one or more jobs, configured as a** .yml** file. Workflows are stored in the **.github/workflows **directory for your repository.

Your workflow uses the upload-sarif action, which is part of the **github/codeql-action** repository. This workflow includes input parameters that you can use to configure the upload.

The main input parameter is sarif-file, which configures the file or directory of SARIF files to be uploaded. The directory or file path is relative to the root of the repository.

The **upload-sarif** action can be configured to run when the **push **and **scheduled **event occurs.

This example outlines the elements of the **upload-sarif** action yml file:

`
name: 'Code Scanning : Upload SARIF' 

description: 'Upload the analysis results' 

author: 'GitHub' 

inputs: 

sarif_file: 

description: | 

The SARIF file or directory of SARIF files to be uploaded to GitHub code scanning. 

See https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/ 

uploading-a-sarif-file-to-github#uploading-a-code-scanning-analysis-with-github-actions 

for information on the maximum number of results and maximum file size supported by code scanning. 

required: false 

default: '../results' 

checkout_path: 

description: "The path at which the analyzed repository was checked out. 

Used to relativize any absolute paths in the uploaded SARIF file." 

required: false 

default: ${{ github.workspace }} 

token: 

default: ${{ github.token }} 

matrix: 

default: ${{ toJson(matrix) }} 

category: 

description: String used by Code Scanning for matching the analyses 

required: false 

wait-for-processing: 

description: If true, the Action will wait for the uploaded SARIF to be processed before completing. 

required: true 

default: "false" 

runs: 

using: 'node12' 

main: '../lib/upload-sarif-action.js'

`
Each time the results of a new code scan are uploaded, the results are processed and alerts are added to the repository. GitHub uses properties in the SARIF file to display alerts. For example, to prevent duplicate alerts for the same problem, code scanning uses fingerprints to match results across various runs so they only appear once in the latest run for the selected branch. SARIF files created by the CodeQL analysis workflow include this fingerprint data in the **partialFingerprints **field. If you upload a SARIF file using the **upload-sarif** action and this data is missing, GitHub attempts to populate the **partialFingerprints** field from the source files.

For more information on Code Scanning [Githbub Code Scanning](https://learn.microsoft.com/en-us/training/modules/configure-code-scanning/3-enable-code-scanning-with-third-party-tools)

### 🤖 Use Copilot Autofix suggestions

itHub Copilot Autofix helps developers resolve code scanning alerts by suggesting targeted code changes. Autofix uses information from the alert, the codebase, and the pull request to generate a potential fix. You don't need a separate GitHub Copilot subscription to use Copilot Autofix. It is available for public repositories on GitHub.com and for organization-owned repositories with GitHub Code Security enabled.

Autofix suggestions are not automatic fixes. They are proposed changes that must be reviewed, tested, and approved like any other code change.

When reviewing an Autofix suggestion:

1. Read the alert and understand the security issue.
2. Review the suggested code changes.
3. Confirm that the fix addresses the alert without changing intended behavior.
4. Run the project's tests and any required security checks.
5. Modify the suggestion if needed.
6. Commit the fix to the pull request.
7. Confirm that the code scanning alert is resolved after checks run again.

If an Autofix suggestion isn't appropriate, dismiss the suggestion rather than applying it. If the alert itself doesn't need to be fixed, dismiss the alert with the correct reason and a clear comment.

***

## 🌍 GitHub Copilot

GitHub Copilot is an AI-powered developer assistant that helps you work faster and with greater confidence throughout the software development lifecycle. Copilot uses the context of your code and comments to help generate code, explain existing logic, refactor implementations, fix bugs, and write tests—all directly from your development environment.

OpenAI created the generative pretrained language model in GitHub Copilot, powered by OpenAI Codex. An extension is available for Visual Studio Code (VS Code), Visual Studio, Neovim, and the JetBrains suite of integrated development environments (IDEs).

Developers have reported the following benefits while using GitHub Copilot:

* 46% of new code now written by AI
* 55% faster overall developer productivity
* 74% of developers feeling more focused on satisfying work

### 🤖 Copilot chat
GitHub Copilot includes an interactive chat experience directly inside supported editors (like Visual Studio Code, Visual Studio, and others). With chat, you can:

* Ask questions about your code
* Get explanations of logic or errors
* Generate tests or documentation
* Explore how to implement new features
* The chat understands your code context and relates responses back to your project.

### 🤖 Copilot pull request summaries
When you open a pull request, Copilot can automatically generate a summary description of the changes. This helps reviewers understand intent, reduces the work in writing PR text, and improves clarity in collaboration.

### 🤖 Copilot code review assistance
Copilot can assist in code review workflows by suggesting potential issues to look at, describing changes, pointing out edge cases, and proposing improvements for reviewers. This helps speed up review cycles and reduce manual overhead.

### 🤖 Copilot for the CLI
Next to the editor and pull requests, the terminal is the place where developers spend the most time. However, even the most proficient developers need to scroll through many pages to remember the precise syntax of many commands. The GitHub Copilot command-line interface (CLI) allow you:

* ask for command suggestions, code snippets
* generate shell scripts
* understand output or errors
* generate and improve projects from the CLI

### 🤖 Copilot Spaces
Copilot Spaces provide a dedicated place to collaborate with AI on a project. In Spaces, you can:

* explore project structure
* ask high‑level planning questions
* refine requirements
* iterate on designs

Spaces offer a context‑rich environment where Copilot retains knowledge of your repository and workflow.

### 🤖 Copilot Cloud Agent
The Copilot Cloud Agent acts as an autonomous AI assistant. It performs multi-step coding tasks based on your instructions. 

You can ask it to:

* Generate multiple related files
* Implement a feature set
* Build scaffolding from a specification

Copilot executes these tasks under your direction, helping you complete complex workflows faster and stay in the flow.

[Subscription plans](https://docs.github.com/en/copilot/get-started/plans)
GitHub Copilot is available in several plans, each offering different capabilities for individuals, teams, and organizations.

### 🤖 GitHub Copilot Free
GitHub Copilot Free allows individual developers to use GitHub Copilot at no cost. 

The Copilot Free plan includes limited monthly usage for code completions and chat, along with access to supported AI models.

Key features:
* Code completions in supported editors
* Limited monthly completions and chat requests
* Access to advanced AI models

### 🤖 GitHub Copilot Pro

GitHub Copilot Pro is designed for individual developers who want enhanced capabilities beyond the Free plan.

Key features:
* Higher usage limits compared to the Free plan
* Priority access to the latest AI models
* Advanced code suggestions and explanations
* Integration with supported IDEs (VS Code, Visual Studio, JetBrains, Neovim)
* Automated test generation and code explanation features

### 🤖 GitHub Copilot Pro+

Copilot Pro+ includes all the features of Copilot Pro with additional access to premium model usage and priority performance on high-demand resources. It's suited for individuals with higher usage needs.

Key features:
* All Pro features
* Additional premium request capacity
* Priority infrastructure access

### 🤖 GitHub Copilot Business

GitHub Copilot Business is for organizations that want to manage Copilot access and benefit from additional security and compliance features.

Key features:
* Centralized management and policy controls
* Security vulnerability filtering
* Code referencing and public code filtering
* IP indemnity and enterprise-grade security, safety, and privacy
* Chat in IDE and mobile
* Filter for public code

###  🤖 GitHub Copilot Enterprise

GitHub Copilot Enterprise is designed for large organizations and enterprises that require advanced capabilities, deeper integration, and enhanced personalization.

Key features:
* All Business features
* Personalized code suggestions based on internal/private code
* Integration with GitHub Enterprise Cloud
* AI-powered search and documentation generation across your codebase
* Enhanced pull request support with AI-powered tags and summaries
* Organization-wide customization and fine-tuning of Copilot models
* Deep integration with GitHub for chat and codebase exploration.

GitHub Copilot Enterprise includes everything in GitHub Copilot Business, plus a layer of personalization for organizations. It provides integration into GitHub as a chat interface, so developers can converse about their codebase. It also provides action buttons throughout the platform.

[How to interact with Copilot](Interact with Copilot) or Go to GitHub Exercise in this Wiki.

# 📚 Code with GitHub Codespaces

GitHub Codespaces is an instant, cloud-based development environment that uses a container to provide you with common languages, tools, and utilities for development.

<img width="1144" height="643" alt="image" src="https://github.com/user-attachments/assets/9ee5829c-85e0-4d2f-b0c2-2e5be2d6c630" />

## 🌍 Create a Codespace

You can create a Codespace on GitHub.com, in Visual Studio Code, or by GitHub CLI. There are four ways to create a Codespace:

* From a GitHub template or any template repository on GitHub.com to start a new project.
* From a branch in your repository, for new feature work.
* From an open pull request, to explore work-in-progress.
* From a commit in a repository's history to investigate a bug at a specific point in time.

You can create more than one Codespace per repository or even per branch. However, there are limits to the number of Codespaces you can create and run at the same time. When you reach the maximum number of Codespaces and try to create another, a message is displayed. The message tells you that an existing Codespace needs to be removed/deleted before a new Codespace can be created.

When creating a new Codespace each time you work on a project, you should regularly push your changes to ensure that any new commits are on GitHub. When using a long-running Codespace for a new project, pull from the repository's default branch each time you start working in Codespace to enable your environment to get the latest commits. The workflow is similar to working with a project on a local machine.

Repository administrators can enable GitHub Codespaces prebuilds for a repository to speed up Codespace creation.

<img width="1138" height="811" alt="image" src="https://github.com/user-attachments/assets/961c3bbb-a507-4555-9ace-7c5fec97942f" />

When you create a GitHub Codespace, four processes occur:

* A virtual machine and storage are assigned to your Codespace.
* A container is created.
* A connection to the Codespace is made.
* A post-creation setup is made.

### 🤖 Save changes in a Codespace
When you connect to a Codespace through the web, AutoSave is automatically enabled to save changes after a specific amount of time passes. When you connect to a Codespace through Visual Studio Code running on your desktop, you must enable AutoSave.

### 🤖 Open an existing Codespace

To resume an existing Codespace, you can go to the repository where the Codespace exists, select the , key and then select Resume this codespace. Or, you can open https://github.com/codespaces in the browser, select the repository, and then select the existing Codespace.

### 🤖 Internet connection while using GitHub Codespaces

A Codespace requires an internet connection. If the connection to the internet is lost while working in a Codespace, you aren't able to access your Codespace. However, any uncommitted changes are saved. When you reestablish the internet connection, you can access the Codespace in the same state that it was left in when the connection was lost.

### 🤖 Rebuild a Codespace
You can rebuild your Codespace to implement changes to your dev container configuration. For most uses, you can create a new Codespace as an alternative to rebuilding a Codespace. When you rebuild your Codespace, images from the cache speed-up the rebuild process. You can also perform a full rebuild to clear the cache and rebuild the container with fresh images.

When you rebuild the container in a Codespace, changes you made outside the /workspaces directory are cleared. Changes you made inside the /workspaces directory, including the clone of the repository or template you created the Codespace from, are preserved over a rebuild.

### 🤖 Delete a Codespace
You can create a Codespace for a particular task. After you push your changes to a remote branch, then you can safely delete that Codespace.

If you try to delete a Codespace with unpushed git commits, the editor notifies you that you have changes that aren't yet pushed to a remote branch. You can push any desired changes and then delete your Codespace. You can also continue to delete your Codespace and any uncommitted changes or export the code to a new branch without creating a new Codespace.

### 🤖 What you can customize

There are many ways you can customize your Codespace. Let's review each one.

* **Settings Sync: **You can synchronize your Visual Studio Code (VS Code) settings between the desktop application and the VS Code web client.

* **Dotfiles:** You can use a dotfiles repository to specify scripts, shell preferences, and other configurations.

* **Rename a Codespace:** When you create a Codespace, an autogenerated display name is assigned to it. If you have multiple Codespaces, the display name helps you to differentiate between Codespaces. You can change the display name for your Codespace.

* **Change your shell:** You can change your shell in a Codespace to keep the setup you're used to. When you're working in a Codespace, you can open a new terminal window with a shell of your choice, change your default shell for new terminal windows, or install a new shell. You can also use dotfiles to configure your shell.

* **Change the machine type:** You can change the type of machine that's running your Codespace, so that you're using resources appropriate for the work you're doing.

* **Set the default editor:** You can set your default editor for Codespaces in your personal settings page. Set your editor preference so that when you create a Codespace or open an existing Codespace, it opens to your default editor.
> * Visual Studio Code (desktop application)
> * Visual Studio Code (web client application)
> * JetBrains Gateway - for opening Codespaces in a JetBrains IDE
> * JupyterLab - the web interface for Project Jupyter

* **Set the default region: **You can set your default region in the GitHub Codespaces profile settings page to personalize where your data is held.

* **Set the timeout:** A Codespace will stop running after a period of inactivity. By default this period is 30 minutes, but you can specify a longer or shorter default timeout period in your personal settings on GitHub. The updated setting applies to any new Codespaces you create, or to existing Codespaces the next time you start them.

* **Configure automatic deletion: **Inactive Codespaces are automatically deleted. You can choose how long your stopped Codespaces are retained, up to a maximum of 30 days.

### 🤖 Add to your Codespace with extensions or plugins

You can add plugins and extensions within a Codespace to personalize your experience in JetBrains and VS Code.

If you work on your Codespaces in the VS Code desktop application or the web client, you can add any extensions you need from the Visual Studio Code Marketplace. Refer to [Supporting Remote Development and GitHub Codespaces](https://code.visualstudio.com/api/advanced-topics/remote-extensions) in the VS Code documentation for information on how extensions run in GitHub Codespaces.

## 🌍 Codespaces versus GitHub.dev editor

You're probably asking yourself, when should I use GitHub Codespaces and when should I use GitHub.dev?

You can use GitHub.dev to navigate files and sources code repositories from GitHub, and make and commit code changes. You can open any repository, fork, or pull request in GitHub.dev editor.

If you want to do more heavy lifting like testing your code, use GitHub Codespaces. It has compute associated with it so you can build your code, run your code, and have terminal access. GitHub.dev doesn't have compute in it. With GitHub Codespaces, you get the power of a personal Virtual Machine (VM) with terminal access, the same way you could use your local environment, just in the cloud.

You can start your workflow in GitHub.dev and continue working on a Codespace. If you try to access the Run and Debug View or the Terminal, you see a notification that they're not available in GitHub.dev.

[Codespaces versus GitHub.dev editor](https://learn.microsoft.com/en-us/training/modules/code-with-github-codespaces/4-codespaces-versus-github-dev-editor)

***
# 📚 Github Projects

[Guide to setting up Github Projects](https://learn.microsoft.com/en-us/training/modules/manage-work-github-projects/1-introduction)

***

# 📚 Contribute to an open-source project on GitHub

## 🌍 Find an open-source project that needs contributions

> One important tip: All kinds of contributions are valuable. Your level of experience or knowledge of the project doesn't matter here. We all have something we can contribute. Be confident in yourself. The most important thing here is the will to help.

### 🤖 Use GitHub search

* You can also use GitHub search to explore topics and related projects. Head to [GitHub search](https://github.com/search), and enter your topic word.

* You can then narrow your search by selecting Topics in the left sidebar.

* From there, you can find repositories relevant to your search keyword and repositories curated by community members.

**Most projects will have these documents at the top level of the repository:**

* **LICENSE**: The project must contain an [open-source license](https://choosealicense.com/). If the project doesn't have a license, it's not open source.

* README: The README file usually serves as the welcome page for the project. It generally provides information on how to get started using the project. It's also common for it to add information on how to engage with the community.

* **CONTRIBUTING**: As its name suggests, this document provides guidance on how to contribute to the project. It usually describes how the contribution process works, and includes details on how to set up your development environment.

* **CODE_OF_CONDUCT**: The code of conduct sets ground rules for community members. By doing so, it helps make the community a safe and welcoming environment for all.

Although not all projects have CONTRIBUTING or CODE_OF_CONDUCT documents, having these documents is a good indication of how friendly and welcoming a project is.

A good way to familiarize yourself with the community is by reading through some of these communication channels:

* **Issue tracker:** Where folks discuss issues and tasks related to the project. To find the issues in GitHub, you can go to the main page of the repository on GitHub and add /issues to the end of the URL, for example: https://github.com/jupyter/notebook/issues.

* **Pull request:** Where folks discuss and review changes to the project. You can find it in GitHub by adding pulls to the project's URL, for example, https://github.com/jupyter/notebook/pulls.

* **Chat channels and forums:** Some projects use chat channels, such as Slack, Gitter, and IRC, or forums like Discourse for conversations and discussions.

### 🤖 Identify tasks to work on
You've found a project, you've read the contribution guidelines, and now you're ready to contribute.

Perhaps you've already identified something to work on, such as fixing broken links or updating the docs. A good way to find beginner-friendly issues to help with is by visiting the project's /contribute URL, for example: [Github Contrabution URL](https://github.com/jupyter/notebook/contribute)

You'll notice that most of the issues displayed in the contribute URL will have labels such as good-first-issue, help wanted, beginner-friendly, and so on. Labels are often used to provide top-level information of the issue and the type of help needed.

<img width="1082" height="792" alt="image" src="https://github.com/user-attachments/assets/131665f8-b212-4aab-b656-0b6fca3bb2ff" />

## 🌍 Sponsor a project
There are many ways to contribute to open source. You can financially support the folks who build and maintain the open-source ecosystem through code, leadership, mentorship, design, and beyond.

Open source heavily relies on volunteer work. GitHub Sponsors allow you to fund projects and individuals to help them keep doing their open-source work, while giving them the recognition they deserve.

If a project is eligible for sponsorship through GitHub Sponsors, you'll find a Sponsor button on the project's main page.

## 🌍 Communicate your intent to maintainers

If you want to work on an existing issue, check that nobody is assigned to it by looking at the Assignees section. Also check the Linked pull requests section. A linked pull request means somebody is already working on it. Look through the comments to see if someone stated their interest to work on the issue. If everything's clear, post a comment on the issue to indicate your interest to work on it. That way, you're telling people who might come later that someone's working on the issue. Also, if needed, maintainers can reply to you with guidance and advice.

If you want to work on a new feature or a bug that's not already present in the issue tracker, create a new issue. Make sure to follow the issue template if one is proposed, and clearly express your intent to work on the issue. If it's a new feature proposition or if the issue requires many changes, make sure to get the maintainers' approval before you move on to the next step.

### 🤖 Create a pull request step by step

1. Open the GitHub page of the project to which you want to contribute.

2. Select the Fork button to create a copy of the repository on your GitHub account. This step is necessary because, by default, you don't have the permissions to make any changes on a public repository unless it's your own copy. By forking the project, you're creating a copy where you can make changes

3. Select Your repositories from your account profile menu.
4. Select the repository fork.

5. Select the Code button to get information on how to "clone" the Git repository to your local machine.
6. Select the clipboard icon to copy the repository URL, then enter in a terminal

> This command will create a copy of the repository on your local machine.

> Alternatively, you can use [GitHub Desktop](https://desktop.github.com/) if you prefer to use an application. Or, you can use [GitHub Codespaces](https://github.com/features/codespaces) if the option is proposed to you. If you're a Visual Studio Code user, GitHub Codespaces will feel familiar to you.

7. After the project has finished cloning, enter the project folder:
'cd <PROJECT_FOLDER>'

8. (Optional) Create a new branch by using the following command:
'git checkout -b <BRANCH_NAME>'

9. Make the desired changes to the project and commit them:
'
git add .
git commit -m "<COMMIT_MESSAGE>"
'
10. Push your changes to the remote by using the command:

> This command creates a new branch on the upstream repository on GitHub (your fork), and pushes all your commits to it.

11. Open your project fork on GitHub, and select the Compare & pull request button in the suggestion box that appears.
12. Fill in the title and description and select Create pull request.

### 🤖 Ask for guidance or reviews on pull requests
You might be unsure about some changes you made and want to get the maintainers' opinions. The best way to do that is to comment directly on the pull requests. If you consider your changes a work-in-progress, you also have the option to create a draft pull request instead to ask for guidance or help from other contributors.

### 🤖 Respond to comments on your pull request
Remember to always be respectful in all your exchanges and to follow the code of conduct. It's likely that before your changes can be accepted, there will be an ongoing discussion with the maintainers or other contributors.

## 🌍 Exploring projects on GitHub

[Exploring projects on GitHub](https://docs.github.com/en/get-started/exploring-projects-on-github)

***

# 📚 Manage an InnerSource program by using GitHub

Suppose you're a leader at a company that made significant investments in its proprietary software. It doesn't need to be a technology company; businesses of all shapes and sizes build and maintain their own software and other IP to enjoy a competitive edge in their industry. However, you developed a great respect for the patterns used in open source, such as source-code visibility, project bug awareness, and feature request transparency. You also like the pull-request model that simplifies the integration of external contributions. You'd really like to bring those benefits to your development teams, but don't want to open source the company's valuable software. What you need is a hybrid that delivers the advantages of both approaches. What you need is InnerSource.

## 🌍 What is InnerSource?
Anyone can freely use, modify, and share open-source software. Using open-source software, anyone can view, modify, and distribute a project for any purpose with the idea that sharing code leads to better, more reliable software.

InnerSource is the practice of applying open-source patterns to projects with a limited audience. For example, a company might establish an InnerSource program that mirrors the structure of a typical open-source project, except that it's only accessible to the employees of that company. In effect, it's an open-source program behind your company's firewall.

### 🤖 Set repository visibility and permissions

You can configure GitHub repositories with three levels of visibility. Users who don't meet the visibility requirement see "not found" pages when they try to access your repository. The levels are:

* **Public repositories** are visible to everyone. Use this visibility for projects that are truly open source and offer access to people inside and outside of your organization. 

* **Internal repositories** are only visible to members of the enterprise that owns them.

* **Private repositories** are only visible to the owner and any teams or individuals they add. Use this visibility for projects that only specific users and groups should have access to.

Once you establish repository visibility, you can configure permissions on an individual or team basis. There are five permission levels:

* **Read level **is recommended for noncode contributors who want to view or discuss the project.
* **Triage level** is recommended for contributors who need to proactively manage issues and pull requests without write access.
* **Write level** is recommended for contributors who actively push to the project.
* **Maintain level** is recommended for project managers who need to manage the repository without access to sensitive or destructive actions.
* **Admin level** is recommended for people who need full access to the project, including sensitive and destructive actions like managing security or deleting a repository.

Learn more about [repository access permissions by level](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization).

[Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)

### 🤖 Manage projects on GitHub

To proactively address this issue, GitHub looks for a CONTRIBUTING.md file in the root (or /docs or /.github) of a repository. Use this file to explain the contribution policy for the project. The exact details might vary, but it's a good idea to let potential contributors know what conventions the project follows. For example, where the team is looking for pull requests, what details are requested for bug reports, and so on.

If a CONTRIBUTING.md exists, GitHub presents a link to it when users create issues or pull requests to encourage them to follow it.

<img width="1021" height="438" alt="image" src="https://github.com/user-attachments/assets/b6e38022-179c-4a52-8221-dcccb8b87f37" />

Check out some [Awesome CONTRIBUTING.md examples](https://github.com/mntnr/awesome-contributing)

Additionally, consider [adding a CODEOWNERS file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) to the repository to define individuals or teams that are responsible for reviewing code modifications.

[GitHub issue & Pull request Template](https://github.com/devspace/awesome-github-templates)

### 🤖 Define workflows
For projects that encourage external contributions, be sure to specify what workflow the project follows. The workflow should include details about where and how branches should be used for bugs and features. It should also include how pull requests should be opened, and any other details people outside the repository team should know before they push code. If you don't yet have a workflow in mind, you should consider [the GitHub flow](https://guides.github.com/introduction/flow/).

You should communicate a strategy for managing releases and deployments. These parts of the workflow affect day-to-day branching and merging, so it's important to communicate them to contributors. Learn more about how they relate to your [Git branching strategy](https://learn.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance).

***
# 📚 Secure GitHub repository

There are many aspects to building and deploying secure applications. Here are three things to consider:

* **There's a general knowledge problem**: Many developers and other staff members assume they understand security, but they don't. Cybersecurity is a constantly evolving discipline. A program of ongoing education and training is essential.

* **Code must be created correctly and securely**: We need to be sure that the code is created correctly and securely implements the required features. We also need to make sure that the features were designed with security in mind.

* **Applications must comply with rules and regulations**: We need to make sure that the code complies with required rules and regulations. We have to test for compliance while building the code and then retest periodically, even after deployment.

## 🌍 Security tab features

GitHub offers security features that help keep data secure in repositories and across organizations. To locate the security tab:

1. On GitHub.com, go to the repository's main page.
2. Under the repository name, select Security.

From the Security tab, you can add features to your GitHub workflow to help avoid vulnerabilities in your repository and codebase. These features include:

* **Security policies** that allow you to specify how to report a security vulnerability in your project by adding a SECURITY.md file to your repository.
* **Dependabot alerts** that notify you when GitHub detects that your repository is using a vulnerable dependency or malware.
* **Security advisories** that you can use to privately discuss, fix, and publish information about security vulnerabilities in your repository.
* **Code scanning** that helps you find, triage, and fix vulnerabilities and errors in your code.
* **Secret scanning** that detects tokens, credentials, and secrets committed to your repo and can block them before the push. Push protection is enabled by default on public repositories.

For more information, see [GitHub security features](https://docs.github.com/code-security/getting-started/github-security-features).

Developers looking to report or address security issues look for a SECURITY.md file in the root of a repository in order to responsibly disclose their concerns. Providing guidance in this file ultimately speeds up the resolution of these critical issues.

To learn more about SECURITY.md, see [Adding a security policy to your repository](https://docs.github.com/code-security/getting-started/adding-a-security-policy-to-your-repository).

### 🤖 GitHub Security Advisories
GitHub Security Advisories allow repository maintainers to privately discuss and fix a security vulnerability in a project. After repository maintainers collaborate on a fix, they can publish the security advisory to publicly disclose the security vulnerability to the project's community. By publishing security advisories, repository maintainers make it easier for their community to update package dependencies and research the consequences of the security vulnerabilities. GitHub stores the published advisories in the Common Vulnerabilities and Exposures (CVE) list. This list is used for automatically notifying affected repositories that use software that has a listed vulnerability. For more information, see [About repository security advisories](https://docs.github.com/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories).

One technique to help avoid this risk is to build and maintain **.gitignore** files. These files instruct client tools, such as the git command line utility, to ignore paths and patterns when aggregating files for a commit.

To learn more about .gitignore, see [Ignoring files](https://docs.github.com/get-started/git-basics/ignoring-files). Also check out the collection of starter .gitignore files offered for various platforms in the [gitignore repository](https://github.com/github/gitignore).

### 🤖 Branch protection rules
You can create a [branch protection rule](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule) to enforce certain workflows for one or more branches. For example, you can require an approving review or passing status checks for all pull requests merged into the protected branch.

You can use the workflows that protect the branch to:

* Run a build to verify the code changes can be built;
* Run a linter to check for typos and conformation to the internal coding conventions;
* Run automated tests to check for any behavior changes of the code;
* And so on.

### 🤖 Required reviewers in pull requests
You can improve repository security by requiring reviews before code is merged into important branches. Required reviewers help enforce quality, security, and accountability.

To configure required reviewers:

* Navigate to the repository on GitHub.
* Under the repository name, click Settings > Branches.
* Next to the branch you want to protect, click Add rule or edit an existing rule.
* Select Require pull request reviews before merging.
* Optionally, check:
> * Require review from Code Owners
> * Dismiss stale pull request approvals when new commits are pushed
> * Require approval from someone other than the last pusher
> * Required reviews can’t be bypassed without admin permissions. They ensure that proposed changes are reviewed by another contributor or designated code owner before being merged.

For more details, see [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

### 🤖 Add a CODEOWNERS file
By adding a [CODEOWNERS](https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#codeowners-syntax) file to your repository, you can assign individual team members or entire teams as code owners to paths in your repository. These code owners are then required for pull-request reviews on any changes to files in a path for which they're configured.

Changes to files with the js extensions need to be reviewed by the js-owner user/group:
'*.js    @js-owner'
You can create the CODEOWNERS file in either the root of the repository or in the **docs **or **.github** folder.

***

## 🌍 Automated security

Virtually every project these days takes dependencies on external packages. While these components can offer substantial benefits in productivity, they can introduce other security risks. Staying on top of these packages and their vulnerability status can be time consuming, especially given how each dependency might have its own dependencies that can become difficult to track and maintain. Fortunately, GitHub provides features that reduce this workload.

### 🤖 Repository dependency graphs
One default feature every repository includes is dependency graphs. GitHub scans common package manifests, such as package.json, requirements.txt, and others. These graphs allow project owners to recursively track all of the dependencies their project relies on.

For the list of supported dependency manifests, see [About the dependency graph](https://docs.github.com/code-security/supply-chain-security/understanding-your-software-supply-chain/about-the-dependency-graph).

### 🤖 Dependabot alerts

Even with a visual dependency graph, it can still be overwhelming to stay on top of the latest security considerations for every dependency a project has. To reduce this overhead, GitHub provides [Dependabot alerts](https://docs.github.com/code-security/dependabot/dependabot-alerts/about-dependabot-alerts) that watch your dependency graphs for you. It then cross-references target versions with versions on known vulnerability lists. When a risk is discovered, the project is alerted. Input for the analysis comes from [GitHub Security Advisories](https://docs.github.com/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories#dependabot-alerts-for-published-security-advisories).

Another advantage to code scanning is its ability to use CodeQL. CodeQL lets you query code as data, which lets you create custom queries or use queries maintained by the open-source community. Code scanning gives you the freedom to customize and maintain how the code within your repository is being scanned.

You can enable code-scanning alerts and workflows in the security tab of a GitHub repository. Learn more about [Code scanning and CodeQL](https://docs.github.com/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning).

### 🤖 Secret scanning
Another automated scanning feature within a GitHub repository is secret scanning. Similar to the previous security scanning features, secret scanning looks for known secrets or credentials committed within the repository. This scanning is done to prevent the use of fraudulent behavior and to secure the integrity of any sensitive data. By default, secret scanning occurs on public repositories and you can enable secret scanning on private repositories by repository administrators or organization owners.

When secret scanning detects a set of credentials, GitHub notifies the service provider who issued the secret. The service provider validates the credential. Then, it decides whether they should revoke the secret, issue a new secret, or reach out to you directly. The action depends on the associated risks to you or the service provider.

Learn more about [Secret scanning for public and private repositories](https://docs.github.com/code-security/secret-scanning/introduction/about-secret-scanning).

[Exercise - Secure your repository's supply chain](https://learn.microsoft.com/en-us/training/modules/maintain-secure-repository-github/3-security-strategy-essentials)

***

# ⚙️ GitHub administration

GitHub administrators work to protect their organization's code and content assets while providing each team access to the repositories they rely on to collaborate and share their work.

In this module, you'll learn about:

* GitHub administrative tasks and their purpose at each hierarchical level.
* The various ways that administrators can configure authentication so that users can access GitHub via the web browser and the git client.
* Hierarchical permission levels and what these permissions allow you to do in GitHub.

## 🌍 Repository permission levels

You can customize access to each repository by assigning specific permission levels. There are five standard repository-level permissions:

* **Read**: Recommended for non-code contributors who want to view or discuss your project. This level is good for anyone that needs to view the content within the repository but doesn't need to actually make contributions or changes.

* **Triage**: Recommended for contributors who need to proactively manage issues and pull requests without write access. This level is useful for project managers who track issues and discussions without modifying code.

* **Write**: Recommended for contributors who actively push to your project. Write is the standard permission for most developers.

* **Maintain**: Recommended for project managers who need to manage the repository without access to sensitive or destructive actions.

* **Admin**: Recommended for people who need full access to the project, including sensitive and destructive actions like managing security or deleting a repository. These people are repository owners and administrators.

## 🌍 Repository Membership Options

When granting access to a repository, there are several ways a user can become a collaborator:

<html>
<body>
<!--StartFragment-->
Membership Type | Description
-- | --
Direct Collaborator | Added explicitly to the repository with a specific role (Read, Triage, Write, Maintain, or Admin).Recommended for external contributors or small teams.
Team Membership | A user inherits repository access via their team membership.Team permissions are often set at the organization level for consistent, scalable management.
Organization Default Permissions | If the repository is part of an organization, there may be a default permission level for all organization members (e.g., None, Read).Owners can override these defaults for specific teams or users.
Outside Collaborator | A user who is not a member of the organization but has explicit access to a repository.Useful for contractors, freelancers, or open-source contributors needing limited access.

<!--EndFragment-->
</body>
</html>

## 🌍 Monitoring and Auditing Repository Access

Regularly auditing who has access to a repository ensures proper security and compliance. Here are some recommended steps and tools:

**View Access in Repository Settings:**
> * Navigate to Settings > Manage access (for the repository).
> * Review the list of users and teams, along with their permission levels.

* **Organization Audit Log (GitHub Enterprise or Organization-level):**
> * Organization owners can view changes to membership, repository access, and permissions in the Audit log.
> * Filter events by repository name or access changes for a more focused view.

* **Enterprise Audit Log (GitHub Enterprise):**
> * If you manage multiple organizations, use the Enterprise account’s audit log to track changes across all organizations and repositories.
> * This is especially valuable for compliance reporting or large-scale security reviews.

* **Automated Scripting:**
> * Use the GitHub REST API or GraphQL API to programmatically list collaborators, teams, and permissions.
> * Integrate scripts with your CI/CD pipeline or security dashboards to continuously monitor and flag anomalies.

Tip: Set up branch protection rules and required reviews to add another layer of security and accountability for all code changes.

## 🌍 Team permission levels
A team in a GitHub organization is a group of users who collaborate on shared repositories. Teams help streamline access management and communication by applying consistent permissions across multiple repositories at once. Key benefits include:

* **Centralized Access Control:** Assign repository permissions (e.g., Read, Write) to the entire team instead of managing each user individually.
* **Structured Collaboration:** Organize members by department, project, or role for more efficient collaboration.
* **Visibility & Communication:** Each team can have its own discussion board, making it easier to share updates and coordinate efforts.

[GitHub administration](https://learn.microsoft.com/en-us/training/modules/github-introduction-administration/)

***
# 📚 Authenticate and authorize user identities on GitHub

Authentication is the gateway to your enterprise's software development ecosystem. Every user's interaction with GitHub begins with identity verification. While individual accounts can rely on usernames and passwords, strong enterprise security mandates two-factor authentication (2FA) or more advanced methods like passkeys and biometric login. Balancing usability with security is key—especially in a fast-paced development environment.

## 🌍 Modern Authentication in GitHub Enterprise

### 🤖 Passkeys and WebAuthn

* Passkeys are a passwordless login method, tied to a physical device, and resistant to phishing.
* WebAuthn supports biometric factors and hardware tokens like YubiKey.
* These methods significantly reduce credential-based attacks and improve login UX.

### 🤖 GitHub Mobile for 2FA
Users can authenticate with GitHub Mobile, which supports push notifications for quick, secure approval—enhancing 2FA without disrupting workflows.

### 🤖 OAuth and GitHub Apps
* OAuth Apps use GitHub's OAuth 2.0 flow to authenticate users and grant scoped access to external applications.
* GitHub Apps authenticate as individual installations with fine-grained permissions and are ideal for CI/CD and automation pipelines.

### 🤖 Enterprise Managed Users (EMU)

In GitHub Enterprise Cloud, EMUs ensure that authentication happens strictly through your Identity Provider (IdP). This model:

* Restricts access to enterprise-managed accounts only.
* Enforces centralized control over identity, credentials, and session policies.

### 🤖 Organization Management with SAML SSO

One foundational capability for enterprise-grade authentication is SAML Single Sign-On (SSO). SAML links your IdP with GitHub, enabling users to sign in across services using one set of credentials. GitHub uses the IdP to verify user identity before granting access to organization or enterprise resources.

When users log into GitHub, they can see the enterprises they belong to—but access to repository data requires SAML reauthentication via the IdP.

As an Enterprise Admin, your responsibilities include:
* Authorizing access based on role and need-to-know.
* Monitoring and auditing user activity.
* Scoping permissions and minimizing surface area for attacks.

[User identity and access management](https://learn.microsoft.com/en-us/training/modules/authenticate-authorize-user-identities-github/2-user-identity-access-management)

GitHub Enterprise supports two recommended methods for secure user authentication:

* SAML Single Sign-On(SSO)
* Two-Factor Authentication(2FA)

### 🤖 SAML SSO Authentication
SAML(Security Assertion Markup Language) SSO integrates GitHub with your organization’s identity provider (IdP), allowing centralized access control, and improved compliance. When enabled, GitHub redirects users to the IdP for authentication before granting access to organization resources.

**Organization-Level SAML SSO**
* **Setup**: In your org settings under Security, input your IdP’s SAML SSO URL and public certificate. Test and save the configuration.
* **Enforcement**: Select Require SAML SSO authentication to remove noncompliant members automatically.
* **Use Case**: Ideal for phased rollouts or testing with limited impact.

**Enterprise-Level SAML SSO**
* **Setup**: In your enterprise account settings, enable SAML SSO similarly to org-level.
* **Enforcement**: Apply SSO across all organizations in your enterprise.
* **Benefits**: Ensures unified policies and reduces risk from fragmented configurations.
* **Note**: GitHub does not immediately remove noncompliant enterprise members. They are prompted to authenticate upon access.

### 🤖 Auditing 2FA Compliance
To review who has enabled 2FA:

1. Go to Your organizations → select org → People tab.
2. Select the 2FA filter.

From here, you can identify noncompliant users and follow up outside of GitHub, typically via email

## 🌍 User authorization

After a user successfully authenticates through your identity provider (IdP) by using SAML single sign-on (SSO), the next critical step is authorization—granting tools like personal access tokens (PATs), SSH keys, or OAuth apps with the ability to access organization resources.

**Automating User Authorization with SAML SSO and SCIM**
Security assertion markup language (SAML) SSO enables enterprise and organization owners to control access to GitHub resources like repositories, issues, and pull requests. Integrating SCIM (System for Cross-domain Identity Management) enhances access control by automating user provisioning and deprovisioning.

### 🤖 Managing SSH Keys and PATs with SAML SSO
SAML SSO and SCIM work together to reflect identity changes in GitHub. To support this cohesion:

* NameID and userName must match between the SAML IdP and SCIM client.
* Group changes in your IdP trigger SCIM updates in GitHub.

Users accessing APIs or Git must use an authorized PAT or SSH key. These methods are auditable and securely tied to SAML SSO.

**For Supported Providers**
* Sign in to your IdP admin console.
* Enable SCIM provisioning.
* Provide GitHub’s SCIM base URL and bearer token.
* Screenshot of SCIM configuration steps in IdP's administrative console.

<img width="878" height="435" alt="image" src="https://github.com/user-attachments/assets/d580bd3c-c0b2-4412-92b6-ef4d4caca125" />

**For Custom IdPs**
1. Use GitHub's SCIM REST API.
2. Authenticate with a PAT.
3. Test the integration with sample requests.

* **Key Benefits of SCIM Integration**
* **Provisioning**: Automatically create accounts.
* **Updates**: Synchronize roles and departments.
* **Deprovisioning**: Remove access promptly upon user exit.

[User Authorization](https://learn.microsoft.com/en-us/training/modules/authenticate-authorize-user-identities-github/4-authorization)

## 🌍 Team synchronization

If your company uses Microsoft Entra ID or Okta as your identity provider (IdP), you can manage GitHub team membership through team synchronization. When enabled, team sync automatically reflects changes in IdP groups on GitHub—reducing the need for manual updates or custom scripts. This centralized approach simplifies onboarding, permissions management, and access revocation.

**Team Synchronization Use Cases**
Team sync is ideal for enterprises looking to streamline membership management within GitHub organizations. Admins can map GitHub teams to IdP groups and manage memberships automatically. This is useful for:

* Onboarding new employees
* Adjusting access as users move between teams
* Removing users who leave the organization

⚠️ To use team sync, your IdP admin must enable SAML SSO and SCIM.

## 🌍 Enable team synchronization
1. Enable Security Assertion Markup Language(SAML) Single Sign-On(SSO) and SCIM in your IdP.
2. Map GitHub teams to IdP groups via GitHub UI or API.
3. Changes in group membership sync automatically to GitHub.

Supported IdPs:

* **Microsoft Entra ID**: Requires permissions for profile reading and directory access.
* **Okta**: Requires SAML SSO, SCIM, tenant URL, and Single Sign-on for Web Systems(SSWS) token with read-only admin access.

### 🤖 Disable team synchronization

To disable:

1. Navigate to Settings > Organization security
2. Click Disable team synchronization

### 🤖 Usage Limits
When using team synchronization, observe these limits:

* Max members per team: 5,000
* Max members per organization: 10,000
* Max teams per organization: 1,500

Exceeding these may result in performance issues or sync failures.

***

# 📚 Manage repository changes by using pull request on GitHub

## 🌍 What are pull requests

We begin by:
* Reviewing branches and their importance to pull requests.
* Defining what a pull request is.
* Learning how to create a pull request, review pull request statuses, and merge a pull request.

### 🤖 Branches
First, let’s define what branches are, why they’re important to developers, and how they’re related to pull requests.

Branches are isolated workspaces where you can develop your work without affecting others in the repository. They allow you to develop features, fix bugs, and safely experiment with new ideas in a contained area of your repository.

Developers working on independent branches is a common concept in modern software development. By having their own branch, a developer can make any changes, called commits, without worrying about how their commits affect other developers working on their own branches.

### 🤖 Merging branches
Although having each developer work on a separate branch is great for individual productivity, it opens a new challenge. At some point, each developer's branch needs to be merged into a common branch, like main. As projects scale, there can be many merges that need to happen, and it becomes increasingly important to track and review each merge. Needing to keep track of multiple changes to a project is where pull requests come in.

### 🤖 What is a pull request?
A pull request is a way to document branch changes and communicate that the changes from the developer’s branch are ready to be merged into the base (main) branch. Pull requests enable stakeholders to review and discuss the proposed changes to ensure that the code quality in the base branch is kept as high as possible.

A pull request compares changes between two branches:

* The compare branch is the developer’s own branch, which contains the specific changes they made.
* The base branch, also referred to as the main branch, is the branch that the changes need to be merged into.

When starting a pull request, GitHub automatically shows the branch comparison view.

### 🤖 Create a pull request

Now let’s review how to create a pull request!

1. On GitHub.com, navigate to the main page of the repository.
2. In the Branch menu, select the branch that contains your commits.
3. Above the list of files, in the yellow banner, select the Compare & pull request button to create a pull request for the associated branch.
4. In the base branch dropdown menu, select the branch you'd like to merge your changes into. Then select the compare **branch dropdown menu** to select the branch you made your changes in.
5. Enter a title and description for your pull request.
6. To create a pull request that’s ready for review, select the Create Pull Request button. To **create a draft pull request**, select the dropdown and select **Create Draft Pull Request**, then select Draft Pull Request.

### 🤖 Pull request statuses
Now let’s review the different statuses of a pull request.

* **Draft pull request - When you create a pull request, you can choose to either create a pull request that’s ready for review or a draft pull request. A pull request with a draft status can’t be merged, and code owners aren’t automatically requested to review draft pull requests.

* **Open pull request** - An open status means the pull request is active and not yet merged to the base branch. You can still make commits and discuss and review potential changes with collaborators.

* **Closed pull request** - You can choose to close a pull request without merging it into the base/main branch. This option is useful if the changes proposed in the branch are no longer needed, or if another solution is proposed in another branch.

* **Merged pull request** - The merged pull request status means that the updates and commits from the compare branch were combined with the base branch. Anyone with push access to the repository can complete the merge.

### 🤖 Merge a pull request
1. Under your repository name, select Pull requests.
2. In the Pull requests list, select the pull request you'd like to merge.
3. Scroll down to the bottom of the pull request. Depending on the merge options enabled for your repository, you can:

> * Merge all of the commits into the base branch by selecting the Merge pull request button. If the Merge pull request option isn’t shown, select the merge dropdown menu, choose the Create a merge commit option, and then select the Create a merge commit button

> * **Squash **and merge allows you to take all of your commits and combine them into one. This option helps keep your repository history more readable and organized. Select the Squash and merge option, and then select the Squash and merge button.

> * The **Rebase and merge **option allows you to make commits without a merge commit. This maintains a linear project history. Select the merge dropdown menu, then choose the Rebase and merge option, and then select the Rebase and merge button.

4. If prompted, enter a commit message, or accept the default message.

5. If you have more than one email address associated with your account on GitHub.com, select the email address dropdown menu and select the email address to use as the Git author email address. Only verified email addresses appear in this dropdown menu. If you enabled email address privacy, a no-reply GitHub email is used as the default commit author email address.

6. Select Confirm merge, Confirm squash and merge, or Confirm rebase and merge.

7. Optionally, you can delete the compare branch to keep the list of branches in your repository tidy.

### 🤖 Advanced pull request options
In addition to creating and merging pull requests, there are a few advanced options that help teams maintain high-quality code.

**Requesting reviewers**
You can request specific collaborators to review your pull request. Only collaborators with write access to the repository can be selected as reviewers. This helps make sure your changes are reviewed by the right people before merging.

1. When creating or viewing a pull request, find the Reviewers section in the right-hand sidebar.
2. Search for and select the GitHub usernames of collaborators who have write access to the repository.
3. The selected reviewers will receive a notification to review your pull request.

**Required reviews and branch protection rules**
Some repositories use branch protection rules that require pull requests to meet certain conditions before they can be merged. Common requirements include:

* At least one approving review from another collaborator.
* Passing all required status checks, such as continuous integration (CI) workflows.

If a pull request doesn't meet these requirements, the merge button will be disabled until all conditions are satisfied.
You can see the required rules for a repository at the bottom of the pull request page, under the Merge section.
These rules are typically configured by repository administrators in the branch protection settings.

**Status checks and continuous integration (CI)**
If your repository uses GitHub Actions or another CI system, pull requests may automatically run status checks when changes are made. Examples include:

* Running unit tests
* Checking code formatting
* Verifying security scans

Pull requests usually must pass all required status checks before they can be merged into the base branch. Failed checks are shown directly on the pull request page.

**Saving Repositories with Stars**
When you find a repository you'd like to easily revisit later, you can star it on GitHub. Starring a repository saves it to your personal list of favorites and shows your appreciation to the repository maintainers.

To star a repository:

* Navigate to the repository page on GitHub.com.
* In the top-right corner, select the ⭐ Star button.

You can view all repositories you've starred by selecting your profile picture, then Your stars.

***
# 📚 Search and Organize Repository

## 🌍 Create a milestone
1. Navigate to the Issues tab of your repository.
2. Select Milestones from the top menu.
3. Click New milestone.
4. Enter a title, description, and optionally a due date.
5. Click Create milestone.

## 🌍 Assign a milestone to an issue or pull request
1. Open any issue or PR.
2. In the right sidebar, select Milestone.
3. Choose from the list of available milestones.

You can also add milestones as a column to your GitHub Projects layout or display a milestone as a card on a GitHub Projects board. This helps visualize and manage your team’s progress directly from your project planning board.

You can filter by milestone in GitHub Projects or with advanced search queries like:

```
is:open is:pr milestone:"Release v1.0"

```
### 🤖 What is git blame?
Despite its ominous name, git blame is a command that displays the commit history for a file. It makes it easy for you to see who made what changes and when. This makes it much easier to track down other people who have worked on a file in order to seek out their input or participation.

### 🤖 Saved replies
Saved replies let you quickly respond to issues and pull requests with prewritten messages. They’re especially helpful for project maintainers who often give the same feedback or instructions.

**Create or edit a saved reply**
1. Click your profile photo in the top right corner and select Settings.
2. In the left sidebar, click Saved replies.
3. Select New saved reply.
4. Enter a title and your message.
5. Click Save reply.

To edit or delete a saved reply, return to the Saved replies settings and use the options beside each one.

**Using a saved reply**
When writing a comment on an issue or pull request, you can insert a saved reply:

1. Click the comment box.
2. Select the Insert a saved reply icon (speech bubble with lines).
3. Choose a saved reply from the list.
4. Modify the text if needed, then click Comment.

Saved replies save time and help ensure consistency when responding across your project.

### 🤖 Adding assignees
You can assign one or more people to an issue or pull request to show who’s responsible for working on it.

**Add an assignee**
1. Open the issue or pull request.
2. In the right sidebar, click Assignees.
3. Select one or more users from the dropdown.

You can also assign people directly from the list view using the checkboxes beside each issue and selecting Assign from the top bar.


