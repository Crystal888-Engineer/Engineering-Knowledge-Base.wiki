# Welcome to the Engineering-Knowledge-Base wiki!

## How to add a file to your repository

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

## Forking and cloning Gists

[Creating Gists](https://docs.github.com/en/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists)

You can fork a gist to create a copy of someone else's gist in your account.

* Navigate to the gist you want to fork.
* Select Fork at the top-right of the gist page.

``git clone https://gist.github.com/your-gist-id.git``

***
## Creating, editing, and deleting wiki pages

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

## The GitHub flow

<img width="2100" height="671" alt="image" src="https://github.com/user-attachments/assets/2f906808-08dc-41c0-80d5-fab312e42826" />

The GitHub flow is a simple workflow that helps you safely make and share changes. It’s great for trying out ideas and collaborating with your team using branches, pull requests, and merges.

Have a look under _Github Exercise_.

***
## Git flow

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
## Issues

GitHub Issues are used to track ideas, feedback, tasks, or bugs for work on GitHub. Issues can be created in various ways, so you can choose the most convenient method for your workflow.

This walkthrough covers how to create an issue from a repository. Issues can also be created from:

An item in a task list.
* A note in a project.
* A comment in an issue or pull request.
* A specific line of code.
* A URL query.

Have a look under _Github Exercise_ for step-by-step instructions.

***
## Discussions

Discussions are designed for conversations that aren’t necessarily tied to code—such as Q&A, ideas, or general feedback. They support open, ongoing communication within a shared forum and can be public or private, depending on the repository's visibility.

Have a look under _Github Exercise_ for step-by-step instructions.

***
## What are GitHub Pages?

Now let’s take a look at GitHub Pages. You can use GitHub Pages to publicize and host a website about yourself, your organization, or your project directly from a repository on GitHub.com.

GitHub Pages is a static site-hosting service that takes HTML, CSS, and JavaScript files straight from a repository on GitHub. Optionally, you can run the files through a build process and publish a website. You can specify a source branch and folder (e.g., /docs) for your Pages site, and GitHub will host the content publicly.

***




