# DevOps Engineer – Local Development Environment Setup

## Project Overview

This project documents the process of setting up and configuring a local development environment for DevOps engineering.

The objective is to build a functional Linux-based workstation equipped with essential DevOps tools and utilities required for software development, version control, containerization, cloud interaction, infrastructure management, and automation.

Rather than focusing only on installing tools, this project emphasizes understanding their purpose, configuring them correctly, verifying their functionality, and documenting challenges encountered during the setup process.

The environment will serve as a foundation for subsequent hands-on DevOps projects and practical exercises.

## Project Objectives

The key objectives of this project are to:

- Set up a Linux-based development environment suitable for DevOps engineering.
- Install and configure essential development tools and utilities.
- Establish a Git and GitHub workflow for version control and project management.
- Install and verify Kubernetes command-line utilities.
- Configure cloud command-line tools for interacting with cloud platforms.
- Develop familiarity with Linux terminal operations and package management.
- Document installation procedures, configuration steps, troubleshooting experiences, and lessons learned.

## Environment and System Requirements

The development environment is based on Ubuntu Linux.

| Component | Description |
|---|---|
| Operating System | Ubuntu Linux |
| Terminal | Ubuntu Terminal |
| Code Editor | Visual Studio Code |
| Version Control | Git |
| Repository Hosting | GitHub |
| Kubernetes CLI | kubectl |
| Cloud CLI | AWS CLI |
| Shell | Bash |



## Tools and Technologies

The following tools form part of the development environment setup.

| Tool | Purpose |
|---|---|
| Ubuntu | Linux operating system and development environment |
| Git | Version control and source code management |
| GitHub | Remote repository hosting and collaboration |
| VS Code | Code editor and development workspace |
| kubectl | Command-line interface for managing Kubernetes clusters |
| AWS CLI | Command-line interaction with Amazon Web Services |
| Bash | Command-line operations and automation |

Additional tools may be introduced as the learning journey progresses.

## Installation and Configuration

### 1. Operating System Preparation

The first stage involved preparing the Linux environment and ensuring that the system was ready for development.

System updates:

```bash
sudo apt update
sudo apt upgrade -y
```

Verify the operating system:

```bash
lsb_release -a
```

Check system resources:

```bash
free -h
df -h
```

### 2. Git Installation and Configuration

Git is a distributed version control system used to track changes in files and collaborate on software projects.

Install Git:

```bash
sudo apt install git -y
```

Verify installation:

```bash
git --version
```

Configure Git:

```bash
git config --global user.name "Iriase_Abumen"
git config --global user.email "Iriaseabumen1@gmail.com"
```

Set the default branch:

```bash
git config --global init.defaultBranch main
```

Verify configuration:

```bash
git config --list
```

### 3. Visual Studio Code Setup

Visual Studio Code serves as the primary code editor for writing scripts, managing configuration files, and working with development projects.

Installation and configuration should be completed using the official VS Code installation instructions.

Official documentation: https://code.visualstudio.com/docs/setup/linux

### 4. Kubernetes CLI Installation

Kubernetes is a container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

The Kubernetes command-line interface, kubectl, allows users to interact with Kubernetes clusters.

Install kubectl using Snap:

```bash
sudo snap install kubectl --classic
```

**Important installation note:** The `--classic` flag is required for this Snap installation because kubectl needs classic confinement.

Verify installation:

```bash
kubectl version --client
```

Check available configuration:

```bash
kubectl config view
```

*Note: Installing kubectl provides the command-line client. It does not automatically create or connect to a Kubernetes cluster.*

### 5. AWS CLI Installation and Configuration

The AWS Command Line Interface (AWS CLI) allows users to interact with AWS services directly from the terminal.

It provides a way to manage cloud resources, execute commands, and automate cloud-related operations.

Verify installation:

```bash
aws --version
```

Configure AWS credentials when an authorized AWS account is available:

```bash
aws configure
```

This configuration typically requires:

- AWS Access Key ID
- AWS Secret Access Key
- Default AWS Region
- Default Output Format

**Security consideration:** AWS credentials and access keys should never be committed to a public GitHub repository.

Official documentation: https://docs.aws.amazon.com/cli/

## Verification and Testing

After installation, each tool should be tested to confirm that it is accessible and functioning correctly.

| Tool | Verification Command |
|---|---|
| Ubuntu | `lsb_release -a` |
| Git | `git --version` |
| VS Code | `code --version` |
| kubectl | `kubectl version --client` |
| AWS CLI | `aws --version` |

Successful execution of these commands confirms that the respective tools are available in the development environment.

## Challenges Encountered and Troubleshooting

During the environment setup, some installation and configuration challenges were encountered.

### kubectl Installation

**Challenge:**

During the installation of kubectl using Snap, I initially encountered an issue because I was unaware that the installation command required the `--classic` flag.

**Resolution:**

The installation was completed successfully using:

```bash
sudo snap install kubectl --classic
```

**Lesson learned:**

Different package managers and installation methods have specific permission and confinement requirements. Understanding these requirements is important when installing and configuring development tools on Linux.

Additional challenges and their resolutions will be documented as the project progresses.

## Lessons Learned

This project provided practical exposure to preparing a Linux-based development environment and understanding the foundational tools required for DevOps engineering.

Key takeaways include:

- Understanding Linux system preparation and package management.
- Installing and configuring Git for version control.
- Understanding the importance of Git configuration before working with remote repositories.
- Installing Kubernetes command-line utilities and understanding their purpose.
- Understanding how cloud command-line tools support infrastructure management.
- Troubleshooting installation issues by understanding the underlying cause rather than relying solely on repeated commands.
- Maintaining technical documentation throughout the implementation process.



