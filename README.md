# MiniGit

**MiniGit** is a lightweight, command-line version control system built in C++ that replicates the core functionality of Git. It allows users to initialize repositories, track file changes, stage updates, create commits, manage branches, switch between commits, merge branches, and compare file versions.

Developed as an educational project, MiniGit provides hands-on experience with the internal concepts behind version control systems, including blob storage, commit history, branching, hashing, and merging.

## Features

- **Repository Initialization:** Create a new MiniGit repository.
- **File Staging:** Track files and prepare changes for the next commit.
- **Commit Management:** Save snapshots of staged files with descriptive commit messages.
- **Commit History:** View previous commits and their metadata.
- **Branching:** Create and manage independent development branches.
- **Checkout:** Switch between branches or previously created commits.
- **Merging:** Combine changes from another branch into the current branch.
- **File Comparison:** Display line-by-line differences between the working version of a file and its last committed version.

## Requirements

- C++17 or higher
- GCC (`g++`) or another compatible C++ compiler
- Standard C++ library

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd MiniGit
```

### 2. Compile the Project

```bash
g++ -std=c++17 main.cpp -o minigit
```

### 3. Run MiniGit

```bash
./minigit
```

On Windows, run:

```bash
minigit.exe
```

## Available Commands

| Command | Description |
|---|---|
| `git init` | Initialize a new `.minigit` repository. |
| `git add <file>` | Stage a file for the next commit. |
| `git commit -m "message"` | Commit staged changes with a message. |
| `git log` | Display commit history. |
| `git branch <name>` | Create a new branch. |
| `git checkout <branch>` | Switch to another branch. |
| `git checkout <commit-hash>` | Switch to a previous commit. |
| `git merge <branch>` | Merge another branch into the current branch. |
| `git diff <file>` | Show differences between the working file and its last committed version. |

## Project Architecture

### 1. Overview

MiniGit is implemented in C++ using standard libraries such as:

- `<iostream>` – Console input and output.
- `<fstream>` – File reading and writing.
- `<string>` – String manipulation.
- `<vector>` – Managing collections of blobs.
- `<unordered_set>` – Managing staged filenames.
- `<filesystem>` – File and directory operations.
- `<ctime>` – Generating commit timestamps.
- `<sstream>` – String stream operations.

All repository data is stored locally in a hidden directory named `.minigit`.

### 2. Data Structures

#### 2.1 Blob

```cpp
struct Blob {
    std::string filename;
    std::string hash;
};
```

A Blob represents a snapshot of a file.

- Each tracked file in a commit is represented by a Blob.
- The file's content is stored in `.minigit/objects/<hash>`.
- The hash identifies the stored file content.

#### 2.2 Commit

```cpp
struct Commit {
    std::string message;
    std::string timestamp;
    std::string hash;
    std::vector<Blob> blobs;
    Commit* parent = nullptr;
};
```

A Commit represents a snapshot of the repository at a particular point in time.

It contains:

- **message:** A description of the committed changes.
- **timestamp:** The date and time the commit was created.
- **hash:** A unique identifier for the commit.
- **blobs:** A collection of file snapshots included in the commit.
- **parent:** A pointer to the previous commit.

Commits are connected through parent pointers, forming a singly linked commit history.

#### 2.3 Additional Fields

```cpp
Commit* head;
std::unordered_set<std::string> stagingArea;
```

- **head:** Points to the current commit in the active branch.
- **stagingArea:** Stores the filenames of files added and prepared for the next commit.

### 3. Design Decisions

#### 3.1 File-Based Object Storage

MiniGit stores repository data as files and directories rather than relying on a database.

The repository structure follows a simplified Git-inspired design:

```text
.minigit/
│
├── objects/
│   └── <blob-hash>
│
├── references/
│   └── <branch-name>
│
├── commit_<hash>.txt
│
└── HEAD
```

- **objects/** stores file contents identified by their hashes.
- **commit files** store commit metadata and references to blobs.
- **references/** stores branch references.
- **HEAD** identifies the currently active branch or commit.

This approach makes the internal storage mechanism transparent and easy to inspect.

#### 3.2 Hashing

MiniGit uses `std::hash<std::string>` to generate identifiers from file contents and commit-related data.

This provides a simple way to identify stored objects and commits for educational purposes.

However, `std::hash` is not cryptographically secure and does not guarantee consistent hash values across different implementations or executions. A production-oriented version would benefit from a cryptographic hashing algorithm such as SHA-256.

#### 3.3 Simplicity and Maintainability

The core functionality is organized within a single `MiniGitSystem` class.

This design keeps the implementation straightforward and makes it easier to understand the relationship between repository operations, file storage, and commit management.

#### 3.4 Command-Line Interface

The main program (`main.cpp`) implements a basic Read-Eval-Print Loop (REPL).

Users enter commands through the terminal, and MiniGit processes each command and displays the corresponding result.

## Limitations

Although MiniGit implements several fundamental version control concepts, it has some limitations:

### 1. Non-Persistent Commit History

Commit data is saved to disk, but the in-memory commit history is not reconstructed when the application restarts.

As a result, checkout operations are limited to commits available during the current execution session.

### 2. No Merge Conflict Detection

The current merge implementation performs a simple union of file snapshots.

It does not compare changes between branches or detect conflicting modifications to the same file.

### 3. Limited Workspace Synchronization

Checkout updates the internal HEAD reference but does not restore the actual working directory files to match the selected commit.

### 4. Limited Diff Functionality

The diff command identifies added, removed, and modified lines but does not support advanced visual formatting, line numbers, or side-by-side comparisons.

### 5. No File Deletion Tracking

MiniGit does not currently support tracking deleted files. There is no equivalent of Git's `git rm` command.

## Future Improvements

The following improvements could extend MiniGit's functionality and reliability:

### 1. Persistent Commit History

- Load existing commit metadata from disk when the application starts.
- Reconstruct parent-child relationships between commits.
- Restore branch references and HEAD state.

### 2. Advanced Diff Functionality

- Add color-coded output.
- Display line numbers.
- Implement side-by-side comparisons.
- Support more detailed change detection.

### 3. Merge Conflict Detection

- Compare changes between branches.
- Detect conflicting modifications to the same file.
- Introduce automatic resolution strategies.
- Allow users to resolve conflicts manually.

### 4. Workspace Management

- Automatically synchronize working directory files during checkout.
- Implement file restoration from previous commits.
- Introduce `reset` and `revert` commands.

### 5. Additional Commands and Features

- **status:** Display staged files, the current branch, and HEAD information.
- **restore:** Restore a file from a previous commit.
- **delete-branch:** Remove an existing branch.
- **File Deletion Tracking:** Support tracking and committing deleted files.
- **Structured Metadata:** Store commit metadata using formats such as JSON or YAML.

## Conclusion

MiniGit demonstrates the fundamental principles behind version control systems through a simplified implementation of Git-like functionality in C++.

By implementing file snapshots, object storage, hashing, commit history, branching, and merging, the project provides practical insight into how version control systems manage and organize changes over time.

Although it is not intended for production use, MiniGit serves as a foundation for understanding version control internals and can be extended with more advanced features, improved persistence, and robust merge handling.

---

**Built with C++17**
