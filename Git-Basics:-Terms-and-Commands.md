# Git Basics: Terms and Commands

There are many different terms to become familiar with when using Git and GitHub. It can be overwhelming at first, so below you can find some no-jargon (or low jargon) explanations of common terms that it would be useful to familiarise yourself with.

## Version Control System (VCS)

A version control system is a tool that helps manage changes to a project over time. Git is a widely used distributed version control system.

## Repository

A repository, or repo, is a collection of files and directories along with the version history. It contains all the information needed for your project.

## Commit

A commit is a snapshot of your project at a specific point in time. It records changes to the repository. Think of it as a 'save' function - you can revert changes back to a previous save at any time. Commits tend to be accompanied by a descriptive message, which allows you and other team members to see what changes have been made in this save. Commit messages are visible to all team members, so it's important to make them meaningful.

## Remote

A remote is a connection to a repository on a server. GitHub is a common remote repository hosting service. Think of the remote repository as the main, original or master version of a project - it's the version that everyone has access to.

## Clone

To clone a repository is to create a local copy on your machine. This copy includes all the files, commit history, and branches. Think of this as downloading, or pulling, the code down to your computer.

## Branch

Branches are a key concept in version control. They allow team members or individuals to work on separate versions of the same project before bringing them together into one project.

All repositories have a `main` or `master` branch. Git allows you to create copies that branch off from the main branch, so that you can work on a new feature, an edit, or a bug-fix in this separate branch without affecting the main codebase. This is especially useful in group projects, or when dealing with something like a live app or a live website so you don't disrupt the service. Once you've completed work on your branch, the changes you've made can be merged into the `main` brain so they become part of the main codebase.

## Pushing / Pulling

When working with different versions of the same repository, push and pull are the verbs describing the direction you'd like the a change you've made to go. When you want to upload some changes you've made locally to the repository, you `push` changes up to the remote repository stored on GitHub. When you want to fetch the latest version of the repository to your local system, you `pull` these changes from the main repo to the copy that's stored on your computer.

## Pull Request (PR)

When you're working on your own branch of a repository, a pull request is a way to propose changes to the main repository. It's called a pull request because you're asking the main branch to `pull` your changes into the main code, and merge your work into the main branch. When you make a pull request, it asks the repository owner to review and confirm whether to merge the changes.

If there are any conflicts that Git can't easily merge, these will be flagged at this stage and you'll be asked to resolve these before merging. A conflict would only usually arise if two people made changes to the same code at the same time.

## Basic Git Commands

You operate Git through the command line. Here are some basic commands:

- `git init`: Run this in your local directory to initialise a new Git repository.
- `git clone <repository_url>`: Run this in your local directory to create a local copy of a remote repository.
- `git add <file>`: Adds changes you've made to the 'staging area' in preparation for a commit.
- `git commit -m "Your message"`: Saves changes to the repository with a descriptive message.
- `git status`: Shows the status of changes as untracked, modified, or staged.
- `git push <remote> <branch>`: Pushes changes from a local repository to a remote repository. e.g. `git push origin main` pushes your changes to the main branch of the origin - usually the remote repository.
- `git pull`<remote> <branch>: Fetches changes from a remote repository and merges them into the current branch. e.g. `git pull origin main` will get the most recent version of the main branch onto your local computer.
- `git branch`: Lists all branches in the repository.
- `git checkout <branch_name>`: Switches to the specified branch.
- `git checkout -B <new_branch_name>`: Creates a new branch and switches to it. 
- `git merge <branch_name>`: Combines changes from the specified branch into the current branch.


## Additional Resources

These introductory resources may be useful for getting the hang of Git and GitHub!

- [Git and Github for Poets (YouTube Playlist)](https://youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV&si=-OhfkOtUf5eeVyL6)