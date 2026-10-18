1. The --global option saves my Git name and email for all repositories under my user account. Without it, the settings apply only to the current repository if I run the command inside one.
2. The .git directory appeared in ls -a because it shows hidden files and directories too. It stores Git information such as the repository configuration and commit history.
3. Git offered the files and folders in my coding-cafe directory for tracking. The .venv/ directory was the main concern because it contains many files belonging to the Python virtual environment that I did not write myself.
4. After adding .gitignore, Git stopped listing files inside .venv/ as untracked. It also ignores __pycache__/, files ending in .pyc, and .DS_Store.
5. Yes, .gitignore should be committed because it tells Git which files and folders to ignore. Committing it lets everyone working on the repository use the same ignore rules.
6. README.md moved from “Untracked files” to “Changes to be committed.” This means git add README.md moved the file from the working directory to the staging area, where it waits to be included in a commit.
7. Git printed that the root commit b93ffea was created with the message “Lab work so far.” It reported 3 files changed and 15 insertions.
8. The first seven characters of a commit hash are called the short commit hash. They provide a shorter way to identify a specific commit without typing the entire hash.e 
