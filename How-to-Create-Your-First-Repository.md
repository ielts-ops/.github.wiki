# How to Create Your First Repository

Welcome to the world of version control! Creating your first Git repository is a simple yet crucial step in managing your project's development.

Before you begin, be sure to follow the instructions on signing up to GitHub and installing Git first. Now let's begin!

## Step 1: Creating a Repository on GitHub

A repository is like a digital folder that stores all the important files and information for a particular project. It's a centralized place where different people working on a project can keep their work organized and up-to-date. Imagine it as a shared space where everyone can contribute, access, and track changes to the project. Whether it's code for a software program, documents for a report, or even images for a website, a repository ensures that everyone involved can collaborate efficiently and find the most recent version of the project in one convenient location.

Follow these steps to create your first repo.

1. **Sign in to GitHub:**
   - If you don't have a GitHub account, [sign up here](https://github.com/join).

2. **Create a New Repository:**
   - On the GitHub homepage, click the "+" sign in the top right corner and select "New repository."
   - Click on "Owner" and select "ielts-ops".
   - Name your repository and add a brief description. If applicable, to help keep things organised you can put your team first in the name - e.g. "trial-testing-scores-converter".
   - Be sure to select "private" - this means it's only accessible to people in our organisation.
   - You have the option for GitHub to create a 'README' file and a '.gitignore' file now. A gitignore file is a text document that, as the name suggests, tells Git what not to include in your repository - for example any data files containing sensitive information. Unless you already have either of these, under 'Initialize this repository with...' check the box to create a README, and you can select a pre-made template for Python repositories under for .gitignore.

3. **Create Repository:**
   - Click the green "Create repository" button.

Congratulations! You've just created your first repository on GitHub.

## Step 2: Initializing Your Project Folder

The next step is to create a local version of your repository. If your project is entirely new, you can clone the Github repository you just created to a directory on your local computer.

If your project already exists locally, you'll want to add your project files to the repository. The way to do this is to first tell Git that you want your project directory to be a repository, then link it to the remote repository you've just created.

Instructions for both are below.

### Cloning You Repository

1. **Get the Repository URL:**
   - On your GitHub repository page, click the "Code" button, and copy the repository URL.

2. **Open Your Terminal or Command Prompt:**
   - Navigate to the directory where you want to clone the repository. You navigate with the command `cd` followed by the folder name, e.g. `cd Users\freemx\Documents\Coding`. Pro-tip: pressing tab auto-completes commands, so if you start with the first letter(s) of a folder tab will autocomplete this for you.

3. **Clone the Repository:**
   - Type `git clone` followed by the repository URL. For example:
     ```bash
     git clone https://github.com/your-username/your-repository.git .
     ```
   - Press Enter to clone the repository to your local machine.

### Working with an Existing Project

1. In Anaconda Command Line, navigate to the directory of your project. You navigate with the command `cd` followed by the folder name, e.g. `cd Users\freemx\Documents\Coding`

2. You tell Git this is going to be a repository by _initialising_ it. Initialise it as a Git repository using the following commands:  
   
   ```bash
   git init
   git branch -m main
   git remote add origin <https://github.com/ielts-ops/your-new-repository.git>
   git pull origin main
   ```
   
   Be sure to replace the URL with the URL of your newly created repository. This can be found on your repository page by clicking the big green 'Code' button.
   
   To break down these commands:
   
   - `git init` sets up the necessary files and structure for Git to start tracking changes in your project.
   - `git branch -m main` renames the current branch of the repository to "main", which is the default name for the main branch in GitHub repositories.
   - `git remote add origin` links your local repository to a remote repository on GitHub. `origin` is the name given to this remote repository.
   - `git pull origin main` fetches and merges changes from the `main` branch of your remote repository (`origin`). At present, this will just pull down the README and .gitignore you created.

3. If this is the first time time you've used Git and GitHub, at this point a window should appear asking you to select a credential manager. Select 'manager' (the bottom option) and check 'always use this'. This should take you to a page where you can authenticate this connection between Git and GitHub. You will only need to do this once.

4. Check and update the .gitignore file if needed. For example, if you project has Excel files such as "Sensitive Customer Data.xlsx", you may wish to add the line `*.xlsx` to your .gitignore. This means when you upload (push) your files, these won't be included.

5. Next you'll want to add your project files. Run the following commands:

   ```bash
   git add .
   git commit -m "Initial commit"
   ```
   
   What these commands do:
   
   - `git add .` will add all your files to the repository (except the ones listed in .gitignore). The `.` means "everything".
   - `git commit -m "Initial commit"` creates a snapshot of your repository and saves this to the repository with a descriptive message. 

6. Finally, run the following command to push the repo to the main remote repository:

   ```bash
   git push origin main
   ```
Congratulations! You've just created your first repository, whether for an existing project or a new one, and you're ready to start collaborating.