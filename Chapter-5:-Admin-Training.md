# Summary of Chapter
When it comes to new services, I like to summarize the administrative tasks as my documentation can be a bit overwhelming. This chapter will summarize the administrative tasks for BitWarden.

This chapter is broken down into these sections:
* [Software Maintenance](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#software-maintenance)
    * [How-To Backup BitWarden](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-backup-bitwarden)
    * [How-To Restore from a Backup](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-restore-from-a-backup)
    * [How-To Update BitWarden](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-update-bitwarden)
* [User Management](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#user-management)
    * [How-To Add New Users](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-add-new-users)
    * [How-To Setup Emergency Access](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-setup-emergency-access)
    * [How-To Create a Collection](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-create-a-collection)
    * [How-To Add User to Collection](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-add-user-to-collection)
* [Software Management](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#software-management)
    * [How-To Setup BitWarden on Mobile Device](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-setup-bitwarden-on-mobile-device)
    * [How-To Setup BitWarden on Browser](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-setup-bitwarden-on-browser)
    * [How-To Setup BitWarden on Computer](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-5:-Admin-Training#how-to-setup-bitwarden-on-computer)

# Software Maintenance
## How-To Backup BitWarden
* These instructions assume you've follwed these instructions in Chapter 4: https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-backups
* If so, there's a PowerShell script (backup-bitwarden.ps1) that is capable of performing two types of backup processes:
    * Incremental - Recommended if not performing a software update
    * All - Recommended if performing a software update

* SSH into your BitWarden server
* To perform an incremental backup, perform the following command:

```
# Password file location: /opt/bitwarden/password_file
# Final Backup Location: /backups
# Retention (days): 14
# Log file location: /opt/bitwarden/backup-bitwarden.log
sudo /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -Incremental -days 14 -LogFile /opt/bitwarden/backup-bitwarden.log
```

* To perform a full backup, execute the following command:

```
# Password file location: /opt/bitwarden/password_file
# Final Backup Location: /backups
# Retention (days): 14
# Log file location: /opt/bitwarden/backup-bitwarden.log
 
sudo /usr/bin/pwsh -File "/opt/bitwarden/backup-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -All -days 14 -LogFile /opt/bitwarden/backup-bitwarden.log
```

## How-To Restore from a Backup
* These instructions assume you've followed added the PowerShell script from Chapter 4: https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#step-1-create-powershell-script-1
* SSH into your BitWarden Server
* Execute the following command:

```
# Update Password file to your password file's location
# Update the BackupFile to the location of your backup file
sudo /usr/bin/pwsh -File "/opt/bitwarden/restore-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -BackupFile '/backups/BitWardenBackup-2022-12-26_23-24-39.tar.gpg'
```

## How-To Update BitWarden
* These instructions assume you've followed these instructions in Chapter 4: https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-4.-BitWarden-Maintenance#how-to-automate-software-updatesupgrades
* If you followed Chapter 4, you would remember that this is an automated process. However, if an update were to come out on Monday and there's a feature or bug fix that you'd like to implement now, you can perform the following steps to update BitWarden:
    * SSH into your BitWarden Server
    * Run the following command to run the PowerShell script to Update Bitwarden:

```
# Update Password file to your password file's location
# Update the finalbackuplocation to your server's backup location
# Update the logfile to the location of this script's logfile
sudo /usr/bin/pwsh -File "/opt/bitwarden/update-bitwarden.ps1" -PasswordFile /opt/bitwarden/password_file -FinalBackupLocation /backups -LogFile /opt/bitwarden/update-bitwarden.log
```

# User Management
## How-To Add New Users
The scenario assumes you need to adjust the number of licenses. You may set a predefined number of users per month, but I tend to save costs as much as I can by updating our licenses as we need to. 

### Step 1. Adjust User Count
* This is currently done through BitWarden's online vault. You MUST have administrator access to your BitWarden Cloud instance.
* Log into the online vault: https://vault.bitwarden.com
* Once signed-in, click Organization - Billing - Subscription:

![image](https://user-images.githubusercontent.com/107972707/209688459-eefc7b78-534e-4e94-9f42-71ed83040487.png)

* Update the Subscription Seats amount to your liking and click Save (in my example, I'll adjust it from 1 seat to 2 seats):

![image](https://user-images.githubusercontent.com/107972707/209688549-b98188e6-7b12-4810-8694-e384ff5fdaa0.png)

* Once updated, scroll and download the license under Self-hosting:

![image](https://user-images.githubusercontent.com/107972707/209688656-893dc077-de1c-42fb-a276-6c501504de0f.png)

* Input your Installation ID. This can be found in two locations:
    * From the admin panel (requires your account to be an admin within BitWarden's Global Environments): https://bitwarden.example.com/admin
    * From the Global Environments File on the server (sudo nano /opt/bitwarden/bwdata/env/global.override.env)

* Click Submit
* Once downloaded, proceed to Step 2.

### Step 2. Upload Subscription License to Self-Hosted Instance
* Open your self-hosted BitWarden instance: https://bitwarden.example.com/
* Once signed-in, click Organizations - Billing - Update license:

![image](https://user-images.githubusercontent.com/107972707/209689181-e7182615-b2d2-42dd-b1a4-64554f307c6d.png)

* Upload your license file from Step 1 and click Submit:

![image](https://user-images.githubusercontent.com/107972707/209689246-aaee6aad-947a-4260-802e-e2604da8b789.png)

* You should now be able to add another user to your self-hosted instance.

### Step 3. Invite New User
* This step assumes you have enough licenses to add another user. If not, see Steps 1 & 2. 
* Log into your self-hosted instance: https://bitwarden.example.com
* Click Organizations - Manage - Memebers - Invite User:

![image](https://user-images.githubusercontent.com/107972707/209689486-cc730d44-b7ff-41bd-b662-468de4104dab.png)

    * Email Address: Input the person's email address, it must be a real email as they will have to verify it upon creation.
    * User Type:

| Role | Description |
| :--- | :--- |
| User | Assign this role if the person needs access to a collection. They'll be able to add items to their assigned collection(s). |
| Manager | Assign this role if you want this person to be able to add or remove people from their assigned collection(s). |
| Admin | Assign this role if you want this person to be able to manage the organization access, all collections, members, reporting, and security settings. |
| Owner | Assign this role if the individual will be the sole owner of this application. This role will have the ability to control all aspects of the software. |
| Custom | You can create your own custom role with this selection. | 

    * Access Control: Select what collection this user has access to (e.g., Maybe the person works in HR and they need access to the 'HR' collection). You can also select if they should have access to passwords or read-only for said collection. 
    * Click Save (Upon click, the person should receive an email). 
* In my example, I'll be creating a user that has access to the 'default collection':

![image](https://user-images.githubusercontent.com/107972707/209690614-fcd53a3f-1990-4b9b-98d4-2ce605533edb.png)

![image](https://user-images.githubusercontent.com/107972707/209690641-d7df6b88-f41b-4fbb-bcf6-dacd0177a94a.png)

* Once invited, you should see the new user appear in your members list:

![image](https://user-images.githubusercontent.com/107972707/209690872-0d70fff8-112c-410a-a93c-93ce9990cd48.png)

### Step 4. Assist End-User
* Notify the person they should have received an email regarding their new BitWarden account and to click the 'Join Organization Now' button:

![image](https://user-images.githubusercontent.com/107972707/209691085-5bb70b50-fc56-4c53-80ae-a74e92fb983f.png)

* Upon joining the organization, they'll need to select 'Create account':

![image](https://user-images.githubusercontent.com/107972707/209691244-da4023f0-3c01-419b-bf60-01d696c41a3c.png)

* They'll need to do the following upon account creation:
    * Input their Name
    * Create a master password
    * Retype said master password
    * Type a master password hint
    * Click Create Account

![image](https://user-images.githubusercontent.com/107972707/209691438-99905692-8bf0-487c-b983-3e0e10036c0b.png)

* Upon creation, they'll need to login:

![image](https://user-images.githubusercontent.com/107972707/209691538-a3f1de3d-10cb-45c7-b0a2-a14a848d03e0.png)

* After login, they'll need to verify their email by clicking the 'Send Email' in the top-right:

![image](https://user-images.githubusercontent.com/107972707/209691669-d6065219-5efa-48d3-8f90-5037bb29d0cc.png)

* They will need to go back into their email and click the 'Verify Email Address Now' button in their email:

![image](https://user-images.githubusercontent.com/107972707/209691815-9b5e57de-9a92-4159-af68-d5a1db04f10c.png)

### Step 5. 2FA Setup
* NOTE: if you require 2FA upon sign-in for your organization, the end-user must go through the 2FA setup before joining your organization. 
* This will vary on your organization as you may use Yubikeys, DUO, or some other form of 2FA. I'll demonstrate setting up 2FA via email from the end-user's POV
* Click the User Profile icon in the top-right and select 'Account Settings':

![image](https://user-images.githubusercontent.com/107972707/209692595-7eeb7501-7a3b-447a-9ed5-f93547326670.png)

* Click Security - Two-step login:

![image](https://user-images.githubusercontent.com/107972707/209692627-48e26091-8566-4b43-ae23-7b1a12a41eee.png)

* For this example, select Manage next to Email:

![image](https://user-images.githubusercontent.com/107972707/209692680-8101523d-caa0-4bf9-bda8-8481e64d9300.png)

* Input Master Password to confirm the 2FA:

![image](https://user-images.githubusercontent.com/107972707/209692711-2c9536b0-9e3d-419b-ab5e-4bf22b29071d.png)

* Click 'Send email':

![image](https://user-images.githubusercontent.com/107972707/209692815-bfeb8772-fd9b-40ec-ba44-5e793028b21f.png)

* A verification email should have been sent with a 6-digit verification code, like so:

![image](https://user-images.githubusercontent.com/107972707/209692999-c78848cd-5dac-4544-9f76-468ed4e0270d.png)

* Input the code to enable 2FA:

![image](https://user-images.githubusercontent.com/107972707/209693051-b4bb1fe7-a488-4d12-8ee4-3be4c8256384.png)

* Click Close:

![image](https://user-images.githubusercontent.com/107972707/209693067-cdd9e438-d9d8-4a53-91bf-05cdf4974ebf.png)


### Step 6. Confirm New User
* Once the person has verified their email address. You should receive an email notifying you of said verification. Once verified, browse to Organizations - Manage - Members and select Confirm on the new user's account:

![image](https://user-images.githubusercontent.com/107972707/209692032-84f9f400-f7e5-466b-ad5d-f83e945fdc74.png)

* You will be shown a pop-up regarding verifying the user's fingerprint. Click confirm.
* Once confirmed, your end-user will be emailed of the confirmation they have access to your organization:

![image](https://user-images.githubusercontent.com/107972707/209692238-9fd3f783-b9da-419c-81bf-df24aff75eab.png)

* They may need to logout/login to see their new collections. 
* Once logged-in, they should see your organization on the left-hand side:

![image](https://user-images.githubusercontent.com/107972707/209693267-fad53cb6-3e52-43a1-8249-bb20b89ec163.png)

## How-To Setup Emergency Access
* In case an employee was hit by a bus, or is no longer with the company. Emergency access will need to be configured if they have two-factor deployed. You WILL NOT have access to their passwords if two-factor is enabled. Emergency access is a way to bypass that. 
* I'll be demonstrating how to setup emergency access from the end-user's POV
* Log into BitWarden: https://bitwarden.example.com (replace example.com with your domain)
* Click the User Profile icon in the top-right and select Account Settings:

![image](https://user-images.githubusercontent.com/107972707/209693799-37159fa2-e881-427b-b2db-a33ea6370ed2.png)

* Click Emergency Access on the left-hand side:

![image](https://user-images.githubusercontent.com/107972707/209693845-823f992a-8a22-4767-8d3e-94064fcfc34a.png)

* Click Add emergency contact:

![image](https://user-images.githubusercontent.com/107972707/209693888-2b42c9d2-ccfb-4e46-9dd2-28b7945a7e5e.png)

* Input your supervisor's email address, select Takeover, and have the wait time be 7 days (I use 7 days in case an individual was somehow hacked, and this gives us a few days to make sure their account is safe):

![image](https://user-images.githubusercontent.com/107972707/209694058-f7172b23-d37d-46a2-bcfc-11cc341d0e1c.png)

* The supervisor should receive an email notifying them of said emergency access:

![image](https://user-images.githubusercontent.com/107972707/209694148-46563724-6659-4a12-adb0-e3c60052580e.png)

* The supervisor will need to input their master password to confirm:

![image](https://user-images.githubusercontent.com/107972707/209694235-f4890c09-266a-47f5-b764-57d26b0035f0.png)

* The supervisor can verify the confirmation by clicking the user profile in the top-right and selecting 'Account Settings':

![image](https://user-images.githubusercontent.com/107972707/209694321-f64b61cb-7ff1-43dd-b88c-b18a90bfde9e.png)

* Click Emergency Access and verify your employee is showing in your Designated as emergency contact list:

![image](https://user-images.githubusercontent.com/107972707/209694372-cb6e0f6c-38f5-4a30-951a-01cc3b6e54b8.png)

## How-To Create a Collection
* Collections are kind of like file shares. You can set up collections to where a department may have their own collection and one or many people have access to more than one collection.
* Depending on how large your organization is, you may want to use groups to manage a user's access to collections. I do this regardless of the size of the organization. So, if I have an HR collection, I would create an HR Group for said collection. So, if someone were to ask me for access to a collection, I'll just add the user to the group affiliated with said collection.

### Step 1. Create Collection
* Browse to your Self-Hosted instance: https://bitwarden.example.com (replace example.com with your domain)
* Click Organization - Manage - Collections:

![image](https://user-images.githubusercontent.com/107972707/209703066-e99a90b0-44f5-4a4a-9cd8-5c8dfa2bb629.png)

* Click New Collection:

![image](https://user-images.githubusercontent.com/107972707/209703124-d34b0ff3-cd48-470e-b10f-e69cb95d43e0.png)

* In my example, I want to create an 'IT' collection. So, I'll input the name 'IT' and click Save:

![image](https://user-images.githubusercontent.com/107972707/209703316-5b5baf7e-71df-421e-80b9-c91d03143a42.png)

### Step 2. Create Group Affiliated W/ Collection 
* Browse to your Self-Hosted instance: https://bitwarden.example.com (replace example.com with your domain)
* Click Organization - Manage - Groups:

![image](https://user-images.githubusercontent.com/107972707/209702872-34ec61a7-d48b-4436-af88-351ef789e740.png)

* Click New Group:

![image](https://user-images.githubusercontent.com/107972707/209703377-d9f45701-0c44-4cd3-b9fc-32be89790c2e.png)

* In Step 1, I created an IT Collection. I would like to create an IT group affiliated with said collection.
* I'll input the name 'IT' and select the IT collection under Access Control, like so:

![image](https://user-images.githubusercontent.com/107972707/209703501-00e6d0bc-8a5c-448c-88e8-3160f7651038.png)

### Step 3. Add Users to Group
* Once the group has been created, you can now add the individuals to said group that require access to your new collection. 
* Click Organizations - Manage - Members:

![image](https://user-images.githubusercontent.com/107972707/209703677-5f20ef7f-6cc9-4132-9d9e-373532520b71.png)

* Select the user that will be added to your newly created group by selecting the user and clicking Groups:

![image](https://user-images.githubusercontent.com/107972707/209703773-5b38da59-4b46-4cea-b2cc-cf881184b865.png)

* I want this user added to my 'IT' group that I created in Step 2:

![image](https://user-images.githubusercontent.com/107972707/209703844-e7879e37-9323-4b84-9cdf-329e2d6104b6.png)

* They may need to logout/login to see their new collection.

## How-To Add User to Collection
* As mentioned in 'How-To Create a Collection', I use groups to manage my collection access. So, the user will need to be added to the affiliated group with said collection.
* Browse to your Self-Hosted instance: https://bitwarden.example.com (replace example.com with your domain)
* Click Organizations - Manage - Members:

![image](https://user-images.githubusercontent.com/107972707/209703677-5f20ef7f-6cc9-4132-9d9e-373532520b71.png)

* Select the user that require their group membership to be updated and select Groups:

![image](https://user-images.githubusercontent.com/107972707/209703773-5b38da59-4b46-4cea-b2cc-cf881184b865.png)

* I want this user added to the 'IT' group that has access to the 'IT' collection:

![image](https://user-images.githubusercontent.com/107972707/209703844-e7879e37-9323-4b84-9cdf-329e2d6104b6.png)

* Click Save
* The user may need to logout/login to see the new collection.

# Software Management
* this section is for individuals who need to aid end-users in deploying software to their devices (e.g., computers, phones, etc).
* Yes, you can do this with an MDM but some of us work on little to zero budgets.
## How-To Setup BitWarden on Mobile Device
### Step 1. Download BitWarden App from App Store
* Download BitWarden from their device's App Store
### Step 2. Configure Settings for Self-Hosted Instance
* Once installed, open the App
* You cannot take screenshots within the application, which is unfortunate. Anyways, click the gear icon in the top-right corner
* Server URL: https://bitwarden.example.com (replace example.com with your domain)
* Click Save
### Step 3. Login
* Once settings have been updated, have the end-user input their email address & Master Password
* Upon sign-in, if they have 2FA enabled, they'll need to go through that process. 

## How-To Setup BitWarden on Browser
* You can implement extensions through Group Policy, but I will assume that is not the case for everyone
### Step 1. Download BitWarden Browser Extension
* Dependent on your browser, install the BitWarden extension based on your browser's web store:

![image](https://user-images.githubusercontent.com/107972707/209696404-d340ee37-a3eb-4c6c-8440-737fe287348b.png)

* Click Add Extension:

![image](https://user-images.githubusercontent.com/107972707/209696434-52831c26-fca2-4174-8c78-642436500832.png)

### Step 2. Configure Settings for Self-Hosted Instance
* Once installed, open the extension and click Settings:

![image](https://user-images.githubusercontent.com/107972707/209696572-01742fb9-5740-4828-b567-bf7cfce00bf7.png)

* Input your self-hosted URL and click Save: 

![image](https://user-images.githubusercontent.com/107972707/209696629-474507ed-926a-4635-9e17-91172a9e4af5.png)

### Step 3. Login
* Input your Email Address and click Continue:

![image](https://user-images.githubusercontent.com/107972707/209696711-48bb911f-3ad8-495a-98e1-61aaedc15252.png)

* Input your master password and click Log in:

![image](https://user-images.githubusercontent.com/107972707/209696771-3db3d413-04e9-4697-8827-d4d613965c4e.png)

* If you/they have 2FA enabled, you will be prompt to do that now. In my case, it's asking if I would like to open the popup in a new window, I'm clicking Yes as it will close on me if I were to check my email:

![image](https://user-images.githubusercontent.com/107972707/209696884-002e1605-5430-428b-abaa-8950f4493957.png)

* I'll need to open my email to retrieve my 6 digit code. Once inputted, select Remember me and Continue:

![image](https://user-images.githubusercontent.com/107972707/209697173-b62084a0-73cf-417a-8869-031eff9052fe.png)

* Success!:

![image](https://user-images.githubusercontent.com/107972707/209697275-e329468d-ef5f-4cdd-989f-4d7a0419c61c.png)

## How-To Setup BitWarden on Computer
* Yes, this can also be automated via GPO, MDM, etc. I'll be demonstrating the manual process. 
* Dependent on the individual, they may want to use the Desktop version of the software as some people are familiar using desktop applications for password managers (e.g., KeePass). 
### Step 1. Install the App
* Download the desktop application here: https://bitwarden.com/download/
* Select your OS:

![image](https://user-images.githubusercontent.com/107972707/209697523-46480723-137c-489e-99e8-ba4fff49440e.png)

* Open the installer and click Install (IIRC it may not require admin privileges if you install only for the current user):

![image](https://user-images.githubusercontent.com/107972707/209697582-78ede204-471f-4539-aa5d-535ac9cb947a.png)

* Check Run BitWarden and select Finish:

![image](https://user-images.githubusercontent.com/107972707/209697676-38ada149-6ae0-4c28-94e0-fed0061dd1a5.png)

### Step 2. Configure Settings for Self-Hosted Instance
* Once the app is open, click Settings in the top-left corner:

![image](https://user-images.githubusercontent.com/107972707/209697772-1032a479-82ef-4a36-9b65-3ab3d66b6a55.png)

* Input your self-hosted URL: https://bitwarden.example.com (replace example.com with your domain):

![image](https://user-images.githubusercontent.com/107972707/209697839-f03aab49-7bf0-4982-8123-671d3814a607.png)

### Step 3. Login
* Input email address, Check Remember email, and click Continue:

![image](https://user-images.githubusercontent.com/107972707/209698050-caac200f-26d8-417e-915b-427b13ab02aa.png)

* Input Master Password and click Log in:

![image](https://user-images.githubusercontent.com/107972707/209698099-12db8f81-0471-4f5e-8952-a5c587ceccb2.png)

* If you/they have 2FA enabled, they'll need to access said 2FA method. In my case, I'll need to access my email to grab the 6-digit code:

![image](https://user-images.githubusercontent.com/107972707/209698236-30b64080-0efa-4271-8921-4849a050b43e.png)

* Success!:

![image](https://user-images.githubusercontent.com/107972707/209698252-6acd7f18-876f-4083-bcf7-3f9bdf6f7226.png)

