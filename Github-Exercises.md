## ⚙️ The GitHub flow

<img width="2100" height="671" alt="image" src="https://github.com/user-attachments/assets/0764f255-0370-499e-8e6d-7c7ead028cac" />

The GitHub flow is a simple workflow that helps you safely make and share changes. It’s great for trying out ideas and collaborating with your team using branches, pull requests, and merges.

Now that we know the basics of GitHub we can walk through the GitHub flow and its components.

1. Start by creating a branch so your changes, features, or fixes don’t affect the main branch.

2. Next, make your updates in the branch. If your workflow supports it, you can deploy changes from this branch to test them before merging.

3. Now, open a pull request to invite feedback and begin a review.

4. Then, review the comments and make any necessary updates based on your team’s feedback.

5. Finally, once you’re confident in your changes, get approval and merge the pull request into the main branch.

6. After that, delete the branch to keep your repository clean and avoid using outdated branches.

***

## ⚙️ Git flow

While GitHub Flow is a lightweight workflow designed for continuous delivery, Git flow is a more structured branching model often used in release-driven environments. Git flow has been around longer than GitHub Flow, and you may still see the term master used instead of main as the default branch.

<img width="1150" height="1524" alt="image" src="https://github.com/user-attachments/assets/d26993e8-12ee-4789-b590-c854200e6b12" />

### How the Git flow Process Works

1. Developers create feature branches from develop to build new functionality.
2. When it's time for a release, a release branch is created from develop. This isolates release preparation work so development can continue uninterrupted.
3. Bug fixes can be added to the release branch, but major features should wait for a future release.
4. Once ready, the release branch is merged into master and tagged with a version number. GitHub can use these tags to help you generate release notes.
5. The same release branch should be merged back into develop to keep it in sync.
6. If a critical production bug arises, a hotfix branch is created from master. Once fixed, it’s merged into both master and develop.

***

## ⚙️ Issues

GitHub Issues are used to track ideas, feedback, tasks, or bugs for work on GitHub. Issues can be created in various ways, so you can choose the most convenient method for your workflow.

This walkthrough covers how to create an issue from a repository. Issues can also be created from:

* An item in a task list.
* A note in a project.
* A comment in an issue or pull request.
* A specific line of code.
* A URL query.

### Creating an issue from a repository

On GitHub.com, navigate to the main page of the repository.
1. Under your repository name, select Issues.
2. If your repository uses issue templates, you should get a list of issues types, select the one you'd like to use.
3. If the type of issue you'd like to open isn't included in the available options, select Blank issue. 

> If not using templates, skip to Step 5.

> If your repository uses issue forms, you'll see a structured form to fill out instead of a blank issue template. Issue forms allow maintainers to collect specific information in a standardized format.

4. In the Add a title field, enter a title for your issue.

5. In the Add a description field, type a description of your issue.

6. If you're a project maintainer, you can assign the issue to someone, add it to a project board, associate it with a milestone, or apply a label.

7. When you're finished, select Submit new issue

Use labels, mentions, and reactions to manage collaboration effectively and increase issue visibility. Issue templates help maintain consistent structure and expectations for contributors.

***

## ⚙️ Discussions

Discussions are designed for conversations that aren’t necessarily tied to code—such as Q&A, ideas, or general feedback. They support open, ongoing communication within a shared forum and can be public or private, depending on the repository's visibility.

Repository owners and those with Write access can enable GitHub Discussions for a community on their public and private repositories. The visibility of a discussion inherits visibility from the repository they’re created in.

When you first enable GitHub Discussions, you're prompted to configure a welcome post.

1. On GitHub.com, navigate to the main page of the repository.
2. Under your repository name, select Settings.
3. Scroll down to the Features section and under Discussions, select Setup discussions.
4. Under Start a new discussion, edit the template to match your community's tone and resources.
5. Select Start discussion.

_You're now ready to create a new discussion._

### Create a new discussion

Any authenticated user who can view the repository can create a discussion in that repository. For organization-level discussions, any user who can view the source repository can also create a discussion.

1. On GitHub.com, navigate to the main page of the repository or organization where you want to start a discussion.

2. Under your repository or organization name, select Discussions.

3. On the right side of the page, select New discussion.

4. Select a discussion category by choosing Get started. All discussions must be placed in a category. Repository maintainers define these categories.

Each discussion category includes a unique name, emoji, and description to clarify its purpose. Categories help maintainers organize how conversations are filed. They're customizable to help distinguish categories that are Q&A or more open-ended conversations. The following table shows the default categories for discussions and their purpose.

***

## ⚙️ Reference a discussion in an issue

If a discussion leads to work that needs to be tracked, you can convert the discussion into an issue.

1. Navigate to the discussion you want to convert.
2. Select the ... (three dots) menu at the top-right of the discussion.
3. Select Reference in new issue.
4. Confirm the new issue title and body.
5. This keeps track of actionable work that originates from community conversations.

## ⚙️ Pinning a discussion

You can pin important discussions to the top of the Discussions page for better visibility.

1. Navigate to the discussion you want to pin.
2. Select the ... (three dots) menu at the top-right of the discussion.
3. Select Pin discussion.

Pinned discussions are helpful for highlighting announcements, important questions, or ongoing topics the community should notice

***

## ⚙️ Find license usage for a specific organization

### Method 1: Using the GitHub Enterprise Cloud (GHEC) Admin Console

1. Navigate to GitHub Enterprise Cloud Admin Panel.
2. Go to Settings > Billing & plans.
3. Locate the License usage section.
4. Review details such as:
> * Total seats assigned
> * Active seats in use
> * Pending invitations
> * Available licenses (only shown for prepaid accounts)

Command-line alternative (GraphQL API)

`
{
  organization(login: "org-name") {
    billingInfo {
      totalSeats
      seatsUsed
      seatsAvailable
    }
  }
}

`
### Method 2: Find license usage across multiple organizations

Using the Enterprise Account Billing Page

1. Navigate to GitHub Enterprise Cloud > Enterprise settings.
2. Go to Billing > License Usage.
3. Review license usage for each organization under the enterprise account.

GraphQL API query for all organizations

`
{
  enterprise(slug: "enterprise-name") {
    organizations(first: 50) {
      nodes {
        name
        billingInfo {
          totalSeats
          seatsUsed
          seatsAvailable
        }
      }
    }
  }
}
`
### Method 3: Find license usage for enterprise accounts

Using the GitHub Enterprise Server (GHES) dashboard

1. Log in to the GitHub Enterprise Server Admin Console.
2. Go to Settings > License Usage.
3. Review:

> * Total allocated licenses
> * Active users
> * Available seats
> * Historical license usage trends

REST API alternative

`
curl -H "Authorization: token YOUR-TOKEN" \
"https://api.github.com/enterprises/YOUR-ENTERPRISE/license"
`

### Method 4: Find license usage across multiple GitHub instances

Using the GitHub Enterprise Metrics API

1. Access GitHub Enterprise Server admin settings.
2. Use the Metrics API:

`
curl -H "Authorization: token YOUR-TOKEN" \
"https://api.github.com/enterprise/settings/licenses"
`
3. Review:

> * Total enterprise-wide licenses
> * Usage per GitHub instance
> * Available capacity per region

### Best practices for license usage management
* **Automate monitoring **– Use GraphQL or REST API queries to track usage trends.
* **Reclaim unused seats** – Identify inactive users and free up unused licenses.
* **Enable usage-based billing** – Align billing with actual consumption.
* **Audit regularly **– Conduct monthly or quarterly reviews to control costs.

***

## ⚙️ License Usage Stats in Machine and Peripheral Devices

### 🤖 Method 1: GitHub Enterprise Admin Console

1. Navigate to Enterprise Settings.
2. Select Billing & License Management.
3. Look for a Machine Accounts section (if available).
4. Identify:
> * Number of active machine accounts.
> * License consumption per machine account.
> * Last active date.

### 🤖 Method 2: GraphQL API Query for Machine Accounts

To retrieve machine account usage statistics, use the GraphQL API:

`
{
  enterprise(slug: "enterprise-name") {
    organizations(first: 50) {
      nodes {
        name
        machineAccounts {
          totalCount
          nodes {
            login
            createdAt
            lastActiveAt
          }
        }
      }
    }
  }
}

`
Why Track These?
* To identify inactive machine accounts.
* To track when each machine account was last active.
* To help reduce unnecessary license allocation.

### 🤖 Method 1: GitHub Actions & Runners Usage Metrics for Peripheral Services

1. Go to Enterprise Settings** → Actions.
2. View:
> * Total GitHub-hosted runner minutes used.
> * Self-hosted runner usage.
> * Billing for extra runner minutes.

### 🤖 Method 2: REST API for Self-Hosted Runners

To track self-hosted runners and their license usage:

`
curl -H "Authorization: token YOUR-TOKEN" \
"https://api.github.com/enterprises/YOUR-ENTERPRISE/actions/runners"
`
Key Insights:
* Identifies how many runners are consuming licenses.
* Tracks idle runners that may be wasting resources.
* Helps optimize billing for GitHub-hosted runner minute

### 🤖 Method 3: Peripheral Services API Usage Tracking

Monitor API-based integrations using:

`
curl -H "Authorization: token YOUR-TOKEN" \
"https://api.github.com/enterprises/YOUR-ENTERPRISE/audit-log"
`
This helps you:
* Detect Inactive Services: Find services no longer in use.
* Audit Third-Party Tools: Ensure external tools are necessary and properly configured.
* Reduce Costs: Disable services that are not providing value."

***

## ⚙️ Metered Usage Reports

### 🤖 GitHub Actions Minutes
GitHub Actions is a CI/CD automation tool where workflows run on virtual machines. The minutes consumed in these workflows are metered based on repository type, runner type, and usage.

**Tracking Consumption**
* Navigate to **Settings → Billing **in your GitHub organization or account.
* Under the **GitHub Actions** section, you can see the number of minutes used.
* Usage is broken down by repository, runner type (Linux, macOS, Windows), and remaining quota.

### 🤖 Storage for GitHub Packages

**Tracking Consumption**
* Navigate to **Settings → Billing → GitHub Packages** to view storage usage.
* Breakdown includes **storage (GB)** and **data transfer (GB)** used per repository.

### 🤖 GitHub Enterprise (GHE) Licenses

**Tracking Consumption**
* Go to Enterprise Settings → Billing to view license usage reports.
* Monitor active users vs. allocated licenses.

### 🤖 GitHub Advanced Security (GHAS) Licenses

**Tracking Consumption**
* To view GitHub Advanced Security (GHAS) usage, on GitHub.com, select Enterprises from the side navigation, select your enterprise from the list, then navigate to Billing → Advanced Security.

* An active committer is anyone who has pushed at least one commit to a repository with GitHub Advanced Security (GHAS) enabled within the last 90 days, regardless of when the commit was originally authored.

* GHAS billing is based on the number of unique active committers per billing period.

### 🤖 GitHub Copilot

**Tracking Consumption**
* Admins can track Copilot usage under Billing → Copilot in organization settings.
* The report shows active users and monthly billing estimates.

### 🤖 Large File Storage (LFS)

**Tracking Consumption**
* View LFS usage in Billing → LFS Usage.
* Report includes storage (GB) and bandwidth usage (GB).

***

## ⚙️ GitHub Code Scanning

### 🤖 Enable CodeQL in your repository with the Default Setup

If you have write permissions to a repository, you can set up or configure code scanning for that repository.

Follow these steps to set up code scanning using the CodeQL GitHub Actions workflow:

1. On GitHub.com, navigate to the repository's main page.

2. Under your repository name, select Security.

3. Select Set up code scanning. If this option isn't available, ask an organization owner or repository administrator to enable GitHub Advanced Security.

4. In the Set up drop-down, select Default.

5. Review the default options. If needed, select the Edit button in the bottom left corner of the new window to customize how CodeQL runs.

6. The on:pull_request and on:push triggers are the default for code scanning are each useful for different purposes. You'll learn more about these triggers in the Configure Code Scanning unit.

7. Select Enable CodeQL once you're ready to turn on code scanning.

In the default CodeQL analysis workflow, code scanning is configured to analyze your code each time you either push a change to any protected branches or raise a pull request against the default branch. Once the push is made, code scanning runs automatically.

### 🤖 Switching from default to advanced code scanning setup

If you already have a repository set up to use code scanning using the default setup method, you can switch to using the Advanced setup in the settings. Navigate to the Code scanning section under Settings > Advanced Security, and then select the three dots overflow icon (...). In the drop-down, select Switch to advanced. Then, follow the prompts to disable CodeQL, and re-enable it with the advanced setup's generated workflow file.

### 🤖 Edit code-scanning workflow

GitHub saves workflow files in the ._github/workflows_ directory of your repository. You can find a workflow you have added by searching for its file name. For example, by default, the workflow file for CodeQL code scanning is called codeql-analysis.yml.

Follow these steps to edit a workflow file:

1. To open the workflow editor, select the Edit icon in the upper-right corner of the file view.
2. Make your edits.
3. After you have edited the file, select Commit changes and complete the Commit changes form. You can choose to commit directly to the current branch, or create a new branch and start a pull request.

Review the following sections for some common code scanning configuration options.

### 🤖 Define the severities causing pull request check failure

By default, only alerts with the severity level of Error or security severity level of Critical or High cause a pull-request check failure.

These failures do not block code scanning from running, but they can block merging depending on repository rules.You can view pull request failure details in the Code scanning alerts tab under Security.

You can configure which severity levels cause pull request check failures in repository settings, or through repository rulesets using the Require code scanning results rule. Both mechanisms work, but rulesets are the modern and preferred configuration method.

1. On GitHub.com, navigate to the repository main page. Under your repository name, select Settings.

2. In the left sidebar, select Advanced Security.

3. In the Code scanning section under Protection rules, use the drop-down menu to select the severity level you would like to trigger a pull request check failure.

***
## ⚙️ Interact with Copilot

### 🤖 Inline suggestions
Inline suggestions are the most immediate form of assistance in Copilot. As you type, Copilot analyzes your code and context to offer real-time code completions. This feature predicts what you might want to write next and displays suggestions in a subtle, unobtrusive way.

The suggestions that Copilot offers appear as grayed-out text ahead of your cursor.

To accept a suggestion, select the Tab key or the > (right arrow) key.
To reject a suggestion, keep typing or select the Esc key.
Inline suggestions are especially useful when you're working on repetitive tasks or you need quick boilerplate code.

Here's an example:

def calculate_average(numbers):
    # Start typing here and watch Copilot suggest the function body

### 🤖 Command palette

The command palette provides quick access to the various functions in Copilot, so you can perform complex tasks with only a few keystrokes.

1. Open the command palette in Visual Studio Code by selecting Ctrl+Shift+P (Windows or Linux) or Cmd+Shift+P (Mac).
2. Enter Copilot to see available commands.
3. Select actions like Explain This or Generate Unit Tests to get assistance.

### 🤖 Copilot chat
Copilot chat is an interactive feature that enables you to communicate with Copilot by using natural language. You can ask questions or request code snippets, and Copilot provides responses based on your input.

1. Open the Copilot chat panel in your IDE.
2. Enter questions or requests in natural language, and then evaluate the Copilot response.

For example, you might enter: "How do I implement a binary search in Python?" Copilot chat is ideal for exploring new coding concepts or getting help with unfamiliar syntax.

Copilot might respond with:

def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

### 🤖 Inline chat

Inline chat enables context-specific conversations with Copilot directly within your code editor. You can use this feature to request code modifications or explanations without switching contexts.

1. Place your cursor where you want assistance.
2. Use the keyboard shortcut Ctrl+I (Windows or Linux) or Cmd+I (Mac) to open inline chat.
3. Ask questions or request changes specific to that code location.

Inline chat helps you focus on a specific section of your code and receive targeted advice. Additionally, you can utilize slash commands for more efficient interaction.

Slash commands are shortcuts that allow you to quickly perform actions in Copilot. These commands provide a convenient way to interact with Copilot without needing to navigate through menus.

Here are some common slash commands and their usage:

* **/explain** - Provides an explanation of the selected code.
* **/suggest** - Offers code suggestions based on the current context.
* **/tests** - Generates unit tests for the selected function or class.
* **/comment** - Converts comments into code snippets.

To use a slash command, just type the command in your editor and press Enter. For example:

Select the function, use the shortcut to open the inline chat, and type: 
/explain def calculate_average(numbers):

### 🤖 Comments to code
Copilot uses natural language processing to convert comments into code. You can describe the functionality that you want in a comment. When you select the Enter key, Copilot generates code based on your description.

Here's an example:

Function to reverse a string
def reverse_string(s):
    # Copilot suggests the function body here

Function to reverse a string
def reverse_string(s):
    return s[::-1]

### 🤖 Explanations
Understanding existing code is crucial, especially in large projects. You can use the Explain This feature to get explanations for code snippets.

1. Select a block of code.
2. Right-click the code block, and then select Copilot: Explain This on the shortcut menu.
3. Read the explanation that Copilot provides for the selected code.

This feature is useful for learning purposes and when you're reviewing code that someone else wrote.

### 🤖 Automated test generation
Unit tests are essential for ensuring code quality and reliability. Copilot can save you time and effort by generating unit tests for your functions or classes.

1. Select a function or class.
2. Use the command palette to select Copilot: Generate Unit Tests.
3. Review the test cases that Copilot suggests for your code.

Here's an example:

def add(a, b):
    return a + b

Copilot might generate a test like this:
def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    assert add(0, 0) == 0

Automated test generation helps you maintain code integrity and catch bugs early in the development process.

[Copilot](https://learn.microsoft.com/en-us/training/modules/introduction-to-github-copilot/3-interacting-with-copilot)

## ⚙️ Sign up for GitHub Copilot

Before you can start using GitHub Copilot, you need to sign in with a GitHub account that has access to GitHub Copilot.

To get started, select your _**GitHub profile photo**_, and then select _**Settings**_. _**Copilot **_is on the left menu under _Code, planning, and automation._

After you sign up, you need to install an extension for your preferred environment. 
GitHub Copilot supports GitHub.com (which doesn't need an extension), VS Code, Visual Studio, JetBrains IDEs, and Neovim as an unobtrusive extension.

### 🤖 Configure GitHub Copilot in VS Code

Add the VS Code extension for GitHub Copilot

1. In Visual Studio Marketplace, go to the [GitHub Copilot extension page](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) and select Install.
2. A popup dialog asks you to open VS Code. Select Open.
3. In VS Code, on the Extension: GitHub Copilot tab, select Install.
4. If you didn't previously authorize VS Code in your GitHub account, you're prompted to sign in to GitHub in VS Code. Select Sign in to GitHub.

GitHub Copilot can autocomplete code as you type when you use VS Code. After installation, you can enable or disable GitHub Copilot, and you can configure advanced settings within VS Code.

### 🤖 Enable or disable GitHub Copilot in VS Code

1. On the bottom pane of the VS Code window, select the status icon, and then select _Enable _or _Disable_.
2. When GitHub Copilot is enabled, the background color matches the color of the status bar.
3. When you're disabling GitHub Copilot, VS Code asks whether you want to disable completions globally or for the language of the file that you're currently editing.

* To disable GitHub Copilot completions globally, select Disable completions.
* To disable GitHub Copilot completions for a specified language, select Disable completions for LANGUAGE.

### 🤖 Enable or disable inline suggestions in VS Code

1. On the File menu, select Preferences > Settings.
2. On the left-side pane of the Settings tab, select Extensions, and then select GitHub Copilot.
3. Under Editor: Enable Auto Completions, select or clear the checkbox to enable or disable inline suggestions.

[Set up, configure, and troubleshoot GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/introduction-to-github-copilot/4-setup-configure-troubleshoot)

# ⚙️ First Github Contribution Exercises

[Github Contrubtion Exercises](https://github.com/firstcontributions/first-contributions)

***
# ⚙️ InnerSource fundamentals

[Exercise - InnerSource fundamentals](https://learn.microsoft.com/en-us/training/modules/manage-innersource-program-github/3-innersource-fundamentals)

[GitHub's InnerSource Guide](https://githubtraining.github.io/innersource-theory/#/measuring_success)

***

# ⚙️ Github Security

[Exercise - Secure your repository's supply chain](https://learn.microsoft.com/en-us/training/modules/maintain-secure-repository-github/3-security-strategy-essentials)

***
[Manage repository changes by using pull requests on GitHub](https://learn.microsoft.com/en-us/training/modules/manage-changes-pull-requests-github/2-what-are-pull-requests)

***
[Pull Request Exercises](https://github.com/skills/review-pull-requests)

***

[Connect the Dots](https://github.com/skills/connect-the-dots)

***
[Exercise - Set up GitHub Copilot to work with Visual Studio Code](https://learn.microsoft.com/en-us/training/modules/introduction-copilot-python/3-exercise-setup)

***
[Exercise - Update a Python web API with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/introduction-copilot-python/5-exercise-python-web-api)



