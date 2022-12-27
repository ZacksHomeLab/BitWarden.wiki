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

# Step 1. Install Ubuntu 22.04.1 LTS
## Step 1a. Power-On Virtual Machine
* Connect to your newly created Virtual Machine from Chapter 1

![image](https://user-images.githubusercontent.com/107972707/209595339-a2a3cfa9-5a0c-4f8a-86d1-f69f11fe2297.png)

* Start your VM

![image](https://user-images.githubusercontent.com/107972707/209595346-8f0f0515-139a-481a-94e5-809882e0db43.png)

* Upon Start, select Try or Install Ubuntu Server

## Step 1b. Select Language
* Select English (or choose your native language)

![image](https://user-images.githubusercontent.com/107972707/209595457-dfa67ff5-d92f-44b7-8e69-fe9313eef1e2.png)

## Step 1c. Installer Update Available
* Select Continue without updating
![image](https://user-images.githubusercontent.com/107972707/209595503-be658788-77c9-4bcc-8b0b-cc3f55df27c1.png)

## Step 1d. Keyboard Selection
* Leave the defaults
* Select Done

![image](https://user-images.githubusercontent.com/107972707/209595528-9c30ee36-32d2-42ac-8740-a5c0324052d5.png)

## Step 1e. Type of Install
* This varies by organization. I personally select Ubuntu Server
* Click Done

![image](https://user-images.githubusercontent.com/107972707/209595564-c84dd7a9-24de-4c36-931c-576a3a84b32a.png)

## Step 1f. Network Connections
* Set a static IP for your server by changing eth0 to Edit IPv4

![image](https://user-images.githubusercontent.com/107972707/209595614-f7aa338e-49e0-47cb-925d-b003c7993dad.png)

* Set IPv4 Method to Manual

![image](https://user-images.githubusercontent.com/107972707/209595624-b516f30a-9345-485e-bf3b-9023a3d60c53.png)

* (My home network doesn't have VLANs configured yet so don't judge my 1 VLAN usage)
* Example of Static IP setup (Note, my DNS Server is the IP of my Domain Controller, this will vary by organization and it's definitely recommended to have more than 1 DNS server):

![image](https://user-images.githubusercontent.com/107972707/209595677-28ceb19b-2736-4209-b488-8f36585fb68e.png)

* Click Done

![image](https://user-images.githubusercontent.com/107972707/209595687-72dfd447-8f65-4a6b-9bf5-1b6bca36732c.png)

## Step 1g. Configure Proxy
* I don't have a Proxy on my home network. You may have one in your organization. Update this value accordingly.

![image](https://user-images.githubusercontent.com/107972707/209595727-39cfda7f-6896-4cea-a361-b644a63e989e.png)

## Step 1h. Configure Ubuntu Archive Mirror
* I leave this as default
* Click Done

![image](https://user-images.githubusercontent.com/107972707/209595745-fb6b1f5f-7230-469a-b806-41bd73a373e4.png)

## Step 1i. Guided Storage Configuration
* This will vary by organization. I'm not using a LVM group in this demonstration, so I'll be unchecking Set up this disk as an LVM group.

![image](https://user-images.githubusercontent.com/107972707/209595800-4265b05e-f949-4a41-a414-040b796ca40c.png)

## Step 1j. Storage Configuration
* I leave this as default. Click Done

![image](https://user-images.githubusercontent.com/107972707/209595834-d75cf7fa-268d-4997-a1d7-849792df136c.png)

* Click Continue to erase your disk

![image](https://user-images.githubusercontent.com/107972707/209595844-bf9b8316-ef83-4f22-ab4a-1b06fc1a40a2.png)

## Step 1k. Profile Setup
* This will vary by organization.
* Create a name for your account. I typically choose administrator
* Your Server's name: Input the name of your server baserd on your policies in your organization. For my example, I'll be using zhlbitwarden01.
* Input your account's username: I typically create an administrator account
* Click Done

![image](https://user-images.githubusercontent.com/107972707/209595932-3ca55c47-391b-4c38-b8c5-13f2f18ece34.png)

## Step 1l. SSH Setup
* Select Install OpenSSH Server
* If you use SSH identities, import these now. I personally do not on my home network. 
* Click Done

![image](https://user-images.githubusercontent.com/107972707/209596036-57006c5c-40f2-4d5c-be91-adcd59256975.png)

## Step 1m. Third-Party Drivers
* If you're using a VM, more than likely this will return nothing. 
* Click Continue

## Step 1n. Featured Server Snaps
* We'll install our snaps later. Click Done

## Step 1o. Installation Time
* Click Reboot now once install has finished.
* For VMWare ESXI, you may need to manually dismount the ISO from the VM in vCenter.
* For Hyper-V it will say it failed as well but it actually ejects it. Just press Enter.
* Proceed to Step 2. 

# Step 2. Configure Operating System
* This will vary by organization as you would typically have your own procedure for configuring an Operating System. However, if you're following along, this is how I provision my home servers. (I plan on learning to automate Linux installs in 2023, don't judge this manual process, thanks!)

## Step 2a. Set Root Password
* Type the following command to switch to root:
`sudo -i`
* Set root's password:
`passwd root`

## Step 2b. Upgrade / Update Packages
* Let's upgrade/update our OS: `sudo apt-get -y upgrade && sudo apt-get -y update`
* Restart all services and click Ok

![image](https://user-images.githubusercontent.com/107972707/209596385-2a0179d5-7cec-4433-9d19-2cb2be278e1d.png)

## Step 2c. Enable UFW
* I personally use UFW to manage my OSes firewall. Type the following to enable UFW:

`sudo ufw enable`
* Verify the status of UFW by running the following: 

`sudo ufw status verbose`
* The output should be something like:

![image](https://user-images.githubusercontent.com/107972707/209596610-8f186390-1423-43c9-9379-3b738c12305c.png)

## Step 2d. Enable SSH
* Adjust this firewall rule to match your network. Since I only use the 1 VLAN, my SSH firewall rule would look like this (in organizations, you may have a dedicated jump box for SSH'ing, this is just an example for my home network):

`sudo ufw allow from 192.168.1.0/24 proto tcp to any port 22`

* Reload the firewall:

`sudo ufw reload`

* Enable SSH on boot:

`sudo systemctl enable ssh`

* NOTE: if you are using Hyper-V, you will get Buffer I/O errors as the VM thinks we have a Floppy Disk attached to our VM. To fix the buffer I/o Errors, do the following:
* * Verify the VM thinks it has a floppy disk attached to it:

`sudo lsmod | grep -i floppy`

![image](https://user-images.githubusercontent.com/107972707/209596863-43cb0288-3e7c-4591-87e4-36870c198c65.png)

* * Open the following file (it should be empty as we're creating a file): 

`sudo nano /etc/modprobe.d/my-blacklist.conf`
* * Add the following line to the file and save it:

`blacklist floppy`

![image](https://user-images.githubusercontent.com/107972707/209596830-063ed527-7b22-4534-9118-b30e0fae2381.png)

* * Remove the Floppy from the OS:

`sudo rmmod floppy`

* * Try enabling SSH again

`sudo systemctl enable ssh`

* At this point, the instructions assume you are ssh'ing into the server rather than viewing it through your hypervisor. 

## Step 2e. Install Required Packages for Operating System
* These are subjective packages that I use for my OS deployments. I will be using Active Directory for managing my server, so that's what a lot of these packages are. 
* List of Packages:

| Package Name      | Description |
| :---        | :---    |
| NTP      | NTP is an Internet protocol used to synchronize the clocks of computers to some time reference. |
| realmd | AD Setup) Allows callers to configure network authentication and domain membership in a standard way.        |
| libnss-sss | (AD Setup) Provides a set of daemons to manage access to remote directories and authentication mechanisms.        |
| libpam-sss | (AD Setup) Pam module for the System Security Services Daemon. |
| sssd | (AD Setup) Provides a set of daemons to manage access to remote directories and authentication mechanisms. |
| sssd-tools | (AD Setup) Userspace tools for use with the SSSD |
| adcli |  (AD Setup) A command line tool that can perform actions in an Active Directory domain. |
| samba-common-bin | (AD Setup) "Samba is an implementation of the SMB/CIFS protocol for Unix systems, providing support for cross-platform file sharing with Microsoft Windows, OS X, and other Unix systems. Samba can also function as a domain controller or member server in both NT4-style and Active Directory domains." |
| oddjob | (AD Setup) "The oddjobd service receives requests to do things over the D-Bus system bus. Depending on whether or not the requesting user is authorized to have oddjobd do what it asked, the daemon will spawn a helper process to actually do the work. When the helper exits, oddjobd collects its output and exit status and sends them back to the original requester." |
| oddjob-mkhomedir | (AD Setup) "This package provides the pam_oddjob_mkhomedir.so library, which the authconfig command uses to create home directories." Without it, LDAP users will have incorrect /home permissions upon folder creation. |
| packagekit | (AD Setup) "PackageKit is a system designed to make installing and updating software on your computer easier." In other words, it helps with package installs for AD accounts. |

* Install the above packages:

`sudo apt-get -y install ntp realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`
