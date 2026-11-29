# DevOps Study Notes --- Day 2

## Imran Teli: Decoding DevOps

### Section 2: Prerequisites Info & Setup \| Section 3: VM Setup

> **Purpose of these notes:** Build a clear foundation for DevOps,
> understand the tools used in the course, practise the setup on an
> Apple Silicon Mac, and prepare for internship and junior DevOps
> interviews.
>
> **Important course-alignment note:** These notes consolidate the
> Section 2 and Section 3 material discussed in this chat. They are
> structured study notes, not a verbatim transcript of Udemy lectures.
> Follow the instructor's exact software versions and demonstrations
> where they differ.

------------------------------------------------------------------------

# Contents

1.  Day 2 learning goals
2.  Section 2 --- Prerequisites Info & Setup
    -   DevOps environment
    -   Package managers
    -   Git and GitHub
    -   Java JDK and Maven
    -   Virtualization prerequisites
    -   Docker and Docker Hub
    -   SonarCloud
    -   AWS account and security
    -   How the tools fit together
3.  Section 3 --- VM Setup
    -   Virtualization fundamentals
    -   Hypervisors and virtual machines
    -   VM resources and installation
    -   VM networking
    -   SSH
    -   Vagrant
    -   Apple Silicon / M3 considerations
4.  Command reference
5.  Practical labs and checklists
6.  Interview questions with answers
7.  Scenario-based interview practice
8.  Quick revision sheet
9.  Self-assessment quiz
10. Glossary

------------------------------------------------------------------------

# 1. Day 2 Learning Goals

By the end of Day 2, you should be able to:

-   Explain why DevOps engineers need a prepared development
    environment.
-   Identify common DevOps tools and explain their purpose.
-   Distinguish Git from GitHub and Docker from Docker Hub.
-   Explain package managers and use basic Homebrew commands.
-   Understand the purpose of Java JDK and Maven in a build environment.
-   Explain virtualization, VMs and hypervisors.
-   Distinguish Type 1 and Type 2 hypervisors.
-   Explain NAT and bridged networking.
-   Connect to a Linux server using SSH.
-   Explain Vagrant, Vagrantfiles, boxes and provisioning.
-   Recognize Apple Silicon compatibility requirements.
-   Answer basic and scenario-based DevOps interview questions.

------------------------------------------------------------------------

# 2. Section 2 --- Prerequisites Info & Setup

## 2.1 What is a DevOps environment?

A **DevOps environment** is a collection of hardware, software, services
and configurations used to develop, test, build, deploy and monitor
applications.

A typical environment may include:

  -----------------------------------------------------------------------
  Area                    Example tools           Purpose
  ----------------------- ----------------------- -----------------------
  Operating system        Linux, macOS, Windows   Runs development and
                                                  server software

  Package management      Homebrew, APT,          Installs and manages
                          Chocolatey              software

  Version control         Git                     Tracks source-code
                                                  changes

  Code hosting            GitHub                  Hosts repositories and
                                                  supports collaboration

  Build tools             Maven                   Builds and manages Java
                                                  projects

  Containers              Docker                  Packages and runs
                                                  applications

  Image registry          Docker Hub              Stores and distributes
                                                  container images

  Code analysis           SonarCloud              Checks code quality and
                                                  security issues

  Cloud                   AWS                     Provides cloud
                                                  infrastructure

  Virtualization          VMware Fusion,          Runs virtual machines
                          VirtualBox              
  -----------------------------------------------------------------------

**Example workflow:** A developer writes an application, tracks changes
with Git, pushes code to GitHub, runs code analysis, builds a container
image and deploys the application to cloud infrastructure.

## 2.2 Package managers

A **package manager** is a tool that automates installing, updating,
configuring and removing software packages.

Instead of downloading and installing every application manually, a
developer can use terminal commands.

### A. Homebrew

**Homebrew** is a package manager commonly used on macOS. It makes it
easier to install and manage command-line tools and applications.

Examples:

``` bash
brew install git
brew install maven
brew install wget
```

Important commands:

  Command                    Purpose
  -------------------------- ----------------------------------------
  `brew --version`           Displays the Homebrew version
  `brew install package`     Installs a package
  `brew uninstall package`   Removes a package
  `brew update`              Updates Homebrew's package definitions
  `brew upgrade`             Upgrades installed packages
  `brew list`                Lists installed packages
  `brew info package`        Displays package information
  `brew doctor`              Checks for common Homebrew issues

**Why is Homebrew useful in DevOps?**

-   Installs tools from the command line.
-   Makes setting up a development machine easier.
-   Helps developers install consistent tool versions.
-   Can be used in scripts and setup documentation.

### B. Chocolatey

**Chocolatey** is a package manager for Windows. It automates software
installation and management.

Example PowerShell commands:

``` powershell
choco install git
choco install vscode
```

### Homebrew vs Chocolatey

  Homebrew                        Chocolatey
  ------------------------------- -------------------------------
  Commonly used on macOS          Used on Windows
  Command: `brew`                 Command: `choco`
  Installs and manages packages   Installs and manages packages

**Remember:** APT is another common package manager, especially on
Debian- and Ubuntu-based Linux systems.

Example:

``` bash
sudo apt update
sudo apt install git
```

## 2.3 Git and GitHub

### What is Git?

**Git** is a distributed version control system. It records changes to
files, allowing developers to review history, collaborate and restore
earlier versions.

Why Git is useful:

-   Tracks source-code changes.
-   Maintains project history.
-   Supports branches for separate work.
-   Helps teams collaborate.
-   Makes it possible to compare or restore versions.

### What is GitHub?

**GitHub** is an online platform for hosting Git repositories and
collaborating on software projects.

It provides features such as:

-   Remote repositories
-   Pull requests
-   Issues
-   Code reviews
-   GitHub Actions for automation

### Git vs GitHub

  -----------------------------------------------------------------------
  Git                                 GitHub
  ----------------------------------- -----------------------------------
  Version control software            Repository hosting and
                                      collaboration platform

  Can work locally                    Primarily provides online
                                      collaboration

  Tracks changes and commits          Hosts repositories and adds
                                      collaboration features

  Open-source tool                    Online service owned by GitHub
  -----------------------------------------------------------------------

### Essential Git commands

``` bash
# Create a Git repository
git init

# Copy an existing repository
git clone <repository-url>

# Check working-tree status
git status

# Stage changes
git add .

# Save staged changes
git commit -m "Add initial project"

# Upload commits to a remote repository
git push

# Download and integrate remote changes
git pull

# Show commit history
git log --oneline
```

**Important terms:**

-   Repository: A project and its tracked history.
-   Commit: A recorded set of changes.
-   Branch: An independent line of development.
-   Merge: Combines changes from different branches.
-   Remote: A reference to a repository hosted elsewhere.
-   Clone: Creates a local copy of a remote repository.

## 2.4 Java JDK and Maven

Some DevOps tools and applications are built using Java. A Java
development environment may therefore be required.

### What is JDK?

**JDK (Java Development Kit)** is a software development kit used to
develop Java applications. It includes tools such as the Java compiler
and runtime components.

Check whether Java is installed:

``` bash
java -version
javac -version
```

The `java` command launches Java applications. The `javac` command
compiles Java source code.

### What is Maven?

**Apache Maven** is a build automation and project management tool
commonly used for Java projects.

Maven can:

-   Compile source code.
-   Run tests.
-   Package applications.
-   Manage project dependencies.
-   Standardize build processes.

Check Maven:

``` bash
mvn -version
```

Common Maven commands:

``` bash
mvn clean
mvn compile
mvn test
mvn package
```

  Command         Purpose
  --------------- --------------------------------
  `mvn clean`     Removes generated build output
  `mvn compile`   Compiles source code
  `mvn test`      Runs tests
  `mvn package`   Packages the application

**JDK vs Maven:** JDK provides the Java development tools; Maven
automates the build and dependency-management process for a project.

## 2.5 Virtualization as a prerequisite

Virtualization is covered in more detail in Section 3.

**Virtualization** allows one physical computer to run multiple isolated
virtual computers. It is useful for learning Linux, testing server
configurations and creating reproducible environments.

Important terms:

-   Host machine: The physical computer.
-   Guest OS: The operating system running inside a VM.
-   Hypervisor: Software that creates and manages VMs.
-   VM: A virtual machine.
-   ISO: A disk-image file often used to install an operating system.
-   Snapshot: A saved state of a VM.

## 2.6 Docker and Docker Hub

### What is Docker?

**Docker** is a platform used to build, package and run applications in
containers.

A container packages an application and the dependencies needed to run
it, helping it behave consistently across supported environments.

### What is a Docker image?

A **Docker image** is a read-only template used to create containers. It
contains the application and the filesystem layers and configuration
needed to run it.

### What is a Docker container?

A **container** is an instance of an image. It is an isolated process
environment managed by the container engine.

### What is Docker Hub?

**Docker Hub** is a container image registry where users can store,
find, download and share container images.

Examples:

``` bash
# Download the NGINX image
docker pull nginx

# List local images
docker images

# List running containers
docker ps

# List all containers, including stopped ones
docker ps -a
```

### Image vs container vs Docker Hub

  Term               Meaning
  ------------------ --------------------------------------------------------
  Docker image       Template used to create a container
  Docker container   Created instance of an image
  Docker Hub         Registry for storing and sharing images
  Docker             Platform and tools for building and running containers

## 2.7 SonarCloud

**SonarCloud** (now part of the SonarQube Cloud product family) is a
cloud-based code analysis service that helps teams assess code quality
and security.

It can identify:

-   Bugs
-   Vulnerabilities
-   Code smells
-   Duplicated code
-   Maintainability issues

### What is a code smell?

A **code smell** is a sign that code may have a design or
maintainability problem. It does not necessarily mean the program is
currently broken.

### Bug vs vulnerability vs code smell

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Bug                                 A defect that can cause incorrect
                                      behaviour

  Vulnerability                       A weakness that may be exploited to
                                      compromise security

  Code smell                          A maintainability or design warning
  -----------------------------------------------------------------------

**Example workflow:** A developer pushes code to GitHub. An automated
pipeline runs an analysis tool. The report helps the team identify
problems before the application is released.

## 2.8 AWS account setup and security

### What is AWS?

**Amazon Web Services (AWS)** is a cloud computing platform that
provides services for computing, storage, databases, networking,
security and monitoring.

Instead of buying and maintaining all physical infrastructure,
organizations can use cloud resources.

### Important AWS services and terms

  Service or term   Purpose
  ----------------- ----------------------------------------------------
  AWS Account       Account used to access AWS services
  Root user         Original identity created with the AWS account
  IAM               Identity and Access Management
  IAM user          Identity with credentials and assigned permissions
  IAM role          Identity with permissions that can be assumed
  IAM policy        Document defining permissions
  MFA               Multi-Factor Authentication
  EC2               Virtual server service
  S3                Object storage service
  CloudWatch        Monitoring and observability
  SNS               Notification and messaging service

### Root user vs IAM user

**Root user:**

-   Created when an AWS account is registered.
-   Has broad, account-level privileges.
-   Should not be used for routine administration.
-   Should be protected with MFA.

**IAM user:**

-   Represents an identity created within an AWS account.
-   Can be assigned specific permissions.
-   May have long-term credentials.
-   Should receive only the permissions needed for its tasks.

**IAM role:** A role is an identity with permissions that can be assumed
by an authorized user, application or AWS service. Roles commonly
provide temporary credentials.

### What is IAM?

IAM stands for **Identity and Access Management**. It controls who can
access AWS resources and what actions they can perform.

### What is the principle of least privilege?

It means giving a user, application or service only the permissions
necessary to perform its assigned task.

### What is MFA?

**Multi-Factor Authentication** adds an extra verification factor beyond
a password.

A typical login may require:

1.  A password.
2.  A one-time code or approval from an authenticator or security
    device.

MFA makes account compromise more difficult if a password is stolen.

### What is an AWS billing alert?

A billing alert or budget notification informs you when spending or
estimated costs reach a configured threshold.

For example, you might configure a budget notification at a small amount
to help monitor your learning account.

**Important AWS cost precautions:**

-   Free Tier does not mean every service and usage level is free.
-   Check the pricing page before launching resources.
-   Monitor Billing and Cost Management.
-   Configure AWS Budgets and notifications.
-   Stop or delete resources when they are no longer required.
-   Check for persistent resources such as storage volumes, snapshots,
    static IP addresses and databases.
-   Never publish AWS access keys or secret credentials in GitHub.

### What are EC2, S3 and CloudWatch?

**EC2:** Provides virtual computing capacity in the cloud. An EC2
instance acts like a virtual server.

**S3:** Provides object storage for files, backups, images and other
data.

**CloudWatch:** Collects and monitors metrics and logs, and can trigger
alarms.

### What is SNS?

**Amazon Simple Notification Service (SNS)** is a managed messaging
service that can distribute notifications to subscribers through
supported protocols, including email and SMS.

### Billing alert example

A cost-monitoring workflow can be:

1.  Create an AWS budget.
2.  Set a budget amount.
3.  Configure notification thresholds.
4.  Add an email recipient.
5.  Confirm the notification subscription if required.
6.  Review costs regularly.

A budget notification is not necessarily an automatic spending cap. It
is a warning mechanism; do not rely on it to stop charges automatically.

------------------------------------------------------------------------

# 3. Section 3 --- VM Setup

## 3.1 What is virtualization?

**Virtualization** is a technology that creates virtual versions of
computing resources. It allows multiple virtual machines to run on one
physical computer.

For example, a MacBook can run macOS as its host operating system while
running an Ubuntu Linux VM as a guest.

### Why do DevOps engineers use virtualization?

1.  To practise Linux without replacing the main operating system.
2.  To test applications in isolated environments.
3.  To simulate servers.
4.  To practise networking and remote administration.
5.  To test different operating systems and configurations.
6.  To create repeatable development and testing environments.

### Example

A developer builds an application on a laptop. The production server
runs Ubuntu Linux. The developer can create an Ubuntu VM to practise
installing dependencies, configuring the server and deploying the
application before working with a real server.

## 3.2 Virtual machine architecture

A virtual machine has virtualized resources allocated by the hypervisor.

Common resources include:

-   Virtual CPU (vCPU)
-   Virtual memory (RAM)
-   Virtual disk
-   Virtual network adapter
-   Guest operating system

The physical computer supplies the underlying CPU, memory, storage and
network connection.

## 3.3 Important virtualization terminology

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  Host machine                        Physical computer that runs the
                                      virtualization software

  Host OS                             Operating system on the physical
                                      computer, in a hosted setup

  Guest OS                            Operating system installed inside a
                                      VM

  Hypervisor                          Software layer that creates and
                                      manages VMs

  VM                                  Virtual computer with allocated
                                      virtual resources

  ISO file                            Disk image commonly used to install
                                      an operating system

  Snapshot                            Saved point-in-time state of a VM

  vCPU                                Virtual processor allocated to a VM

  Virtual RAM                         Memory allocated to a VM

  Virtual disk                        Storage presented to a VM

  Provisioning                        Installing and configuring software
                                      in an environment
  -----------------------------------------------------------------------

## 3.4 Types of hypervisors

A **hypervisor** is software that creates, runs and manages virtual
machines.

### Type 1 --- Bare-metal hypervisor

A Type 1 hypervisor runs directly on the physical hardware.

Examples:

-   VMware ESXi
-   Microsoft Hyper-V in its bare-metal role

Characteristics:

-   Runs directly on hardware.
-   Common in server and data-centre environments.
-   Manages hardware resources for multiple VMs.

### Type 2 --- Hosted hypervisor

A Type 2 hypervisor runs as an application on an existing host operating
system.

Examples:

-   Oracle VirtualBox
-   VMware Fusion
-   VMware Workstation

Characteristics:

-   Runs on top of a host OS.
-   Convenient for desktop learning and testing.
-   Shares the host computer's resources.

### Type 1 vs Type 2

  Type 1                                              Type 2
  --------------------------------------------------- -----------------------------
  Runs directly on hardware                           Runs on a host OS
  Common in server environments                       Common on desktop computers
  No general-purpose host OS beneath the hypervisor   Uses the host OS
  Example: VMware ESXi                                Example: VMware Fusion

## 3.5 Manual VM setup

A general process for creating a Linux VM is:

1.  Choose a compatible Linux distribution.
2.  Download the correct ISO image.
3.  Install compatible virtualization software.
4.  Create a new VM.
5.  Allocate CPU and RAM.
6.  Create or select a virtual disk.
7.  Attach the ISO image.
8.  Start the VM.
9.  Follow the operating-system installation process.
10. Configure the network.
11. Update the guest operating system.
12. Test access through the VM console or SSH.

### Example learning VM configuration

  Setting            Example
  ------------------ ----------------
  Operating system   Ubuntu Server
  CPU                2 virtual CPUs
  RAM                2--4 GB
  Disk               20 GB
  Network            NAT initially

These are example values, not mandatory settings. Adjust them according
to the host computer's available resources and the requirements of the
guest OS.

## 3.6 VM networking

A VM needs network connectivity to communicate with the host, other
devices and the internet.

### A. NAT networking

**NAT (Network Address Translation)** allows a VM to access external
networks through the host's network connection.

Characteristics:

-   Often simple for beginner labs.
-   The VM commonly uses a private address behind the host's network
    translation.
-   Incoming connections may require port forwarding or additional
    configuration.

### B. Bridged networking

In bridged mode, the VM connects to the same physical network as the
host and generally receives its own address from that network.

Characteristics:

-   The VM can appear as a separate device on the local network.
-   Other devices may be able to connect to it.
-   Actual access depends on network policy, firewall rules and router
    configuration.

### NAT vs Bridged

  -----------------------------------------------------------------------
  NAT                                 Bridged
  ----------------------------------- -----------------------------------
  VM shares the host's external       VM appears as a separate device on
  network path                        the network

  Convenient for basic internet       Useful for direct local-network
  access                              access

  Inbound access may require port     Other devices can generally reach
  forwarding                          it if permitted

  Often simpler for beginners         Useful for network-service testing
  -----------------------------------------------------------------------

## 3.7 SSH --- Secure Shell

**SSH (Secure Shell)** is a network protocol that provides secure remote
access to another computer.

DevOps engineers use SSH to manage Linux servers without physically
accessing them.

Example:

``` bash
ssh username@192.168.1.100
```

Explanation:

-   `ssh` invokes the SSH client.
-   `username` is the account on the remote machine.
-   `192.168.1.100` is an example remote IP address.

### Common SSH uses

-   Remotely execute commands.
-   Administer Linux servers.
-   Troubleshoot services.
-   Transfer files securely with tools such as SCP.
-   Manage cloud virtual machines.

### Basic SSH troubleshooting

If an SSH connection fails, check:

1.  Is the remote VM or server running?
2.  Is the IP address correct?
3.  Is the SSH service running on the remote machine?
4.  Is the network reachable?
5.  Is the firewall allowing SSH traffic?
6.  Is the username correct?
7.  Are the password or SSH keys valid?
8.  Is the correct SSH port being used?

### SSH key authentication

SSH can use a key pair:

-   Private key: Kept secret by the user.
-   Public key: Added to the remote account's authorized keys.

Never share or upload a private SSH key.

## 3.8 What is Vagrant?

**Vagrant** is an open-source tool from HashiCorp that helps create and
manage reproducible development environments.

Instead of manually configuring every VM, a developer describes the
environment in a configuration file called a **Vagrantfile**.

Vagrant uses a provider to create and run the VM.

### Why use Vagrant?

Imagine a team of five developers. Each developer needs the same Ubuntu
environment.

Manual setup can lead to differences in:

-   Operating-system configuration.
-   Installed software.
-   Network settings.
-   Resource allocation.

With Vagrant, the team can share a Vagrantfile and recreate a similar
environment.

### Important Vagrant terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Vagrantfile                         Configuration file defining the
                                      development environment

  Box                                 Reusable base image used to create
                                      a VM

  Provider                            Software or platform that runs the
                                      VM

  Provisioner                         Tool or script that configures
                                      software inside the VM

  Vagrant Cloud                       Public registry and service for
                                      Vagrant boxes
  -----------------------------------------------------------------------

### Vagrant workflow

1.  Create a project directory.
2.  Initialize a Vagrant project.
3.  Select a compatible box.
4.  Configure the Vagrantfile.
5.  Start the VM.
6.  Vagrant uses the configured provider.
7.  Connect to the VM.
8.  Provision or configure software.
9.  Stop or destroy the VM when finished.

### Important Vagrant commands

  Command                 Purpose
  ----------------------- ---------------------------------
  `vagrant --version`     Shows installed Vagrant version
  `vagrant init`          Creates an initial Vagrantfile
  `vagrant up`            Creates and starts the VM
  `vagrant status`        Displays VM status
  `vagrant ssh`           Connects to the VM
  `vagrant halt`          Shuts down the VM
  `vagrant suspend`       Suspends the VM
  `vagrant resume`        Resumes a suspended VM
  `vagrant reload`        Restarts the VM
  `vagrant destroy`       Removes the managed VM
  `vagrant box list`      Lists downloaded boxes
  `vagrant plugin list`   Lists installed Vagrant plugins

### Example Vagrant project

Create a directory:

``` bash
mkdir devops-vm
cd devops-vm
```

Initialize a Vagrantfile:

``` bash
vagrant init
```

A simple illustrative Vagrantfile:

``` ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  config.vm.hostname = "devops-server"

  config.vm.network "private_network",
    ip: "192.168.56.10"
end
```

**Compatibility note:** This is an illustrative configuration. The
selected box and provider must support the host architecture. A box
intended for x86-64 may not work on an ARM64 Mac.

Start and inspect the environment:

``` bash
vagrant up
vagrant status
```

Connect:

``` bash
vagrant ssh
```

Shut down:

``` bash
vagrant halt
```

Delete the managed VM:

``` bash
vagrant destroy
```

**Warning:** Destroying a VM removes that VM and may delete data stored
only on its virtual disk. Back up important work first.

## 3.9 Vagrantfile explained

Consider:

``` ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "devops-server"
  config.vm.network "private_network",
    ip: "192.168.56.10"
end
```

  Line                       Explanation
  -------------------------- -----------------------------------------
  `Vagrant.configure("2")`   Uses Vagrant configuration version 2
  `config.vm.box`            Selects the base box
  `config.vm.hostname`       Sets the guest hostname
  `config.vm.network`        Configures VM networking
  `private_network`          Requests a private network interface
  `ip`                       Specifies an example private IP address

The actual IP range and provider networking support must be checked for
the local environment.

## 3.10 Manual setup vs Vagrant

  -----------------------------------------------------------------------
  Manual VM setup                     Vagrant
  ----------------------------------- -----------------------------------
  VM configured through a graphical   Environment described in a
  interface or manual steps           Vagrantfile

  Repeating setup takes time          Setup can be repeated with commands

  Easy for beginners to understand VM Useful for consistent team
  concepts                            environments

  More manual configuration           More automation and repeatability
  -----------------------------------------------------------------------

## 3.11 MacBook M3 / Apple Silicon considerations

Apple M3 is based on the ARM64 architecture.

Check the architecture:

``` bash
uname -m
```

Expected output on an Apple Silicon Mac:

``` text
arm64
```

### Why architecture matters

Operating-system images and VM boxes are built for specific CPU
architectures.

Common architecture names:

-   `arm64` / `aarch64`: 64-bit ARM.
-   `x86_64` / `amd64`: 64-bit Intel/AMD architecture.

An x86-64 VM image is not automatically interchangeable with an ARM64
image.

### Practical considerations for an M3 Mac

-   Select an ARM64-compatible Linux image where possible.
-   Use virtualization software that supports Apple Silicon.
-   Check that the Vagrant provider supports your Mac and chosen guest
    image.
-   Check the architecture of the selected Vagrant box before starting
    the VM.
-   Follow the course's Apple Silicon-specific setup instructions where
    applicable.

### Useful checks

``` bash
uname -m
```

``` bash
brew --version
```

``` bash
vagrant --version
```

``` bash
vagrant plugin list
```

**Note:** VMware Fusion, VirtualBox and other virtualization products
have different provider and guest-architecture support. Do not assume
that an installation procedure for an Intel Mac will work unchanged on
an M3 Mac.

------------------------------------------------------------------------

# 4. Command Reference

## Homebrew

``` bash
brew --version
brew update
brew upgrade
brew install git
brew list
brew info git
brew doctor
```

## Git

``` bash
git --version
git init
git clone <repository-url>
git status
git add .
git commit -m "message"
git push
git pull
git log --oneline
```

## Java and Maven

``` bash
java -version
javac -version
mvn -version
mvn clean
mvn compile
mvn test
mvn package
```

## Docker

``` bash
docker --version
docker pull nginx
docker images
docker ps
docker ps -a
```

## Linux package management

``` bash
sudo apt update
sudo apt upgrade
sudo apt install git
```

## SSH

``` bash
ssh username@server-ip
```

## Vagrant

``` bash
vagrant --version
vagrant init
vagrant up
vagrant status
vagrant ssh
vagrant halt
vagrant suspend
vagrant resume
vagrant reload
vagrant box list
vagrant destroy
```

------------------------------------------------------------------------

# 5. Practical Labs and Checklists

## Lab 1 --- Prepare your development environment

-   [ ] Check the Mac architecture using `uname -m`.
-   [ ] Check Homebrew using `brew --version`.
-   [ ] Check Git using `git --version`.
-   [ ] Check Java using `java -version`.
-   [ ] Check Maven using `mvn -version`.
-   [ ] Understand why Chocolatey is used on Windows.
-   [ ] Create or verify a GitHub account.
-   [ ] Understand the purpose of Docker Hub.
-   [ ] Understand the purpose of SonarCloud.
-   [ ] Review AWS account security requirements.

## Lab 2 --- Understand AWS security

-   [ ] Identify the root user and IAM.
-   [ ] Understand IAM users, roles and policies.
-   [ ] Enable MFA on the root user.
-   [ ] Understand least privilege.
-   [ ] Review AWS Budgets and billing notifications.
-   [ ] Learn how to check for running resources.
-   [ ] Never share AWS credentials or secret keys.

## Lab 3 --- Understand VM setup

-   [ ] Explain host and guest operating systems.
-   [ ] Explain Type 1 and Type 2 hypervisors.
-   [ ] Identify an ARM64-compatible Linux image.
-   [ ] Understand CPU, RAM and disk allocation.
-   [ ] Explain NAT and bridged networking.
-   [ ] Explain how SSH works.

## Lab 4 --- Vagrant basics

-   [ ] Check whether Vagrant is installed.
-   [ ] Understand what a Vagrant box is.
-   [ ] Understand the purpose of a Vagrantfile.
-   [ ] Create a practice project directory.
-   [ ] Initialize a Vagrant project.
-   [ ] Review the selected box's architecture and provider
    compatibility.
-   [ ] Start a compatible test VM if your provider is configured.
-   [ ] Check VM status.
-   [ ] Connect using SSH.
-   [ ] Shut down the VM.
-   [ ] Destroy the test VM after backing up anything important.

------------------------------------------------------------------------

# 6. Interview Questions and Answers

## Section 2 --- Prerequisites and Tools

### Q1. What is DevOps?

DevOps is a combination of practices, culture and tools that improves
collaboration between software development and IT operations. Its goal
is to deliver software more reliably and frequently through automation,
continuous integration, continuous delivery and monitoring.

### Q2. What is a package manager?

A package manager is a tool that automates the installation, updating
and removal of software packages.

Examples include Homebrew, Chocolatey and APT.

### Q3. What is Homebrew?

Homebrew is a package manager for macOS that allows users to install and
manage software using terminal commands.

### Q4. What is the difference between Homebrew and Chocolatey?

Homebrew is commonly used on macOS, while Chocolatey is used on Windows.
Both automate software package management.

### Q5. What is Git?

Git is a distributed version control system used to track changes in
source code and collaborate with other developers.

### Q6. What is the difference between Git and GitHub?

Git is the version control tool. GitHub is an online platform that hosts
Git repositories and provides collaboration features such as pull
requests, issues and code reviews.

### Q7. What is a Git commit?

A commit is a recorded set of changes in a Git repository. It creates a
point in the project's history.

### Q8. What is the JDK?

The Java Development Kit is a collection of tools used to develop Java
applications. It includes the Java compiler and other development
utilities.

### Q9. What is Maven?

Maven is a Java build automation and project management tool. It helps
compile code, run tests, manage dependencies and package applications.

### Q10. What is Docker?

Docker is a platform used to build, package and run applications in
containers.

### Q11. What is the difference between a Docker image and a container?

An image is a read-only template. A container is an instance of that
image running as an isolated process environment.

### Q12. What is Docker Hub?

Docker Hub is a registry used to store, share and download Docker
images.

### Q13. What is SonarCloud?

SonarCloud is a cloud-based code analysis service that identifies
code-quality and security issues such as bugs, vulnerabilities and code
smells.

### Q14. What is a code smell?

A code smell is a warning sign of potentially poor code design or
maintainability. It does not necessarily indicate a functional bug.

### Q15. What is AWS?

AWS is a cloud computing platform that provides services such as virtual
servers, object storage, databases, networking and monitoring.

### Q16. What is IAM?

IAM stands for Identity and Access Management. It controls access to AWS
resources through identities, roles and permission policies.

### Q17. What is the difference between an IAM user and an IAM role?

An IAM user is an identity that can have long-term credentials. An IAM
role is an identity with permissions that can be assumed by an
authorized principal, commonly providing temporary credentials.

### Q18. Why should we avoid using the AWS root user for everyday tasks?

The root user has broad account-level privileges. Using appropriately
restricted IAM identities reduces the risk of accidental or unauthorized
changes.

### Q19. What is MFA?

Multi-Factor Authentication adds another verification factor beyond a
password, improving account security.

### Q20. What is EC2?

Amazon EC2 provides virtual computing capacity in AWS. It allows users
to run virtual servers called instances.

### Q21. What is S3?

Amazon S3 is an object storage service used to store and retrieve data
such as images, backups and files.

### Q22. What is CloudWatch?

Amazon CloudWatch monitors AWS resources and applications using metrics,
logs and alarms.

### Q23. What is SNS?

Amazon Simple Notification Service is a managed messaging service that
distributes notifications to subscribers.

### Q24. Why configure AWS budgets?

AWS Budgets helps monitor costs and usage and can send notifications
when configured thresholds are reached.

------------------------------------------------------------------------

## Section 3 --- Virtualization and Vagrant

### Q25. What is virtualization?

Virtualization is a technology that allows multiple virtual computing
environments to run on one physical machine.

### Q26. What is a virtual machine?

A virtual machine is a software-based computer with allocated virtual
resources such as CPU, memory, storage and networking. It runs its own
guest operating system.

### Q27. What is a hypervisor?

A hypervisor is software that creates, runs and manages virtual
machines.

### Q28. What are the two types of hypervisors?

-   Type 1: Runs directly on physical hardware.
-   Type 2: Runs on top of a host operating system.

### Q29. What is the difference between a host OS and a guest OS?

The host OS runs on the physical computer, while the guest OS runs
inside a virtual machine.

### Q30. What is an ISO file?

An ISO file is a disk-image file commonly used as installation media for
an operating system.

### Q31. What is a VM snapshot?

A snapshot captures a VM's state at a particular point in time so it can
be restored later, subject to the hypervisor's snapshot capabilities.

### Q32. Why do DevOps engineers use VMs?

They use VMs to create isolated environments, test applications,
practise Linux administration, simulate servers and reproduce
development setups.

### Q33. What is NAT networking?

NAT allows a VM to access external networks through the host's network
connection. Incoming connections may require port forwarding or
additional configuration.

### Q34. What is bridged networking?

Bridged networking connects a VM to the same physical network as the
host, allowing it to appear as a separate device on that network.

### Q35. What is SSH?

SSH is a secure network protocol used to access and manage remote
computers through an encrypted connection.

### Q36. What is Vagrant?

Vagrant is a tool that automates the creation and management of
reproducible development environments.

### Q37. What is a Vagrantfile?

A Vagrantfile is a configuration file that defines a Vagrant
environment, including its base box, networking and other VM settings.

### Q38. What is a Vagrant box?

A Vagrant box is a reusable base image used to create virtual machines.

### Q39. What is a Vagrant provider?

A provider is the underlying software or platform that Vagrant uses to
create and run virtual machines.

### Q40. What is provisioning in Vagrant?

Provisioning is the process of automatically installing and configuring
software inside a VM using scripts or configuration-management tools.

### Q41. What is the purpose of `vagrant up`?

It creates and starts the VM according to the Vagrantfile and the
configured provider.

### Q42. What is the difference between `vagrant halt` and `vagrant destroy`?

`vagrant halt` shuts down the VM while keeping it available for later
use. `vagrant destroy` removes the managed VM.

### Q43. What is the difference between Vagrant and VirtualBox?

Vagrant automates VM creation and configuration. VirtualBox is a
virtualization provider that runs VMs. Vagrant can use compatible
providers to manage environments.

### Q44. Why is ARM64 compatibility important on an M3 Mac?

The M3 processor uses ARM64 architecture. VM images and boxes must
support the host and guest architecture. An x86-64 image may not run
natively in an ARM64 virtualization environment.

------------------------------------------------------------------------

# 7. Scenario-Based Interview Questions

### Q45. Your AWS bill suddenly increases. What would you do?

1.  Open AWS Billing and Cost Management.
2.  Review cost breakdowns and usage.
3.  Identify the services and resources generating charges.
4.  Check whether resources are still needed.
5.  Stop or delete unnecessary resources carefully.
6.  Review budgets and notifications to improve cost monitoring.

### Q46. A developer accidentally deletes source code. How can you recover it?

Check Git history, commits, branches and remote repositories. If the
changes were committed or pushed, they can often be restored from the
repository history.

### Q47. Your application works on your laptop but not on another developer's machine. Why?

Possible reasons include different software versions, missing
dependencies, environment variables, operating-system differences and
configuration problems. A reproducible environment using containers or
VMs can reduce these differences.

### Q48. A VM is running slowly. What would you check?

-   CPU allocation and host CPU usage.
-   RAM allocation and memory pressure.
-   Available disk space.
-   Guest operating-system processes.
-   Host background processes.
-   VM disk and network performance.

### Q49. You need the same Linux development environment for five developers. What would you use?

I would use a shared Vagrantfile and a compatible provider, or another
reproducible environment approach. This helps the team create consistent
environments.

### Q50. You cannot SSH into a VM. How would you troubleshoot it?

Check whether the VM is running, verify the IP address, confirm that the
SSH service is active, test network connectivity, inspect firewall rules
and verify the username and authentication method.

### Q51. Your code contains a security vulnerability. What would you do?

Review the analysis report, understand the severity and impact, fix the
issue, run the tests and repeat the code analysis before releasing the
change.

### Q52. Why would you use a VM instead of installing Linux directly on your laptop?

A VM provides an isolated environment without replacing the host
operating system. It is useful for learning, testing and safely
experimenting with server configurations.

------------------------------------------------------------------------

# 8. Quick Revision Sheet

  -----------------------------------------------------------------------
  Topic                               Remember this
  ----------------------------------- -----------------------------------
  DevOps                              Development and Operations
                                      collaboration, automation and
                                      continuous delivery

  Package manager                     Installs and manages software

  Homebrew                            Package manager for macOS

  Chocolatey                          Package manager for Windows

  APT                                 Package manager for
                                      Debian/Ubuntu-based Linux

  Git                                 Distributed version control

  GitHub                              Git repository hosting and
                                      collaboration

  JDK                                 Java development toolkit

  Maven                               Java build automation and
                                      dependency management

  Docker                              Builds and runs containers

  Image                               Template for creating containers

  Container                           Instance of an image

  Docker Hub                          Container image registry

  SonarCloud                          Code quality and security analysis

  AWS                                 Cloud computing platform

  IAM                                 Identity and access management

  MFA                                 Additional authentication factor

  EC2                                 Cloud virtual server

  S3                                  Object storage

  CloudWatch                          Monitoring and observability

  Virtualization                      Creates virtual computing
                                      environments

  VM                                  Virtual computer

  Hypervisor                          Creates and manages VMs

  Type 1                              Bare-metal hypervisor

  Type 2                              Hosted hypervisor

  NAT                                 VM accesses external networks
                                      through host networking

  Bridged                             VM connects as a separate device on
                                      the network

  SSH                                 Secure remote access

  Vagrant                             Automates development environments

  Vagrantfile                         Vagrant environment configuration

  Box                                 Reusable VM base image

  Provisioning                        Automated environment configuration
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 9. Self-Assessment Quiz

Try answering these questions without looking at the notes.

1.  What is the difference between Git and GitHub?
2.  What is the difference between Homebrew and Chocolatey?
3.  What is the purpose of Maven?
4.  What is the difference between a Docker image and a container?
5.  What is Docker Hub?
6.  What is the difference between a bug and a vulnerability?
7.  Why should the AWS root user not be used for everyday tasks?
8.  What is the purpose of IAM?
9.  What is MFA?
10. What is virtualization?
11. What is the difference between Type 1 and Type 2 hypervisors?
12. What is the difference between NAT and bridged networking?
13. What is SSH?
14. What is Vagrant?
15. What is a Vagrantfile?
16. What is a Vagrant box?
17. What is the difference between `vagrant halt` and `vagrant destroy`?
18. Why must an M3 Mac user check ARM64 compatibility?

## Answer key

1.  Git is version control software; GitHub hosts Git repositories and
    supports collaboration.
2.  Homebrew is commonly used on macOS; Chocolatey is used on Windows.
3.  Maven automates Java project builds and dependency management.
4.  An image is a template; a container is an instance of that image.
5.  Docker Hub is a registry for storing and sharing container images.
6.  A bug causes incorrect behaviour; a vulnerability is a weakness that
    can be exploited.
7.  It has broad account-level privileges, so everyday use increases
    risk.
8.  IAM manages identities and permissions for AWS resources.
9.  MFA adds another verification factor beyond a password.
10. Virtualization creates virtual computing environments on physical
    hardware.
11. Type 1 runs directly on hardware; Type 2 runs on a host OS.
12. NAT shares the host's network path; bridged networking makes the VM
    a separate network device.
13. SSH is a secure protocol for remote access.
14. Vagrant automates reproducible development environments.
15. A Vagrantfile defines the environment configuration.
16. A box is a reusable base image.
17. `halt` shuts down the VM; `destroy` removes it.
18. The M3 uses ARM64, so guest images and VM boxes must support the
    required architecture.

------------------------------------------------------------------------

# 10. Glossary

  -----------------------------------------------------------------------
  Term                                Full form / explanation
  ----------------------------------- -----------------------------------
  DevOps                              Development and Operations

  VM                                  Virtual Machine

  OS                                  Operating System

  ISO                                 Optical disc image format commonly
                                      used for OS installation media

  CPU                                 Central Processing Unit

  RAM                                 Random Access Memory

  vCPU                                Virtual Central Processing Unit

  SSH                                 Secure Shell

  NAT                                 Network Address Translation

  IAM                                 Identity and Access Management

  MFA                                 Multi-Factor Authentication

  EC2                                 Elastic Compute Cloud

  S3                                  Simple Storage Service

  SNS                                 Simple Notification Service

  JDK                                 Java Development Kit

  ARM64                               64-bit ARM architecture

  x86-64                              64-bit x86 architecture
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Day 2 Completion Checklist

Before considering Day 2 complete, confirm that you can:

-   [ ] Explain every major tool from Section 2.
-   [ ] Explain Git, GitHub, Docker and Docker Hub without confusing
    them.
-   [ ] Explain AWS IAM, root-user security and MFA.
-   [ ] Explain virtualization and hypervisors.
-   [ ] Compare Type 1 and Type 2 hypervisors.
-   [ ] Compare NAT and bridged networking.
-   [ ] Explain SSH and its purpose.
-   [ ] Explain Vagrant, boxes, providers and provisioning.
-   [ ] Explain the basic Vagrant commands.
-   [ ] Understand ARM64 compatibility on your M3 Mac.
-   [ ] Answer the interview questions aloud.
-   [ ] Complete the practical exercises that are compatible with your
    machine.

## Final advice

Do not try to memorize every command without understanding it. For each
DevOps tool, learn:

1.  **What it is** --- definition.
2.  **Why it is used** --- real-world purpose.
3.  **How it works** --- basic working principle.
4.  **How to use it** --- practical commands.
5.  **When to use it** --- interview or workplace scenario.

**Day 2 is complete when you can explain the concepts and demonstrate
the basic commands, not merely when you finish watching the lectures.**
