# Working with Git: Cheatsheet

This cheatsheet provides a quick reference for everyday Git operations, helping users understand when and how to use each command in their workflow.

## Initialising a Repository
When you start a new project and want to use Git to track its changes, you need to initialise it as a Git repository.

Commands:
```bash
git init
git branch -m main
git remote add origin <https://github.com/your-username/your-repository.git>
git pull origin main
```

This tells Git to track your folder (`git init`), renames the current branch to main (`git branch -m main`), links the repository to a remote (`git remote add origin <url>`), and pulls that repository's files to your local system (`git pull origin main`).

## Committing and Pushing Changes

After making changes to your files, you need to save a snapshot of your project (commit) and then send these changes to the remote repository (push).

Commands:
```bash
git add .
git commit -m "Describe your changes"
git push origin main
```

This stages your files changes - any new, modified or deleted files (`git add .`), saves them (`git commit -m "Message"`), and uploads them to the main repository of the remote repository (`git push origin main`).

## Cloning a Repository

When you want to work on an existing project that is hosted on GitHub, you need to make a copy of it on your local machine (clone).

Commands:
```bash
git clone <https://github.com/username/repository.git>
```

This copies the repository and all its branches to your computer.

## Creating a New Branch

When you want to work on a new feature or fix a bug without affecting the main project, you create a new branch.

Commands:
```bash
git branch new-branch-name
git checkout new-branch-name
```

This creates a new branch (`git branch new-branch-name`) and switches to it (`git checkout new-branch-name`). You can also do this in one command with `git checkout -B new-branch-name`.

## Switching Between Branches

When you need to switch to a different branch.

Commands:
```bash
git checkout branch-name
```

## Merging Branches

If you are the project owner and your work on feature or bug fix is complete, you can merge the changes from your branch into another branch (usually the main branch).

Commands:
```bash
git checkout main
git merge new-branch-name
```

This switches you to the main branch (`git checkout main`) and then merges changes from the branch called "new-branch-name" into this one (`git merge new-branch-name`). Please note that if you're working on the project with others or are not the owner or the project, you'll want to create a Pull Request. This is requesting the project owner to approve your code and pull your branch into the main branch. Please see [here] for the chapter on Pull Requests.

## Pulling Latest Changes

When you want to update your local repository with the latest changes from the remote repository.

Commands:
```bash
git pull origin main
```

This pulls down the `main` branch from the remote `origin` to your current branch. This is useful after someone else has made changes to the remote repository to download the latest version.