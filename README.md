# PracFlow – Practical Assignment Folder Generator

**Project Name:** PracFlow  
**Team Members:** Samin and Anirudh  
**Programming Language:** Python 3

---

## 1. Introduction

PracFlow is a Python-based command-line application that automatically creates standard folders and starter files for practical assignments.

The main purpose of this project is to reduce repetitive manual work when preparing practical assignment folders.

Instead of manually creating folders and files, users can execute a single command in the terminal, and PracFlow automatically generates the required structure.

## 2. Problem Statement

While working on practical assignments, students repeatedly create folders, Python files, README files and notes manually.

This process takes time and creates repetitive work.

PracFlow solves this problem by automating folder and starter-file creation through simple terminal commands.

## 3. Objectives

- Automate practical assignment folder creation.
- Generate standard starter files automatically.
- Reduce repetitive manual work.
- Provide a simple command-line interface.
- Prevent duplicate folder creation.
- Allow users to preview changes before creating files.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| argparse | Handles command-line arguments |
| pathlib | Manages folders and file paths |
| Python standard library | Provides built-in functionality |

No external Python libraries or database are required.

## 5. Features

### A. Create Command

Creates a practical assignment folder with three starter files.

### B. Dry-Run

Previews the folder and files that would be created without making actual changes.

### C. Verbose Mode

Displays detailed information about each file being created.

### D. List Command

Displays practical folders available in the selected directory.

### E. Duplicate Folder Protection

Checks whether a folder already exists and prevents duplicate creation.

### F. Input Validation

Checks that the user enters a valid folder name instead of an absolute or multi-level path.

### G. Error Handling

Handles operating-system-related errors during folder and file creation.

## 6. Project Structure

The project contains the following files:

PracFlow/
- pracflow.py
- PROJECT.md

Generated practical folders contain:

Practical1/
- README.md
- main.py
- notes.txt

### Description of Generated Files

**README.md:** Contains sections for Aim, Procedure and Output.

**main.py:** Contains starter Python code for the practical assignment.

**notes.txt:** Provides a place to write additional practical notes.

## 7. Working of the Project

1. The user enters a command in the terminal.
2. The argparse module reads and processes the command.
3. The program validates the folder name.
4. It checks whether the folder already exists.
5. If dry-run is enabled, it displays the planned files without creating them.
6. Otherwise, pathlib creates the practical folder.
7. A dictionary stores the filenames and their initial contents.
8. A for loop generates the three starter files.
9. The program displays a success or error message.

## 8. Commands to Execute the Project

### Display Help

```bash
python3 pracflow.py --help
```

### Create a Practical Folder

```bash
python3 pracflow.py create Practical1
```

## Research – Existing Tools and Comparative Study

Before developing PracFlow, we researched existing project-generation tools to understand how they automate folder and file creation.

### 1. Copier
Copier is a project-generation tool that creates projects using reusable templates. It can also update previously generated projects. We studied its features and compared its template-based approach with our requirements.

### 2. Cookiecutter
Cookiecutter is a tool that generates project structures using predefined templates and user configuration. During our testing, it asked 11 configuration questions but encountered a TypeError during its post-generation hook.

### 3. Yeoman
Yeoman is a project-scaffolding tool commonly used in web development. It helps developers generate application structures using generators.

### Research Findings

Our research showed that existing tools provide powerful template-based project generation. However, our requirement was a simpler solution specifically for practical assignments, where students repeatedly create the same three files.

### Research Gap

We identified the need for a lightweight command-line application that can automatically create practical assignment folders and starter files using a single command, without requiring complex configuration.

### Our Proposed Solution

To address this requirement, we developed PracFlow using Python. It generates three predefined files:

- `README.md` – Contains practical documentation sections.
- `main.py` – Contains starter Python code.
- `notes.txt` – Provides space for practical notes.

It also provides dry-run, verbose, folder-listing and duplicate-folder protection features.

**Conclusion:** Our research helped us understand existing project-generation approaches and develop a simpler tool focused on students' practical assignment workflow.
