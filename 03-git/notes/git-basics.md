# Git & Terminal Basics

## 1. What is Git?
Git is a tool that tracks changes to files and code. It allows me to save my progress and return to previous versions of my work.

## 2. What is GitHub?
GitHub is an online platform where I can store, manage and share my Git repositories.

## 3. What is a repository?
A repository is a collection of files and folders whose changes are tracked by Git.

My repository is called `DevOps-mastery`.

## 4. What is a directory?
A directory is another word for a folder.

## 5. What is a terminal?
A terminal allows me to interact with my computer by typing commands instead of clicking buttons.

## 6. What is VS Code?
Visual Studio Code is an application used to write, edit and organise code and files.

## 7. Terminal commands

| Command | Purpose |
|---|---|
| `pwd` | Shows my current location |
| `ls` | Lists files and folders |
| `cd` | Moves into a directory |
| `cd ..` | Moves back one directory |
| `cd ~` | Returns to my home directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file if it doesn't exist |
| `code .` | Opens my current directory in VS Code |

## 8. Git commands

| Command | Purpose |
|---|---|
| `git clone` | Copies a repository onto my computer |
| `git status` | Shows the current state of my changes |
| `git add .` | Prepares my changes for a commit |
| `git commit -m "message"` | Saves a checkpoint with a description |
| `git push` | Uploads my commits to GitHub |

## 9. Errors I encountered

### Authentication failed
I encountered an authentication error when trying to clone my repository.

**Solution:** Copy the correct HTTPS repository URL directly from GitHub.

### No such file or directory
I tried accessing a folder called `Git`, but the actual folder was called `03-git`.

**Solution:** Use `ls` to check the exact folder name.

### Command not found
I accidentally typed `1s` instead of `ls`.

**Solution:** Check the spelling of my commands.

## 10. Key takeaways

- Always check my current directory using `pwd`.
- Use `ls` when I am unsure what files or folders exist.
- Folder names and command spellings matter.
- Git and GitHub are not the same thing.
- Troubleshooting errors is part of learning DevOps.
