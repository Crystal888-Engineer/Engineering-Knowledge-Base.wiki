## The GitHub flow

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

## Git flow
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