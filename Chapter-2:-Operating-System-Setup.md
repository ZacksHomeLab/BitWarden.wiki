# High Level Steps:
Follow your organization's setup process for new VMs or follow the instructions in this chapter.
* [Step 1. Install Ubuntu 22.04.1 LTS](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1-install-ubuntu-22041-lts)
* * [Step 1a. Power-On Virtual Machine](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1a-power-on-virtual-machine)
* * [Step 1b. Select Language](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1b-select-language)
* * [Step 1c. Installer Update Available](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1c-installer-update-available)
* * [Step 1d. Keyboard Selection](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1d-keyboard-selection)
* * [Step 1e. Type of Install](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1e-type-of-install)
* * [Step 1f. Network Connections](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1f-network-connections)
* * [Step 1g. Configure Proxy](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1g-configure-proxy)
* * [Step 1h. Configure Ubuntu Archive Mirror](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1h-configure-ubuntu-archive-mirror)
* * [Step 1i. Guided Storage Configuration](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1i-guided-storage-configuration)
* * [Step 1j. Storage Configuration](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1j-storage-configuration)
* * [Step 1k. Profile Setup](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1k-profile-setup)
* * [Step 1l. SSH Setup](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1l-ssh-setup)
* * [Step 1m. Third-Party Drivers](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1m-third-party-drivers)
* * [Step 1n. Featured Server Snaps](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1n-featured-server-snaps)
* * [Step 1o. Installation Time](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-1o-installation-time)
* [Step 2. Configure Operating System](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2-configure-operating-system)
* * [Step 2a. Set the Root Password](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2a-set-root-password)
* * [Step 2b. Update / Update Packages](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2b-update--upgrade-packages)
* * [Step 2c. Enable UFW](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2c-enable-ufw)
* * [Step 2d. Enable SSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2d-enable-ssh)
* * [Step 2e. Install Required Packages for Operating System](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2e-install-required-packages-for-operating-system)
* * [Step 2f. Set hostname](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2f-set-hostname)
* * [Step 2g. Set TimeZone](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2g-set-timezone)
* * [Step 2h. Configure SSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2h-configure-ssh)
* * [Step 2i. Join Active Directory](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2i-join-active-directory)
* * [Step 2j. Modify Active Directory Settings](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2j-modify-active-directory-settings)
* * [Step 2k. Add Active Directory Groups as Sudoers](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#step-2k-add-active-directory-groups-as-sudoers)
* [Proceed to Chapter 3](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup#proceed-to-chapter-3)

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
```
sudo -i
```
* Set root's password:
```
passwd root
```

## Step 2b. Update / Upgrade Packages
* Let's upgrade/update our OS: 
```
sudo apt-get -y update && sudo apt-get -y upgrade
```

* Restart all services and click Ok

![image](https://user-images.githubusercontent.com/107972707/209596385-2a0179d5-7cec-4433-9d19-2cb2be278e1d.png)

## Step 2c. Enable UFW
* I personally use UFW to manage my OSes firewall. Type the following to enable UFW:

```
sudo ufw enable
```

* Verify the status of UFW by running the following: 

```
sudo ufw status verbose
```

* The output should be something like

![image](https://user-images.githubusercontent.com/107972707/209596610-8f186390-1423-43c9-9379-3b738c12305c.png)

## Step 2d. Enable SSH
* Adjust this firewall rule to match your network. Since I only use the 1 VLAN, my SSH firewall rule would look like this (in organizations, you may have a dedicated jump box for SSH'ing, this is just an example for my home network):

```
sudo ufw allow from 192.168.1.0/24 proto tcp to any port 22
```

* Reload the firewall:

```
sudo ufw reload
```

* Enable SSH on boot:

```
sudo systemctl enable ssh
```

* NOTE: if you are using Hyper-V, you will get Buffer I/O errors as the VM thinks we have a Floppy Disk attached to our VM. To fix the buffer I/o Errors, do the following:
* * Verify the VM thinks it has a floppy disk attached to it:

```
sudo lsmod | grep -i floppy
```

![image](https://user-images.githubusercontent.com/107972707/209596863-43cb0288-3e7c-4591-87e4-36870c198c65.png)

* * Open the following file (it should be empty as we're creating a file): 

```
sudo nano /etc/modprobe.d/my-blacklist.conf
```

* * Add the following line to the file and save it:

```
blacklist floppy
```

![image](https://user-images.githubusercontent.com/107972707/209596830-063ed527-7b22-4534-9118-b30e0fae2381.png)

* * Remove the Floppy from the OS:

```
sudo rmmod floppy
```

* * Try enabling SSH again

```
sudo systemctl enable ssh
```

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

```
sudo apt-get -y install ntp realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
```

## Step 2f. Set Hostname
* In this step, we'll need to set the Fully-Qualified Domain Name of our server. By running the following command (replace example.com with your domain):

```
sudo hostnamectl set-hostname zhlbitwarden01.example.com
```

## Step 2g. Set TimeZone
* This will be different for each environment. I will be using my Domain Controller with the PDC Emulator role to manage my time for this server. 
* Open NTP's configuration file:

```
sudo nano /etc/ntp.conf
```

* Remove the provided time server pools (e.g., pool 0.ubuntu.pool.ntp.org iburst) and replace it with my Domain Controller with the PDC Emulator role:

![image](https://user-images.githubusercontent.com/107972707/209597778-d0cad2bc-bd62-4f55-a616-64ac4a8d073b.png)

* Restart NTP:

```
sudo systemctl restart ntp
```

## Step 2h. Configure SSH
* This step is moreso for me and will vary by organization and environment. I only allow SSH through my 'server_admin' groups in Active Directory (Active Directory will be added in later steps). So, in preparation, I'll be building the configuration file to disallow the root user and allow my Active Directory Server Admin group SSH Access to said server. 
* Create a SSH Configuration file (it will be empty):

```
sudo nano /etc/ssh/sshd_config.d/allow_ad_groups.conf
```

* To achieve my goal, I'll need to input the following into said file:

```
# Disable Root Login
PermitRootLogin no
# Groups that are allowed to SSH into the server
# You may comment the line below if the server will not join the domain
AllowGroups "server_admins"
```

* Save the file
* Restart SSH:

```
sudo systemctl restart ssh
```

## Step 2i. Join Active Directory
* Note: If you are not using Active Directory, you may skip to Chapter 3)
* To join my Active Directory domain, I'll just need to run the following command:

```
# Replace example.com with your domain and provide a username that has permissions to join computers to your domain
sudo realm join example.com --user=account_with_permissions
```

* Once you've authenticated, run the following command to verify if you're conencted:

```
sudo realm list
```

## Step 2j. Modify Active Directory Settings
* This step may be different for each organnization.
* The first thing I like to do is create home directories for accounts upon sign-in, which can be accomplished by running:

```
sudo tee /usr/share/pam-configs/mkhomedir <<'EOF'
Name: activate mkhomedir
Default: yes
Priority: 900
Session-Type: Additional
Session:
        required                        pam_mkhomedir.so umask=0022 skel=/etc/skel
EOF
```
* Enable mkhomedir:

```
sudo pam-auth-update --enable mkhomedir
```

* The second thing I like to do is creating my own SSSD config as this will allow me to leave/join a server from the domain and keep the changes I make for SSSD (e.g., disabling cached credentials).
* Create a SSSD config file with changes like so **(GO THROUGH THIS FILE AFTERWARDS AND READ THE COMMENTS AS YOU'LL NEED TO UPDATE THIS FOR YOUR ENVIRONMENT)**:

```
sudo tee /etc/sssd/conf.d/example.conf <<'EOF'
[sssd]

# Replace example.com with your domain
domains = example.com
config_file_version = 2
services = nss, pam

# Replace example.com with your domain		 
[domain/example.com]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = False
# Replace example.com
krb5_realm = EXAMPLE.COM
realmd_tags = manages-system joined-with-adcli
id_provider = ad
# If use_fully_qualified_names is set to false, have your fallback_homedir be this
fallback_homedir = /home/%u
# Replace example.com
ad_domain = example.com
# This is so you don't have to type @example.com for your usernames
use_fully_qualified_names = False
ldap_id_mapping = True
access_provider = simple
# Replace this with the group name of your server admins
simple_allow_groups = server_admins
EOF
```
* Save the file
* (Make the necessary changes by opening the file again and tweak the file to your environment)
* Set the following permissions to your new SSSD configuration file:

```
sudo chmod 600 /etc/sssd/conf.d/example.conf
```

* NOTE: if you are using your Active Directory account, you need to switch to a different user now as you will lose connection otherwise
* Stop SSSD:

```
sudo systemctl stop sssd
```

* Point SSSD service to your new configuration file:

```
sudo sssd --config /etc/sssd/conf.d/example.conf
```

* Perform a configuration file check to make sure you didn't have any syntax errors or incorrect values:

```
sudo sssctl config-check
```

![image](https://user-images.githubusercontent.com/107972707/209599160-e55b2f82-43f9-446f-af87-8d94bcabc5d3.png)

* Restart SSSD:

```
sudo systemctl restart sssd
```

* NOTE: if sssd hanges, hit ctrl+c and run the above command again.

## Step 2k. Add Active Directory Groups as Sudoers
* Run the following command to create your own sudoer's file:

```
sudo visudo /etc/sudoers.d/example-domain
```

* Add your Active Directory Group's who require sudoer access to this server. In my example, I want my Active Directory group 'server_admins' added. 
* Since I disabled use_fully_qualified_names in my SSSD config, I'll just need to type server_admins as my group name rather than server_admins@example.com.
* Add the following into the sudoer's file:
```
# The @contoso.com has to be omitted as we set use_fully_qualified_names to False in our custom SSSD config
%server_admins ALL=(ALL) ALL
```

* Save the file
* Verify changes by opening a second SSH connection to your server with an account attached to your allowed Active Directory groups and try performing a sudo command like:

```
sudo echo "hi"
```

![image](https://user-images.githubusercontent.com/107972707/209599553-6c93e409-61f9-4532-9bf5-dbd49930f6e0.png)

# [Proceed to Chapter 3](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-3:-BitWarden-Application-Setup)