Two additional terms that are important to get used to is 'Cloning' and 'Forking'. What do these mean?

- Forking means to create a copy of someone else's repository on your account
- Cloning means to clone that repository onto your computer

When working internally to IELTS, we will mostly be cloning repositories because the repositories we're working on belong to us. But if one wanted to work on and contribute to an open source project from another user, you would generally 'Fork' it to create a copy on your account first. You can find a good interactive guide to making contributions to others' projects [here](https://github.com/firstcontributions/first-contributions). This repository, 'First Contributions', is a really good step-by-step guide for beginners.

For now let's look at cloning a repository.

## Cloning a Repository

How do you download a repository to your local system? To fetch a repository remotely stored on GitHub, navigate to the folder you want to store it in and `clone` the repository using the following command:

```bash
git clone https://github.com/ielts-ops/<repository.git>
```

Replace "repository" with the actual repository name. This creates a copy of this repository on your computer. You can now make changes locally and save them to GitHub.

There is a lot of terminology to get used to with Git and GitHub. A save is called a `commit` - think of it like committing something to memory - and to upload that change you `push` it from your local computer to the online repository.