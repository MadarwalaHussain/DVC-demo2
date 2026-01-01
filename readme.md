# DVC (Data Version Control) Quick Start Guide

This guide demonstrates how to set up and use DVC (Data Version Control) alongside Git to version control your data files and machine learning models.

## What is DVC?

DVC is an open-source version control system for data science and machine learning projects. It works on top of Git to handle large files, datasets, and models while keeping your Git repository lightweight.

## Prerequisites

- Python installed on your system
- Git installed on your system
- Basic knowledge of Git commands

## Setup Instructions

### 1. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:
- **Windows**: `venv\Scripts\activate`
- **Linux/Mac**: `source venv/bin/activate`

### 2. Initialize Git Repository

```bash
git init
```

This initializes a new Git repository in your current directory.

### 3. Install DVC

```bash
pip install dvc
```

### 4. Initialize DVC

```bash
dvc init
```

This command:
- Creates `.dvc` directory for DVC configuration
- Sets up `.dvc/.gitignore`
- Adds DVC config files to Git

### 5. Commit DVC Initialization

```bash
git status
git commit -m "Initialize DVC"
```

## Working with Data Files

### Track Data Files with DVC

```bash
dvc add data/data_file.txt
```

This command:
- Moves the file to DVC cache
- Creates `data/data_file.txt.dvc` (metadata file)
- Adds the original file to `.gitignore`

### Commit DVC Tracked Files to Git

```bash
git add data/data_file.txt.dvc
git add data/.gitignore
git commit -m "Add data file to DVC"
```

**Important**: You commit the `.dvc` file (metadata) to Git, not the actual data file.

## Updating Data Files

### Make Changes to Your Data

After modifying `data/data_file.txt`, track the new version:

```bash
dvc add data/data_file.txt
```

### Commit the Updated Metadata

```bash
git add data/data_file.txt.dvc
git commit -m "Update data file"
```

## Version Control: Switching Between Versions

### Switch to a Previous Git Commit

```bash
git checkout <commit-hash>
```

Replace `<commit-hash>` with the actual commit hash from your Git history. Use `git log` to see available commits.

### Restore Data Files for That Version

```bash
dvc checkout
```

This command syncs your data files to match the `.dvc` metadata files in the current Git commit.

## Complete Workflow Example

```bash
# Initial setup
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
git init
pip install dvc
dvc init
git add .
git commit -m "Initialize project with DVC"

# Add and track data
dvc add data/data_file.txt
git add data/data_file.txt.dvc data/.gitignore
git commit -m "Track data file with DVC"

# Update data
# ... make changes to data/data_file.txt ...
dvc add data/data_file.txt
git add data/data_file.txt.dvc
git commit -m "Update data file - version 2"

# Switch to previous version
git log  # Find the commit hash you want
git checkout <previous-commit-hash>
dvc checkout  # Restore data files to match that commit
```

## Key Concepts

- **Git tracks**: Code, DVC metadata files (`.dvc`), and `.gitignore`
- **DVC tracks**: Large data files, models, and datasets
- **`.dvc` files**: Small metadata files that point to the actual data in DVC cache
- **DVC cache**: Local storage where DVC keeps all versions of your data

## Common Commands Summary

| Command | Purpose |
|---------|---------|
| `dvc add <file>` | Start tracking a file with DVC |
| `dvc checkout` | Restore data files to match current Git commit |
| `git checkout <commit>` | Switch to a different Git commit |
| `dvc push` | Upload data to remote storage (requires remote setup) |
| `dvc pull` | Download data from remote storage |

## Next Steps

- Set up remote storage (S3, Google Drive, SSH, etc.) with `dvc remote add`
- Use `dvc push` and `dvc pull` to sync data with your team
- Explore DVC pipelines for reproducible ML workflows

## Resources

- [DVC Documentation](https://dvc.org/doc)
- [DVC GitHub Repository](https://github.com/iterative/dvc)
- [DVC Get Started Guide](https://dvc.org/doc/start)

---

**Note**: Always commit your `.dvc` files and `.gitignore` to Git, but never commit the actual large data files to Git.