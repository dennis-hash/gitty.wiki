### Version
0.1

## Gitty installation guide
The `.deb` file is available for Ubuntu users in this repository.

`sudo apt install gitty.deb`

# Introduction

### Problem Statement
Modern software development relies heavily on version control systems to manage and track changes in code. Inspired by Git, this project implements a simplified distributed source control system called Gitty, which provides foundational features like initializing a repository, staging files, making commits, viewing commit history, creating branches, and merging changes.

### Objective
The goal of this project is to build a functional version control system that emulates Git’s core features. It offers developers the ability to manage their code base locally while gaining insights into the underlying mechanics of version control systems. 

### Scope
This project focuses on essential functionalities:
- **Initializing a repository** (`init`).
- **Staging and committing files** (`add`, `commit`).
- **Navigating the commit history** (`log`).
- **Creating and managing branches** (`branch`, `checkout`).
- **Merging changes** (`merge`).
- **Viewing repository status** (`status`) and **differences** (`diffs`).
- **Inspecting file content by hash** (`cat-file`).

Additional features like conflict resolution and network-based repository management are outside the current scope.

# Design
## System Architecture 
Gitty adopts a three-stage architecture similar to Git, comprising the Working Directory, Staging Area, and the Gitty Repository. This design optimizes change tracking and ensures efficient version control for your projects.

### Components
#### 1 Working Directory
- This is the actual directory where your project files reside.
- Modifications in the working directory are considered 'untracked' until explicitly staged using the gitty `add .` command.

#### 2 Staging Area (Index)
- The staging area serves as an intermediary between the working directory and the Gitty repository.
- Files added using the `gitty add .` command are staged here, preparing them for the next commit.
- Staged files are represented by blob objects, which store their content. These blobs are referenced in the staging area, indicating readiness for a commit.

#### 3 Gitty Repository (.gitty Directory)
- The Gitty repository serves as the core version control container, storing all metadata and objects.
- When you execute the `gitty commit -m <message>` command:
- a. A commit object is created, referencing the blob objects (and potentially tree objects) that represent the current state of the project.
- b. These commit trees establish a timeline of changes for effective version tracking.

##### Key Commands and Data Flow
`gitty add`
- Files are moved from the working directory to the staging area. A blob object is created for the file content, which is then referenced in the index.

`gitty commit`
- Staged changes are packaged into a commit object, which is added to the Gitty repository as a snapshot of the project state.

`gitty diff <branch>`
- Compares the latest commit of the specified branch with the current branch, highlighting differences between the two.

`gitty clone <target path>`
- Copies the repository (locally) from the most recent commit into the specified target path.

#### Diagram
The following diagram illustrates the architecture and data flow between the three stages:

![Screenshot from 2024-12-13 13-31-56](https://github.com/user-attachments/assets/9636550b-e51c-4880-a035-7c60faa524a7)


# Implementation
## Technologies 
- **Java programming language**
- **Java SE File I/O operations**
- **Java SE Utils hashing algorithms**

## Core Components
### Main class and Command execution
```java
public class Main {
    public static void main(String[] args) throws IOException, NoSuchAlgorithmException {

        if (args.length == 0) {
            Initialize.gittyIntroduction();
            return;
        }

        final String command = args[0];

        switch (command) {
            case "--help" -> Initialize.helpCenter();

            case "init" -> Initialize.initRepository();

            case "cat-file" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing hash for 'cat-file' command.");
                    return;
                }
                String hash = args[1];
                Initialize.readBlob(hash);
            }

            case "add" -> {
                FileScanner scanner = new FileScanner();
                IndexManager indexManager = new IndexManager();
                scanner.scanDirectory(".");
                indexManager.addFilesToIndex(scanner.getFiles());
            }

            case "commit -m" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing commit message for 'commit' command.");
                    return;
                }
                String commitMessage = args[1];
                String authorName = args.length > 2 ? args[2] : "Default User";
                String authorEmail = args.length > 3 ? args[3] : "default@example.com";

                IndexManager indexManager = new IndexManager();
                List<IndexEntry> entries = indexManager.readIndex();

                CommitManager commitManager = new CommitManager();
                String parentSha = commitManager.getLatestCommitSha();
                String result = commitManager.writeCommit(commitMessage, entries, authorName, authorEmail, parentSha);
                System.out.println(result);
            }

            case "log" -> {
                CommitManager commitManager = new CommitManager();
                commitManager.viewCommitHistory();
            }

            case "branch" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing branch name for 'branch' command.");
                    return;
                }
                String branchName = args[1];
                BranchManager branch = new BranchManager();
                branch.createBranch(branchName);
            }

            case "checkout" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing branch name for 'checkout' command.");
                    return;
                }
                String branchName = args[1];
                BranchManager branch = new BranchManager();
                branch.switchBranch(branchName);
            }

            case "diffs" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing branch name for 'diffs' command.");
                    return;
                }
                String branchName = args[1];
                Diffs diffs = new Diffs();
                diffs.diffBranches(branchName);
            }

            case "merge" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing branch name for 'merge' command.");
                    return;
                }
                String branchName = args[1];
                BranchMerger branchMerger = new BranchMerger();
                branchMerger.mergeBranch(branchName);
            }

            case "status" -> {
                GitStatus gitStatus = new GitStatus();
                gitStatus.checkStatus();
            }
            case "clone" -> {
                if (args.length < 2) {
                    System.out.println("Error: Missing target path");
                    return;
                }
                String path = args[1];
                CloneManager cloneManager = new CloneManager();
                cloneManager.cloneRepo(path);
            }

            default -> System.out.println("Unknown command: " + command + ". Use 'gitty --help' for the command list.");
        }
    }
}

```



# Testing
# Limitations


Command list th
