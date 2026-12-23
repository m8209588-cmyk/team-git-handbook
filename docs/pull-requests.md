# GitHub Pull Requests

## 1. Introduction

A Pull Request (PR) is a feature of GitHub that allows developers to propose changes made in one branch and request that they be merged into another branch. It is an important part of collaborative software development because it allows team members to review changes before they become part of the main project.

## 2. Purpose of Pull Requests

Pull Requests help developers collaborate without directly modifying the main branch. They provide a space where team members can discuss proposed changes, identify mistakes, suggest improvements, and review code. This helps maintain the quality and reliability of a project.

## 3. Creating a Pull Request

After completing work on a feature branch, a developer pushes the branch to the remote GitHub repository. They can then open GitHub, select the Pull Requests section, and create a new Pull Request. The developer selects the feature branch as the source and the main branch as the destination.

## 4. Reviewing Pull Requests

Team members review the proposed changes by examining the files and additions. They can leave comments, ask questions, and suggest improvements. The author should respond to feedback and make any necessary corrections.

## 5. Updating a Pull Request

If changes are requested, the author edits the files on the same feature branch, commits the corrections, and pushes them to GitHub. The Pull Request updates automatically when new commits are pushed to its source branch.

## 6. Merging a Pull Request

Once the changes have been reviewed and accepted, the Maintainer can merge the Pull Request into the main branch. This integrates the approved contribution into the shared project.

## 7. Example Commands

The following commands are commonly used when working with pull requests.

Push a feature branch to Github

```bash
git push -u origin feature/pull-requests
```

Update the local main branch:

```bash
git switch main
git pull origin main
```
Bring the latest main changes into your feature branch:

git switch feature/pull-requests
git merge main

The git pull origin main command updates the local main branch with changes from GitHub. Merging main into the feature branch brings those updates into your ongoing work.  

## 8. Advantages of Pull Requests

- They allow team members to review changes before merging.
- They help identify errors and improve code quality.
- They encourage communication and collaboration.
- They maintain an organized development history.
- They reduce the risk of introducing unwanted changes into the main branch.

## 9. Conclusion

Pull Requests are essential for teamwork in GitHub projects. They support collaboration, code review, communication, and controlled integration of changes. By using Pull Requests, software development teams can maintain an organized workflow and improve project quality.