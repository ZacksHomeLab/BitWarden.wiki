Hello!

This page will demonstrate the high-level steps for each chapter. 

# Chapter 1: Deploy Virtual Machine
## System Requirements
* Operating System: Ubuntu LTS 22.04
* HDD: 50GB
* RAM: 4GB
* CPU Cores: 2 (1 after performing all the needed updates/configurations)
## High Level Steps:
* Deploy Virtual Machine. (This step varies by organization. We use VMWare ESXI but in this example, I'll be deploying the virtual machine in Hyper-V so most of anyone can follow said instructions).

# Chapter 2: Operating System Setup
## High Level Steps:
Follow your organization's setup process for new VMs or follow the instructions in this chapter.
* Install Ubuntu 22.04.1 LTS
* * Power-On Virtual Machine
* * Select Language
* * Installer Update Available
* * Keyboard Selection
* * Type of Install
* * Network Connections
* * Configure Proxy
* * Configure Ubuntu Archive Mirror
* * Guided Storage Configuration
* * Storage Configuration
* * Profile Setup
* * SSH Setup
* * Third-Party Drivers
* * Installation Time
* Configure Operating System
* * Set the Root Password
* * Upgrade / Update Packages
* * Enable UFW
* * Enable SSH
* * Install Required Packages for Operating System
* * Set hostname
* * Set Timezone
* * Configure SSH
* * Join Active Directory
* * Add Active Directory Groups to Sudoers
* Proceed to Chapter 3

# Chapter 3: BitWarden Application Setup
## High-Level Steps:
* Configure On-Premises DNS
* Install Docker & Docker Compose
* Create BitWarden Service Account
* Configure Firewall for HTTP & HTTPS
* SSL Configuration (Let's Encrypt W/ ACME Challenger)
* Create BitWarden Account & Organization
* Retrieve Installation ID & Installation Key
* Install BitWarden
* Update SSL Settings in BitWarden's Configuration File
* Copy SSL Certificate to BitWarden's Environment
* Initialize BitWarden
* Enable SMTP
* Create Self-Hosted BitWarden Account
* Promote Self-Hosted BitWarden Account to Admin
* Verify Self-Hosted BitWarden Account's Email
* Import Organization's License File
* Proceed to Chapter 4

# Chapter 4: BitWarden Maintenance
## High-Level Steps:
* How-To Automate SSL Renewal
* How-To Automate Backups
* How-To Automate Software Updates/Upgrades
* How-To Restore from Backups

# Chapter 5: Admin Training
I'll need to adjust my documentation, but this should be here soon.

# Chapter 6: User Training
I'll need to adjust my documentation, but this should be here soon.