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
### Create Object
### Create Object
### Create Object
The createObject method is a core utility for generating and storing blob, tree, and commit objects in Gitty's .gitty directory. These objects represent the fundamental building blocks of version control. Here's a brief overview:


### Staging Area 

Staging is a critical step in version control systems like Git. It acts as an intermediate area where changes are prepared before committing them to the repository's history.

---

### What It Is
- A **staging area** (or index) keeps track of changes (added, modified, or deleted files) that are ready to be committed.
- It enables users to organize and review updates before they are finalized.

---

### Why We Need It
- To manage **partial commits**, allowing users to commit specific changes from a file or a set of files.
- To ensure that only **intended changes** are included in the commit.
- To **reduce errors** by providing a way to review changes before adding them permanently.

---

### Code Overview: `IndexManager`
The `IndexManager` class facilitates managing the `.gitty/index` file, which serves as the staging area. It enables adding files to the index, reading existing entries, and writing updates to the index file.

---

### Methods

#### 1. `addFilesToIndex(List<File> files)`
- **Purpose**: Adds specified files to the staging area by creating blob objects for them and updating their metadata in the index.

- **Key Steps**:
  1. Reads the current index entries (`readIndex()`).
  2. Creates a map of existing entries for quick lookup.
  3. For each file:
     - Reads the file's content.
     - Creates a blob object using `createObject`.
     - Updates or adds the file's entry in the index.
  4. Writes updated entries back to the index (`writeIndex()`).

```java
public void addFilesToIndex(List<File> files) throws IOException, NoSuchAlgorithmException {
        List<IndexEntry> entries = readIndex();

        // Map existing entries for quick lookup by path
        Map<String, IndexEntry> entriesByPath = new HashMap<>();
        for (IndexEntry entry : entries) {
            entriesByPath.put(entry.getPath(), entry);
        }

        for (File file : files) {
            byte[] data = FileUtils.readFile(file);
            long currentTime = System.currentTimeMillis();

            String sha1 = createObject(data, "blob", true);
            // Check if the file is already in the index
            IndexEntry existingEntry = entriesByPath.get(file.getPath());
            if (existingEntry != null) {
                existingEntry.setSha1(sha1);
                existingEntry.setModifiedTime(currentTime);
                existingEntry.setSize(file.length());
            } else {
                IndexEntry newEntry = new IndexEntry(
                        file.getPath(),
                        sha1,
                        currentTime,
                        file.length()
                );
                entries.add(newEntry);
                entriesByPath.put(file.getPath(), newEntry);
            }
        }

        writeIndex(entries);
    }

```

---

#### 2. `readIndex()`
- **Purpose**: Reads and parses the `.gitty/index` file, returning a list of `IndexEntry` objects representing the staged files.

- **Key Steps**:
  1. Validates the index file's checksum to ensure integrity.
  2. Parses the header (signature, version, and entry count).
  3. Iterates through and decodes each entry:
     - Reads metadata (e.g., size, SHA-1 hash) and file paths.
     - Skips padding for alignment.
  4. Returns the list of index entries.
```java
public List<IndexEntry> readIndex() throws IOException {
        File indexFile = new File(".gitty/index");
        if (!indexFile.exists()) {
            return new ArrayList<>(); // Return an empty list if the index file doesn't exist
        }

        try (FileInputStream fis = new FileInputStream(indexFile)) {
            byte[] data = fis.readAllBytes();

            // Validate checksum (last 20 bytes are SHA-1 hash of the rest)
            byte[] content = Arrays.copyOf(data, data.length - 20);
            byte[] expectedChecksum = Arrays.copyOfRange(data, data.length - 20, data.length);
            byte[] actualChecksum = HashUtils.computeSHA1Bytes(content);

            if (!Arrays.equals(expectedChecksum, actualChecksum)) {
                throw new IOException("Invalid index checksum");
            }

            // Parse header
            ByteBuffer buffer = ByteBuffer.wrap(content);
            buffer.order(ByteOrder.BIG_ENDIAN);

            byte[] signature = new byte[4];
            buffer.get(signature);
            if (!Arrays.equals(signature, "DIRC".getBytes(StandardCharsets.UTF_8))) {
                throw new IOException("Invalid index signature");
            }

            int version = buffer.getInt();
            if (version != 2) {
                throw new IOException("Unsupported index version: " + version);
            }

            int numEntries = buffer.getInt();
            List<IndexEntry> entries = new ArrayList<>();

            // Parse entries
            for (int i = 0; i < numEntries; i++) {
                long mtimeSec = buffer.getInt() & 0xFFFFFFFFL;
                long mtimeNano = buffer.getInt() & 0xFFFFFFFFL; // Unused, but aligned with written structure
                buffer.getInt(); // Skip dev (placeholder)
                buffer.getInt(); // Skip ino (placeholder)
                buffer.getInt(); // Skip mode (placeholder)
                buffer.getInt(); // Skip uid (placeholder)
                buffer.getInt(); // Skip gid (placeholder)
                long size = buffer.getInt() & 0xFFFFFFFFL;
                byte[] sha1 = new byte[20];
                buffer.get(sha1);
                buffer.getShort(); // Skip flags (placeholder)

                // Read variable-length path
                StringBuilder pathBuilder = new StringBuilder();
                while (true) {
                    byte b = buffer.get();
                    if (b == 0) break; // Null-terminator
                    pathBuilder.append((char) b);
                }
                String path = pathBuilder.toString();

                // Skip padding
                int entryLength = ((62 + path.length() + 8) / 8) * 8;
                int paddingLength = entryLength - (62 + path.length());
                buffer.position(buffer.position() + paddingLength);

                entries.add(new IndexEntry(path, bytesToHex(sha1), mtimeSec, size));
            }

            return entries;
        }
    }
```

---

#### 3. `writeIndex(List<IndexEntry> entries)`
- **Purpose**: Writes the current state of the index to the `.gitty/index` file.

- **Key Steps**:
  1. Writes the header (signature, version, and entry count).
  2. Iterates through each entry:
     - Writes metadata (e.g., size, modified time, SHA-1 hash).
     - Appends the file path and aligns entries with padding.
  3. Computes and appends a checksum for data integrity.
  4. Saves the byte data to the index file.

```java
    private void writeIndex(List<IndexEntry> entries) throws IOException {
        File indexFile = new File(".gitty/index");

        try (ByteArrayOutputStream baos = new ByteArrayOutputStream();
             FileOutputStream fos = new FileOutputStream(indexFile)) {

            // Write header
            baos.write("DIRC".getBytes(StandardCharsets.UTF_8)); // Signature
            baos.write(intToBytes(2)); 
            baos.write(intToBytes(entries.size())); 

            // Write entries
            for (IndexEntry entry : entries) {
                baos.write(intToBytes((int) (entry.getModifiedTime() / 1000)));
                baos.write(intToBytes((int) (entry.getModifiedTime() % 1000))); 
                baos.write(intToBytes(0)); // dev 
                baos.write(intToBytes(0)); // ino 
                baos.write(intToBytes(0)); // mode 
                baos.write(intToBytes(0)); // uid 
                baos.write(intToBytes(0)); // gid 
                baos.write(intToBytes((int) entry.getSize())); 
                baos.write(hexToBytes(entry.getSha1())); 
                baos.write(shortToBytes(0)); 

                // Write path
                baos.write(entry.getPath().getBytes(StandardCharsets.UTF_8));
                baos.write(0); // Null-terminator for path

                // Add padding
                int entryLength = ((62 + entry.getPath().length() + 8) / 8) * 8;
                int paddingLength = entryLength - (62 + entry.getPath().length());
                baos.write(new byte[paddingLength]); // Write padding as zeros
            }

            // Compute checksum
            byte[] content = baos.toByteArray();
            byte[] checksum = HashUtils.computeSHA1Bytes(content);
            baos.write(checksum);

            // Write all data to the file
            fos.write(baos.toByteArray());
        }
    }

```




# Testing
# Limitations


Command list th
