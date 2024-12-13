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

# Commits

The `CommitManager` class is responsible for managing and creating commits within gitty. It facilitates creating, reading, and traversing commits, and ensures the repository's state is properly updated during commit operations. 

## Key Responsibilities and Processes

### 1. **Writing a Commit**
   - **Preparing the Commit:**
     - The `writeCommit` method creates a tree object from the current working index using the `TreeManager`.
     - It compares the new tree with the previous commit's tree (if available) to identify added, modified, or deleted files.
     - Metadata such as the author's name, email, and timestamp are recorded.

   - **Commit Content:**
     - The commit includes:
       - The SHA of the tree object representing the current file state.
       - A reference to the parent commit (if it exists).
       - The commit message and metadata about the author and committer.

   - **Storing the Commit:**
     - The commit is serialized and saved as a Git object within the `.gitty/objects` directory.
     - The branch's reference file (e.g., `refs/heads/main`) is updated to point to the new commit SHA.

   - **Output:**
     - If no changes are detected in the working directory (e.g., no modified, added, or deleted files), a message indicates the working tree is clean.
     - Otherwise, the new commit details, including added, deleted, or modified files, are displayed.

### 2. **Reading a Commit**
   - The `readCommit` method retrieves a commit object from the `.gitty/objects` directory.
   - The commit data is decompressed, parsed, and returned as a `Commit` object. This includes the commit tree SHA, parent SHAs, author, committer, and message.

### 3. **Retrieving the Latest Commit**
   - The `getLatestCommitSha` method reads the current branch reference from `.gitty/HEAD` and retrieves the latest commit SHA from the branch file.

### 4. **Viewing Commit History**
   - The `viewCommitHistory` method iterates through the commit chain starting from the latest commit.
   - For each commit, it prints details such as the SHA, author, date, and commit message.
   - The chain is traversed via parent SHAs, stopping when no further parent is available.

## Additional Details
- **Commit Structure:**
  - Each commit references a tree object that captures the file state and optionally links to a parent commit.
  - Commits are uniquely identified by their SHA hash, ensuring immutability and traceability.

- **Metadata:**
  - Timestamps are recorded in UNIX time format.
  - Commit messages capture the intent or summary of changes.

- **Branch Management:**
  - Commit updates are reflected in branch reference files, enabling branch-specific histories.

### Example Workflow
1. Stage changes in the working directory.
2. Invoke `writeCommit` with a message, author information, and the parent commit SHA.
3. The changes are saved, and the branch reference is updated.
4. Use `viewCommitHistory` to see the commit chain and details.

This class implements foundational commit management similar to Git's architecture, ensuring a robust and reliable repository state.
```java
public class CommitManager {
    public String writeCommit(String commitMessage, List<IndexEntry> entries, String authorName, String authorEmail, String parentSha)
            throws IOException, NoSuchAlgorithmException {

        TreeManager treeManager = new TreeManager();
        // Create the tree object
        String treeSha = treeManager.createTreeObject(entries);

        
        Commit commit = readCommit(parentSha);
        Map<String, List<String>> changes = treeManager.compareTrees(treeSha,commit.getTreeSha());
        
        File headFile = new File(".gitty/HEAD");
        if (!headFile.exists()) {
            throw new IOException("No .gitty repository found. Are you inside a repository?");
        }

        String headContent = Files.readString(headFile.toPath()).trim();
        if (!headContent.startsWith("ref: ")) {
            throw new IOException("HEAD does not point to a valid branch reference.");
        }

        String branchPath = headContent.substring(5); 
        File branchFile = new File(".gitty/" + branchPath);

        // Step 6: Ensure the branch file exists (handle first commit)
        if (!branchFile.exists()) {
            branchFile.getParentFile().mkdirs();
            branchFile.createNewFile();
        }
        String branchName = branchPath.replace("refs/heads/", "");

        if(changes.get("added").isEmpty() && changes.get("deleted").isEmpty() && changes.get("modified").isEmpty()){
            System.out.println("On branch:"+branchName);
            System.out.println("nothing to commit, working tree clean");
            return "";
        }


        // Step 2: Gather commit metadata
        long timestamp = System.currentTimeMillis() / 1000L; // Unix timestamp
        String timezoneOffset = "+0000"; // Use UTC for simplicity

    
        StringBuilder commitContent = new StringBuilder();
        commitContent.append("tree ").append(treeSha).append("\n");
        if (parentSha != null && !parentSha.isEmpty()) {
            commitContent.append("parent ").append(parentSha).append("\n");
        }
        commitContent.append("author ").append(authorName).append(" <").append(authorEmail).append("> ")
                .append(timestamp).append(" ").append(timezoneOffset).append("\n");
        commitContent.append("committer ").append(authorName).append(" <").append(authorEmail).append("> ")
                .append(timestamp).append(" ").append(timezoneOffset).append("\n\n");
        commitContent.append(commitMessage).append("\n");

        // Step 4: Write the commit object
        byte[] commitData = commitContent.toString().getBytes(StandardCharsets.UTF_8);
        String commitSha = GitObject.createObject(commitData, "commit", true); // Save commit to .git/objects



        // Step 7: Write the new commit SHA to the branch file
        Files.writeString(branchFile.toPath(), commitSha);



        System.out.println( "[" + branchName + (parentSha == null ? " (root-commit)" : "") + " " + commitSha.substring(0, 7) + "] " + commitMessage);
        System.out.println("Added files: " + changes.get("added"));
        System.out.println("Deleted files: " + changes.get("deleted"));
        System.out.println("Modifies files: " + changes.get("modified"));
        return  commitSha;
    }


    public Commit readCommit(String commitSha) throws IOException {
        // Locate the commit object
        String objectPath = ".gitty/objects/" + commitSha.substring(0, 2) + "/" + commitSha.substring(2);
        File commitFile = new File(objectPath);

        if (!commitFile.exists()) {
            throw new FileNotFoundException("Commit object not found: " + commitSha);
        }

        
        byte[] compressedData = Files.readAllBytes(commitFile.toPath());
        ByteArrayInputStream bais = new ByteArrayInputStream(compressedData);
        InflaterInputStream inflater = new InflaterInputStream(bais);
        ByteArrayOutputStream decompressedData = new ByteArrayOutputStream();

        int bytesRead;
        byte[] buffer = new byte[1024];
        while ((bytesRead = inflater.read(buffer)) != -1) {
            decompressedData.write(buffer, 0, bytesRead);
        }
        inflater.close();

        
        byte[] rawContent = decompressedData.toByteArray();
        String commitContent = new String(rawContent, StandardCharsets.UTF_8);

        // Strip off the header 
        int headerEnd = commitContent.indexOf('\0');
        if (headerEnd == -1) {
            throw new IOException("Invalid commit object format.");
        }
        String contentWithoutHeader = commitContent.substring(headerEnd + 1);

        // Step 4: Parse the commit content
        String[] lines = contentWithoutHeader.split("\n");
        String treeSha = null;
        List<String> parentShas = new ArrayList<>();
        String author = null;
        String committer = null;
        StringBuilder messageBuilder = new StringBuilder();
        boolean isMessage = false;

        for (String line : lines) {
            if (line.startsWith("tree ")) {
                treeSha = line.substring(5).trim();
            } else if (line.startsWith("parent ")) {
                parentShas.add(line.substring(7).trim());
            } else if (line.startsWith("author ")) {
                author = line.substring(7).trim();
            } else if (line.startsWith("committer ")) {
                committer = line.substring(10).trim();
            } else if (line.isEmpty()) {
                isMessage = true; // Start capturing the commit message
            } else if (isMessage) {
                messageBuilder.append(line).append("\n");
            }
        }

        String message = messageBuilder.toString().trim();

        // Step 5: Return the Commit object
        return new Commit(treeSha, parentShas, author, committer, message);
    }

    public String getLatestCommitSha() throws IOException {
        // Step 1: Read the HEAD file
        File headFile = new File(".gitty/HEAD");
        if (!headFile.exists()) {
            throw new IOException("No .gitty repository found. Are you inside a repository?");
        }

        String headContent = Files.readString(headFile.toPath()).trim();
        if (!headContent.startsWith("ref: ")) {
            throw new IOException("HEAD does not point to a valid branch reference.");
        }

        // Step 2: Determine the branch reference
        String branchPath = headContent.substring(5);
        File branchFile = new File(".gitty/" + branchPath);

        if (!branchFile.exists()) {
            return null;
        }

        String latestCommitSha = Files.readString(branchFile.toPath()).trim();
        return latestCommitSha.isEmpty() ? null : latestCommitSha;
    }



    public void viewCommitHistory() throws IOException {
        // Step 1: Read the current HEAD
        String headRef = Files.readString(new File(".gitty/HEAD").toPath()).trim();
        String currentCommitSha;

        if (headRef.startsWith("ref: ")) {
            
            String branchRef = headRef.substring(5);
            currentCommitSha = Files.readString(new File(".gitty/" + branchRef).toPath()).trim();
        } else {
           
            currentCommitSha = headRef;
        }

       
        System.out.println("Commit history:");
        while (currentCommitSha != null && !currentCommitSha.isEmpty()) {
            Commit commit = readCommit(currentCommitSha);

          
            System.out.println("Commit: " + currentCommitSha);
            System.out.println("Author: " + commit.getAuthor());
            System.out.println("Date: " + formatUnixTimestamp(commit.getCommitter())); 
            System.out.println("\n    " + commit.getMessage());
            System.out.println();

            
            if (commit.getParentShas().isEmpty()) {
                break; 
            }
            currentCommitSha = commit.getParentShas().get(0); 
        }
    }

    private String formatUnixTimestamp(String committerLine) {
        // Extract the timestamp from the committer line (e.g., "committer Name <email> 1699119735 +0000")
        String[] parts = committerLine.split(" ");
        if (parts.length >= 3) {
            long timestamp = Long.parseLong(parts[parts.length - 2]);
            return new java.util.Date(timestamp * 1000L).toString();
        }
        return "Unknown date";
    }


}

```




# Testing
# Limitations


Command list th
