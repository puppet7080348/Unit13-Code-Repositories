# Unit 13: Code Repositories

## 1. How would you set up Git on a Mac and PC?

Git is a version control system that allows users to track changes to files, manage different versions of a project, and collaborate with other developers.

### Setting up Git on a Mac

1. Open Terminal.
2. Check if Git is installed by entering `git --version`.
3. If Git is not installed, enter `xcode-select --install` to install Apple's Command Line Tools.
4. Configure your username and email using the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

5. Verify the configuration using `git config --global --list`.

### Setting up Git on a PC

1. Download Git from https://git-scm.com/downloads/win.
2. Install Git using the installation instructions.
3. Open Git Bash.
4. Check the installation using `git --version`.
5. Configure your username and email using the same commands used on a Mac.
6. Verify the configuration using `git config --global --list`.

Git is now ready to use on either operating system.

## 2. Open an online GitHub account and check in an assignment. What commands did you use?

GitHub is an online platform that allows users to store Git repositories, track changes, and collaborate with other developers.

### Creating a GitHub account

1. Visit https://github.com.
2. Click Sign up and create an account.
3. Complete the verification process.
4. Create a new repository for the assignment.

### Checking in an assignment

To upload an assignment, I would create a local Git repository, add the assignment files, commit the changes, and push them to GitHub.

The commands used are:

```bash
git init
git add README.md
git commit -m "Completed Unit 13 assignment"
git remote add origin https://github.com/YOUR-USERNAME/Unit13-Code-Repositories.git
git branch -M main
git push -u origin main
```

The `git init` command creates a local repository. The `git add` command stages the assignment file, and `git commit` records the changes. The `git remote add` command connects the local repository to GitHub. Finally, `git push` uploads the assignment to GitHub.

Replit can also be used to connect a project to GitHub and upload changes.

A screenshot of the GitHub repository showing the uploaded assignment and commit history will be included as proof of submission.

## 3. Which is better: SVN, Mercurial, or GitHub, and why?

SVN, Mercurial, and GitHub are used for version control and collaboration, but they are not exactly the same.

- SVN (Subversion) is a centralized version control system.
- Mercurial is a distributed version control system.
- GitHub is an online platform that hosts Git repositories.

I would choose GitHub because it allows developers to store projects online, track changes, collaborate with others, and share their work.

GitHub is useful for students because assignments can be stored online and shared with instructors. It also provides a history of changes, making it easier to manage and recover previous versions of a project.

SVN is useful for organizations that prefer centralized version control, while Mercurial is another option for distributed development.

In conclusion, I would choose GitHub because it provides online storage, collaboration tools, and an easy way to share projects. It is a practical choice for students and software developers.
