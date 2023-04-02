# Scripts
* ZHLBitWarden Module 
* * [(Link to ZHLBitWarden Module)](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/modules/ZHLBitWarden/ZHLBitWarden.psm1)
* * This module is **REQUIRED** for every script mentioned below.
* BitWarden Automated SSL Renewal
* * [(Link to update-bitwardenSSL.ps1)](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/update-bitwardenSSL.ps1)
* * For deployment instructions, follow [How-To Automate SSL Renewal](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-ssl-renewal)
* BitWarden Automated Backups
* * [(Link to backup-bitwarden.ps1)](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/backup-bitwarden.ps1)
* * For deployment instructions, follow [How-To Automate Backups](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-backups)
* BitWarden Restore From Backup
* * [(Link to restore-bitwarden.ps1)](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/restore-bitwarden.ps1)
* * For deployment instructions, follow [How-To Restore From a Backup](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-restore-from-a-backup)
* BitWarden Automated Updates
* * [(Link to update-bitwarden.ps1)](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/update-bitwarden.ps1)
* * For deployment instructions, follow [How-To Automate Software Updates/Upgrades](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-software-updatesupgrades)

# High-Level Steps:
* [Requirements to Run Scripts](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#requirements)
* * [How-To Install PWSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-pwsh)
* * [How-To Install ZHLBitWarden PowerShell Module](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-zhlbitwarden-powershell-module)
* * [How-To Configure Email Notifications (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-configure-email-notifications-optional)
* * * [Option 1. Send Email without Authentication](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#option-1-send-email-without-authentication)
* * * [Option 2. Send Email with Authentication](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#option-2-send-email-with-authentication)

* [How-To Automate SSL Renewal](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-ssl-renewal)
* * [Requirements](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#requirements)
* * [Step 1. Create PowerShell Script](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-1-create-powershell-script)
* * [Step 2. Automate SSL Renewal via Cronjob](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-2-automate-ssl-renewal-via-cronjob)
* [How-To Automate Backups](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-backups)
* * [Requirements](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#requirements-1)
* * [Step 1. Create Backup Service Account](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-1-create-backup-service-account)
* * [Step 2. Create Network Share for Backups](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-2-create-network-share-for-backups)
* * [Step 3. Install AutoFS & Cifs-Utils](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-3-install-autofs--cifs-utils)
* * [Step 4. Create Authentication File for Network Share](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-4-create-authentication-file-for-network-share)
* * [Step 5. Populate Authentication File](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-5-populate-authentication-file)
* * [Step 6. Create AutoFS Mount File](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-6-create-autofs-mount-file)
* * [Step 7. Create PowerShell Backup Script](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-7-create-powershell-backup-script)
* * [Step 8. Create Password File for Encryption](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-8-create-password-file-for-encryption)
* * [Step 9. Create Cronjob for Automated Backups](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-9-creating-cronjobs)
* [How-To Automate Software Updates/Upgrades](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-software-updatesupgrades)
* * [Requirements](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#requirements-3)
* * [Step 1. Create PowerShell Script](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-1-create-powershell-script-1)
* * [Step 2. Create Cronjob for Automated Updates](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-2-create-cronjob-for-automated-updates)
* [How-To Restore from Backups](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-restore-from-a-backup)
* * [Requirements](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#requirements-4)
* * [Step 1. Create PowerShell Script](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-1-create-powershell-script-2)
* * [Step 2. Run PowerShell Script](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-2-run-the-powershell-script)

# Requirements
## How-To Install PWSH
PowerShell is required to run said scripts. Follow these instructions if you do NOT have PowerShell installed on your Virtual Machine. Otherwise, you may skip to 'How-To Install ZHLBitWarden PowerShell Module'

* Update the list of packages:

```
sudo apt-get -y update
```
 
* Install Pre-requisite packages:

```
sudo apt-get install -y wget apt-transport-https software-properties-common
```
 
* Change to your root directory:

```
cd ~
```
 
* Download Microsoft repository GPG keys:

```
sudo wget -q "https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb"
```
* Register the Microsoft Repository GPG Keys:

```
sudo dpkg -i packages-microsoft-prod.deb
```
 
* Update the list of packages after adding packages.microsoft.com:

```
sudo apt-get -y update
```

* Install PowerShell:

```
sudo apt-get -y install powershell
```

## How-To Install ZHLBitWarden PowerShell Module
The ZHLBitWarden PowerShell module can be installed in the following locations:

| Path                                                        |
|-------------------------------------------------------------|
| ./ZHLBitWarden.psm1                                         |
| /$($HOME)/.local/share/powershell/Modules/ZHLBitWarden.psm1 |
| /usr/local/share/powershell/Modules/ZHLBitWarden.psm1       |

I recommend placing the PowerShell module in BitWarden's root directory of '/opt/bitwarden' as the PowerShell scripts assume that is where they'll reside. If the PowerShell module resides within '/opt/bitwarden', it'll be successfully imported.

* Browse to the Module's GitHub Repository: 
* Copy its contents
* SSH into your BitWarden server if not done so already. 
* Create the PowerShell Module File:

```
sudo nano /opt/bitwarden/ZHLBitWarden.psm1
```

* Paste the contents of the module from GitHub within this file and save it.

## How-To Configure Email Notifications (Optional)
The PowerShell scripts will utilize your BitWarden's Email Configuration in order to send Emails. So, if you have Email Configured within BitWarden, you can utilize the Email notification functionality within said scripts. All you need to do is add the '-SendEmail' switch and provide an Email Address within -EmailAddresses. 

* The Email Settings for BitWarden are in the following location:

```
/opt/bitwarden/bwdata/env/global.override.env
```

* The following values are important for your Email Sending:

| Variables                            |
|--------------------------------------|
| globalSettings__mail__smtp__host     |
| globalSettings__mail__smtp__port     |
| globalSettings__mail__smtp__ssl      |
| globalSettings__mail__smtp__username |
| globalSettings__mail__smtp__password |

There are multiple approaches in sending Email. You can do the following:
* Option 1: Use an account that does NOT have a password (e.g., Shared Mailbox). 
* * This setup requires more work but doesn't require a password for an email account. 
* Option 2: Use an account that has an Email & Password
* * This approach requires less tinkering to get working as you do not need to mess with DNS records

I'll demonstrate how to configure both from the OFF365 perspective. 

## Option 1. Send Email without Authentication
This option will utilize your DNS SPF Records to send Emails on behalf of you. (Note, you may be blocked from doing this in your own home network if you are using this as a self-hosted option on your computer/server. My ISP does NOT allow this.)

### Step 1. Create Shared Mailbox
* We will utilize a Shared Mailbox to send emails as it does NOT require a license and you do not need to configure any passwords. 
* Open Microsoft Exchange Admin Center: https://admin.exchange.microsoft.com/#/mailboxes
* Click 'Add a shared mailbox':

![image](https://user-images.githubusercontent.com/107972707/212799900-b92a76db-f875-499f-a559-7944e25583d2.png)

* Give the Mailbox a display name, and Email Address (e.g., BitWarden an bitwarden@mycompany.com)
* Click Create

![image](https://user-images.githubusercontent.com/107972707/212800010-bd6b5cc3-80af-44fa-88cf-003fc72b708f.png)

### Step 2. Hide Mailbox from GAL (Optional)
I personally do not like having my Service Inboxes viewable within the Global Address List. If you do not either, follow these steps!
* Once you've created your shared mailbox, select it to open its settings.
* Within the General Tab, click 'Manage hide from GAL':

![image](https://user-images.githubusercontent.com/107972707/212800197-ea090c19-bae6-4e79-850f-c5b26a6d1a6b.png)

* Select On and click Save

![image](https://user-images.githubusercontent.com/107972707/212800231-fa49363d-841a-4bad-be8e-a35797b1633a.png)

### Step 3. Update External DNS Record
If you do NOT update your DNS records, your Email will more than likely be marked as Spam. If you have a proper DMARC implementation, you will NOT see these emails at all (assuming the policy is set to 'reject'). So, it's very important to configure your SPF record for your IP Address. 

* I use CloudFlare for my external DNS, you may be using something different. However, the approach is the same. You'll need access to your DNS SPF record for your domain. 
* What do I need? You'll need your external IP Address. Some companies may have one, two, or a range of IP Addresses that their organization uses. You'll need to add these IP Addresses to your SPF DNS Record in order to authenticate sending Email from your On-Premises network. 
* (If you are on your home network, you can simply go to a website like https://ipchicken.com to view your IP)
* Once you have your IP Addresses, browse to your DNS Provider (in my case, that'll be CloudFlare)
* The root TXT record typically contains your SPF record, like so:

![image](https://user-images.githubusercontent.com/107972707/212801095-00013d99-2f11-41bc-823e-b8cea1071a86.png)

* If I wanted to add a range of IP Addresses to my TXT record, I would create a SPF Record like so:

```
v=spf1 ip4:123.123.123.0/24 include:spf.protection.outlook.com ~all
```

The above TXT Record allows IP Addresses 123.123.123.1-123.123.123.254 to send emails on behalf of my domain. NOTE: I highly recommend to copy/paste your TXT record in a syntax checker before pressing Save. A SPF Syntax checker can be found here: https://vamsoft.com/support/tools/spf-syntax-validator

![image](https://user-images.githubusercontent.com/107972707/212801460-0b0a007a-418f-4567-92c6-7bffcca0c407.png)

### Step 4. Update BitWarden Global Environment Settings
This step assumes you've done the following:
* Created a Shared Mailbox
* Added your IP Addresses into your TXT Record

* The PowerShell Scripts will gather the appropriate SMTP settings found in this file:
```
/opt/bitwarden/bwdata/env/global.override.env
```
* You will need to configure the following settings in the above file:
Replace 'yourdomain' with your actual domain. Also, if you used a different mailbox other than bitwarden@yourdomain.com, replace that as well.

| Variables                            | Values                                     |
|--------------------------------------|--------------------------------------------|
| globalSettings__mail__smtp__host     | yourdomain-com.mail.protection.outlook.com |
| globalSettings__mail__smtp__port     | 25                                         |
| globalSettings__mail__smtp__ssl      | false                                      |
| globalSettings__mail__smtp__username | bitwarden@yourdomain.com                   |

NOTE: If you receive errors, such as:
```
Exception: Send-ZHLBWEmail: Failed sending email due to Error in processing. The server response was: 5.7.3 STARTTLS is required
```
Set your values to the following (these are hypothetical shared-mailbox settings):
```
| Variables                            | Values                                     |
|--------------------------------------|--------------------------------------------|
| globalSettings__mail__smtp__host     | yourdomain-com.mail.protection.outlook.com |
| globalSettings__mail__smtp__port     | 25                                         |
| globalSettings__mail__smtp__ssl      | true                                       |
| globalSettings__mail__smtp__username | bitwarden@yourdomain.com                   |
```
If you are using password authentication rather than a shared inbox, you may need to set `globalSettings__mail__smtp__host` to `smtp.office365.com`.

* Open the global environments file and apply your values:

```
sudo nano /opt/bitwarden/bwdata/env/global.override.env
```
* Save the file

### Step 5. Configure SMTP Relay (Optional)
Email sending may be working at this point. If it is, this step may not be required.

If you have security defaults enabled within your organization, SMTP Auth would be disabled in your organization, and also your newly created mailbox. There are ways to enable SMTP Auth for specific mailboxes but you're bypassing said security defaults. 

To utilize security defaults within your organization, a Mail Flow connector may be necessary to send Email from On-premises to Microsoft's servers.

* Log into Exchange Admin Center: https://admin.exchange.microsoft.com/#/
* Expand Mail flow and select Connectors:

![image](https://user-images.githubusercontent.com/107972707/212807401-9063c9fe-d974-493c-9393-070306ea10b9.png)

* If there are no connectors listed from your organization's email server to OFF365, Select Add a Connector:

![image](https://user-images.githubusercontent.com/107972707/212807476-6c1fbbb2-ed92-437c-bea5-ba81b174ecbb.png)

* * New Connector
* * * Connection from: Your Organization's email server
* * * Click Next:

![image](https://user-images.githubusercontent.com/107972707/212807730-7ad2dfed-8098-438f-9b2c-d053f8eeccfd.png)

* * Connector Name
* * * Name: On-Premises to OFF365
* * * What do you want to do after connector is saved?
* * * * Turn it on: Check
* * * * Retain internal Exchange email headers (recommended): Check
* * * Click Next:

![image](https://user-images.githubusercontent.com/107972707/212808146-c930c6cb-c16e-4d4a-b06f-710804c47808.png)

* * * Authenticating sent email
* * * * How should Office 365 identify email from your email server?
* * * * Select 'By verifying that the IP Address of the sending server matches one of the following IP addresses, which belong exclusively to your organization'. Add the IP Address or IP Addresses from Step 3 into this field and click the blue '+' icon:

![image](https://user-images.githubusercontent.com/107972707/212808524-7a8c9687-792e-47c3-8c76-04139cea6576.png)

* * * Review Connector
* * * * Click Create Connector

![image](https://user-images.githubusercontent.com/107972707/212808601-a7266605-1910-4636-a48d-e75b3c5fb427.png)

## Option 2. Send Email with Authentication

### Step 1. Create Shared Mailbox with Password
* You can give your shared mailbox a password for authentication. However, this will vary depending on your setup. Some organizations may have Azure AD Connect deployed on-premises which may not allow Password Sync from OFF365 to On-Premises. In other words, you may need to do this via Active Directory rather than OFF365. As I have password sync enabled for both directions within OFF365 and on-premises, I'm able to achieve this objective through OFF365. 

* Open Exchange Admin Center: https://admin.exchange.microsoft.com/#/
* On the left-hand side, expand **Recipients** and select **Mailboxes**:

![image](https://user-images.githubusercontent.com/107972707/212973210-259ac360-913c-4695-9e78-b0a7e8e32011.png)

* Click 'Add a shared mailbox':

![image](https://user-images.githubusercontent.com/107972707/212799900-b92a76db-f875-499f-a559-7944e25583d2.png)

* Give the Mailbox a display name, and Email Address (e.g., BitWarden an bitwarden@mycompany.com)
* Click Create

![image](https://user-images.githubusercontent.com/107972707/212800010-bd6b5cc3-80af-44fa-88cf-003fc72b708f.png)

### Step 2. Hide Mailbox from GAL (Optional)
This step is optional.
Follow [Step 2. Hide Mailbox from GAL (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-2-hide-mailbox-from-gal-optional). under [Option 1. Send Email without Authentication](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#option-1-send-email-without-authentication).

### Step 3. Add Password to Shared Mailbox
NOTE: This will vary upon organization. If you have one-way password synchronization to OFF365, the shared mailbox will need to be created as an Active Directory user within your Active Directory. If you have password synchronization from both OFF365 & Active Directory, you'll be able to set the password in Microsoft Admin Center. In my example, I have password synchronization from OFF365 to On-Premises and vice-versa. 
* Log into Microsoft 365 Admin Center: https://admin.microsoft.com/#/homepage
* On the left-hand side, expand **Users** and select **Active Users**:

![image](https://user-images.githubusercontent.com/107972707/212974067-e0b4ec38-7169-4c47-8775-aa499b29bdb6.png)

* Left-click the Shared Mailbox you created in Step 1:

![image](https://user-images.githubusercontent.com/107972707/212974200-e927c349-9fb7-43f2-8e88-f187db4d59a2.png)

* Select **Reset password** under the Shared Mailbox's display name:

![image](https://user-images.githubusercontent.com/107972707/212974303-1d9a9389-45f6-47af-9cae-ce4a012057b9.png)

* Select **Automatically create a password**, uncheck the other options, and click Reset Password:

![image](https://user-images.githubusercontent.com/107972707/212974467-74a89815-1739-44d9-8a87-a661dd0e0cec.png)

* Save the password within BitWarden's Password Manager and proceed to step 3. NOTE: This password will be used for Step 4. 

### Step 3. Update External DNS Record
Follow [Step 3. Update External DNS Record](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-3-update-external-dns-record). under [Option 1. Send Email without Authentication](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#option-1-send-email-without-authentication).

### Step 4. Update BitWarden Global Environment Settings
This step assumes you've done the following:
* Created a Shared Mailbox
* Added your IP Addresses into your TXT Record

* The PowerShell Scripts will gather the appropriate SMTP settings found in this file:
```
/opt/bitwarden/bwdata/env/global.override.env
```
* You will need to update the following settings in the above file:

| Variables                            | Values                   |
|--------------------------------------|--------------------------|
| globalSettings__mail__smtp__host     | smtp.office365.com       |
| globalSettings__mail__smtp__port     | 587                      |
| globalSettings__mail__smtp__ssl      | true                     |
| globalSettings__mail__smtp__username | bitwarden@yourdomain.com |
| globalSettings__mail__smtp__password | YOUR_PASSWORD_HERE       |

NOTE: We are using SSL as you'll more than likely get 'StartTLS' errors if not.
Replace the username & password with your BitWarden's Email username & password.

* Open the global environments file and apply your values:

```
sudo nano /opt/bitwarden/bwdata/env/global.override.env
```
* Save the file

# How-To Automate SSL Renewal
## Requirements
These instructions assume you've followed these steps:
* [How-To Install PWSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-pwsh)
* [How-To Install ZHLBitWarden PowerShell Module](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-zhlbitwarden-powershell-module)
* [How-To Configure Email Notifications (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-configure-email-notifications-optional)

This will vary upon your organization/environment but if you were using Let's Encrypt with an ACME Challenger like myself, you would follow these instructions.

The provided PowerShell script will perform the necessary checks to verify if it has everything needed in order to proceed with the SSL renewal. 

## Step 1. Create PowerShell Script
* [Browse to update-bitwardenSSL.ps1 PowerShell Script within GitHub ](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/update-bitwardenSSL.ps1)
* Copy the contents of said file
* SSH into your BitWarden server if not done so already
* Create the update-bitwardenSSL.ps1 file by running the following command:

```
sudo nano /opt/bitwarden/update-bitwardenSSL.ps1
```

* Paste the contents from GitHub into said file and save it.

## Step 2. Automate SSL Renewal via Cronjob
* Open Crontab by running the following command:

```
sudo crontab -e
```

* Add the following line to run the script twice a day at midnight and at noon:

```
0       0,12    *       *       *       sleep "$(expr "$RANDOM" / 10)"; /usr/bin/pwsh -File "/opt/bitwarden/update-bitwardenSSL.ps1"
```

* If you followed 'How-To Configure Email Notifications (Optional)', your version of running the script may look like this (with obviously a different Email):

```
0       0,12    *       *       *       sleep "$(expr "$RANDOM" / 10)"; /usr/bin/pwsh -File "/opt/bitwarden/update-bitwardenSSL.ps1" -SendEmail -EmailAddresses 'zack@zackshomelab.com'
```
 
* Save the file

# How-To Automate Backups
## Requirements
These instructions assume you've followed these steps:
* [How-To Install PWSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-pwsh)
* [How-To Install ZHLBitWarden PowerShell Module](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-zhlbitwarden-powershell-module)
* [How-To Configure Email Notifications (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-configure-email-notifications-optional)

This will vary by your organization as some people have a dedicated SAN, NAS, or File Server for backups. In my example, I'll just be demonstrating the overview of how to configure backups. You'll have to adjust the Folder Mapping to your organization's requirements (i.e., I mount the file share to the server to directly copy backups to my file server, your way of mounting may be different than my example).
* NOTE: Step 1 through 6 are examples of 'how' to create a service account, create a network share, and mount the share to Linux. If you know how to do this, you can skip to Step 7 but it is required to get the backup script to work. (Well, you can store the backups locally but that's not a great idea)
* Before we begin, the script that I use for Automated Backups is wrote in PowerShell as PowerShell can be used between different OSes. So, if you deploy BitWarden in Windows, you'll only need to adjust a few functions to get it compatible with Windows. 
 
## Step 1. Create Backup Service Account
* This will vary on your environment/organization. I tend to create dedicated backup service accounts for each service. So, I'll be creating an Active Directory user named backup_bitwarden which will be used later.

![image](https://user-images.githubusercontent.com/107972707/209605474-050e7045-4f74-4dd2-82cc-506c3138c82b.png)

![image](https://user-images.githubusercontent.com/107972707/209605483-1501bcc0-b533-4db6-a6e1-52eb4b7c1431.png)

![image](https://user-images.githubusercontent.com/107972707/209605501-97e66221-e245-4cc6-9aa6-c6271bb7f24a.png)

* We can utilize our BitWarden Password Manager now to store the new credentials!

![image](https://user-images.githubusercontent.com/107972707/209605526-ffaea938-7b65-43c3-866f-6f67a8025f08.png)

## Step 2. Create Network Share for Backups
* This will definitely vary by environment/organization. In my example, I'll be creating a network share on backups.zackshomelab.com and give our service account access to said share. 
* First, I'll need to create a folder and share it
* Below, I've created a backups-bitwarden folder

![image](https://user-images.githubusercontent.com/107972707/209605566-9f53b9aa-3b7d-4f06-916c-2df1cde8b40e.png)

* I can share the folder by right-clicking said folder and selecting Properties. Within Properties, browse to the sharing tab and click 'Advanced Sharing'

![image](https://user-images.githubusercontent.com/107972707/209605593-7c8dacfc-9099-4af1-b6c5-e2f1d2cc958e.png)

* Check 'Share this folder'
* Share name: leave the default value
* Click Permissions

![image](https://user-images.githubusercontent.com/107972707/209605617-d1879f8d-f3ee-4efa-bab9-7859689f3f11.png)

* Remove Everyone

![image](https://user-images.githubusercontent.com/107972707/209605630-d904caf7-60e1-4d61-9877-c031855637d7.png)

* Give the BitWarden service account full control

![image](https://user-images.githubusercontent.com/107972707/209605645-20007245-ef36-4e9f-935f-4af52a87db0f.png)

* Click Apply Ok
* Click Apply then go to the Security Tab
* Click Advanced

![image](https://user-images.githubusercontent.com/107972707/209605673-753dc513-3450-49f9-8ebd-d51b8545adc6.png)

* Click Disable inheritance

![image](https://user-images.githubusercontent.com/107972707/209605689-5f11ba4e-827c-46ae-9683-b0c0b65bdf2d.png)

* Click Remove all inherited permissions from this object

![image](https://user-images.githubusercontent.com/107972707/209605720-2bf81947-3c5d-4e9d-9a9b-c7d7dceff2eb.png)

* Click Add

![image](https://user-images.githubusercontent.com/107972707/209605734-4fb0b0f3-cd85-4603-9c5d-17c7254cbf23.png)

* Click Select a principal

![image](https://user-images.githubusercontent.com/107972707/209605756-67c0681b-fa56-438a-ab21-a80ac899a6ba.png)

* Select the BitWarden Service Account and click Ok

![image](https://user-images.githubusercontent.com/107972707/209605776-d796b4f7-4512-4da9-91e5-ed90fff47e11.png)

* Check Full Control and click Ok

![image](https://user-images.githubusercontent.com/107972707/209605810-2b18a576-d188-4a57-85b1-fa9690922659.png)

* Click Save changes
* Depending on your environment, you may want to add more accounts. (not shown is me adding the 'Administrators' group back to the share for access as well)

## Step 3. Install AutoFS & Cifs-Utils
* AutoFS & Cifs-Utils are the required packages to mount network shares on Ubuntu.
* While SSH'd into your BitWarden server as a sudoer user, install the following packages:

```
sudo apt-get -y install autofs cifs-utils
```
 
* Enable AutoFS on boot:

```
sudo systemctl enable autofs
```
 
* Create a directory that will be used to mount your network share:

```
sudo mkdir /backups
```
 
* Give root ownership of said directory:

```
sudo chown root:root /backups
```
 
* Set appropriate permissions:

```
sudo chmod 600 /backups
```
 
## Step 4. Create Authentication File for Network Share
* Your mount point will require permissions. This step will store the credentials of your network share and be used for mounting of said network share.
* Create the authentication file:

```
sudo touch /etc/auto.backups.auth
```
 
* Set the permissions of the file:

```
sudo chown root:root /etc/auto.backups.auth && sudo chmod 600 /etc/auto.backups.auth
```
 
## Step 5. Populate Authentication File
* Open your authentication file that was created:

```
sudo nano /etc/auto.backups.auth
```
 
* Replace the values to match your share/environment:

```
username=backup_bitwarden
password=Replace_Password_with_yours
domain=zackshomelab.com
```
 
* Save the file

## Step 6. Create AutoFS Mount File
* Open the following file (it should be empty):

```
sudo nano /etc/auto.master.d/backup.autofs
```
 
* Paste the following into the file

```
/-    /etc/auto.backups   --timeout=300 --ghost
```
 
* Save the file
* Now, we'll need to create the /etc/auto.backups file mentioned above:

```
sudo nano /etc/auto.backups
```

* Paste the following (you will need to update this to match your environment):

```
#/backups is the directory we created on our BitWarden server
#  -fstype=cifs,vers=3.0,rw,credentials=/etc/auto.backups.auth is the protocols we're using to connect to our file server while pointing to the credential file we created earlier
# ://backups.zackshomelab.com/backups-bitwarden is our remote endpoint to connect to. Our backups will reside here but we'll be able to access said location via the /backups directory we created earlier
/backups        -fstype=cifs,vers=3.0,rw,credentials=/etc/auto.backups.auth ://backups.zackshomelab.com/backups-bitwarden
```

* Restart AutoFS:

```
sudo systemctl restart autofs
```
 
* Validate if the connection worked by creating a test.txt file:

```
sudo touch /backups/test.txt
```
 
* Open your file server to see if you can see the test.txt file:

![image](https://user-images.githubusercontent.com/107972707/209606017-a9c3c643-e9e5-4903-be62-7e61e4d99342.png)

## Step 7. Create PowerShell Backup Script
* Create the PowerShell script file by running the following command:

```
sudo nano /opt/bitwarden/backup-bitwarden.ps1
```
 
* Paste the following PowerShell code found here: https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/backup-bitwarden.ps1
* Save the file

## Step 8. Create Password File for Encryption
* The script uses a password file to encrypt the zipped archives. 
* Create the password file by running this command:

```
sudo nano /opt/bitwarden/password_file
```
 
* Input the password you'd like to use for encryption and document your password in your BitWarden vault.
* Save the file
* Set the appropriate permissions for said file:

```
sudo chown root:root /opt/bitwarden/password_file
sudo chmod 600 /opt/bitwarden/password_file
```

* Now that we have our password file, let's put it to use by testing the PowerShell script, run the following command:
```
# This will create a full BitWarden Backup using the provided password file, backup location of /backups, with a retention day policy of 14, and with the log file location stored at /opt/bitwarden/backup-bitwarden.log

sudo /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -days 14 -All -LogFile /opt/bitwarden/backup-bitwarden.log
```

* Example output of using the script for me:

![image](https://user-images.githubusercontent.com/107972707/209606111-164b08fd-678e-43ce-a728-db7015c0a871.png)

* Validation of backups being stored on my file server:

![image](https://user-images.githubusercontent.com/107972707/209606132-c5a6f8a8-34e3-4ea1-80a6-e945217b4521.png)

## Step 9. Creating Cronjobs
* We've validated the success of the backup script working. It's time to create two cronjobs to autonomously create said backups. 
* Open crontab:

```
sudo crontab -e
```

* Add the following lines:

```
# This line performs a full backup at midnight everyday.
# Password file location: /opt/bitwarden/password_file
# Final Backup Location: /backups
# Retention (days): 14
# Log file location: /opt/bitwarden/backup-bitwarden.log
0       0       *       *       *       /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -All -days 14 -LogFile /opt/bitwarden/backup-bitwarden.log
 
# This line performs an incremental backup at the top of the hour except for midnight
# Password file location: /opt/bitwarden/password_file
# Final Backup Location: /backups
# Retention (days): 14
# Log file location: /opt/bitwarden/backup-bitwarden.log
 
0       1-23       *       *       *       /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -Incremental -days 14 -LogFile /opt/bitwarden/backup-bitwarden.log
```

* If you've followed [How-To Configure Email Notifications (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-configure-email-notifications-optional) you would add the notifications within the above cronjobs, like so:

```
# Incremental Backups
0       1-23       *       *       *       /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -Incremental -days 14 -LogFile /opt/bitwarden/backup-bitwarden.log -SendEmail -EmailAddresses 'your_email@yourdomain.com'

# Full Backups
0       0       *       *       *       /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -All -days 14 -LogFile /opt/bitwarden/backup-bitwarden.log -SendEmail -EmailAddresses 'your_email@yourdomain.com'
```

* Save the file

# How-To Automate Software Updates/Upgrades
## Requirements
These instructions assume you've followed these steps:
* [How-To Install PWSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-pwsh)
* [How-To Install ZHLBitWarden PowerShell Module](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-zhlbitwarden-powershell-module)
* [How-To Configure Email Notifications (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-configure-email-notifications-optional)

## Step 1. Create PowerShell Script
* This PowerShell script assumes you have the backup-bitwarden.ps1 script up and running.
* Create the following PowerShell script:

```
sudo nano /opt/bitwarden/update-bitwarden.ps1
```
 
* [Retrieve update-bitwarden.ps1 from GitHub](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/update-bitwarden.ps1)
* Paste the code into the script
* Save the file
 
## Step 2. Create Cronjob for Automated Updates
* To automatically check/apply updates on a weekly basis, follow these steps
* Open crontab:

```
sudo crontab -e
```
 
* Add the following line:

```
# This script will run at 4am Every Sunday
# Password file location: /opt/bitwarden/password_file
# Final Backup Location: /backups
# Log File Location: /opt/bitwarden/update-bitwarden.log
0       4       *       *       7      /usr/bin/pwsh -File "/opt/bitwarden/update-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -LogFile /opt/bitwarden/update-bitwarden.log
```

* If you've followed [How-To Configure Email Notifications (Optional)](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-configure-email-notifications-optional) you would add the notifications within the above cronjob, like so:

```
0       4       *       *       7      /usr/bin/pwsh -File "/opt/bitwarden/update-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -LogFile /opt/bitwarden/update-bitwarden.log -SendEmail -EmailAddresses 'your_email@yourdomain.com'
```

* If you configured your SMTP settings for email notifications, you'll get an email notification like so (this is obviously an email with empty values):

![image](https://user-images.githubusercontent.com/107972707/212813969-f85b2ff1-0e3d-4880-b51e-42253a560319.png)

# How-To Restore From a Backup
## Requirements
These instructions assume you've followed these steps:
* [How-To Install PWSH](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-pwsh)
* [How-To Install ZHLBitWarden PowerShell Module](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-install-zhlbitwarden-powershell-module)

## Step 1. Create PowerShell Script
* This PowerShell script assumes you have backup-bitwarden.ps1 script up and running.
* Create the following PowerShell script:

```
sudo nano /opt/bitwarden/restore-bitwarden.ps1
```
 
* [Retrieve update-bitwarden.ps1 from GitHub](https://github.com/ZacksHomeLab/BitWarden-Scripts/blob/main/scripts/restore-bitwarden.ps1)
* Paste the code into the script
* Save the file
 
## Step 2. Run the PowerShell Script
* In this example, I'll restore from an incremental backup:

```
sudo /usr/bin/pwsh -File "/opt/bitwarden/restore-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -BackupFile '/backups/BitWardenBackup-2022-12-26_23-24-39.tar.gpg'
```

* The output:

![image](https://user-images.githubusercontent.com/107972707/209606462-884f0178-ee9a-48a2-8763-6d1b38c813f1.png)

(Only showing some of the verbose output below):

![image](https://user-images.githubusercontent.com/107972707/209606477-f43c3dd9-9d18-4dd4-8bbe-3656cb8fc227.png)

![image](https://user-images.githubusercontent.com/107972707/209606487-77b82463-489c-4a0e-8a93-ebf4b863c6e7.png)

* Verify if BitWarden is back online:

![image](https://user-images.githubusercontent.com/107972707/209606507-79bcd871-07c7-46e9-87ee-86ba56f2cabd.png)