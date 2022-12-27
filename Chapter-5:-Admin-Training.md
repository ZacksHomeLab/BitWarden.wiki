# Summary of Chapter
When it comes to new services, I like to summarize the administrative tasks as my documentation can be a bit overwhelming. This chapter will summarize the administrative tasks for BitWarden.

# User Management
The scenario assumes you need to adjust the number of licenses. You may set a predefined number of users per month, but I tend to save costs as much as I can by updating our licenses as we need to. 

## How-To Add New Users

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
* * From the admin panel (requires your account to be an admin within BitWarden's Global Environments): https://bitwarden.example.com/admin
* * From the Global Environments File on the server (sudo nano /opt/bitwarden/bwdata/env/global.override.env)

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

* * Email Address: Input the person's email address, it must be a real email as they will have to verify it upon creation.
* * User Type:

| Role | Description |
| :--- | :--- |
| User | Assign this role if the person needs access to a collection. They'll be able to add items to their assigned collection(s). |
| Manager | Assign this role if you want this person to be able to add or remove people from their assigned collection(s). |
| Admin | Assign this role if you want this person to be able to manage the organization access, all collections, members, reporting, and security settings. |
| Owner | Assign this role if the individual will be the sole owner of this application. This role will have the ability to control all aspects of the software. |
| Custom | You can create your own custom role with this selection. | 

* * Access Control: Select what collection this user has access to (e.g., Maybe the person works in HR and they need access to the 'HR' collection). You can also select if they should have access to passwords or read-only for said collection. 
* * Click Save (Upon click, the person should receive an email). 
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
* * Input their Name
* * Create a master password
* * Retype said master password
* * Type a master password hint
* * Click Create Account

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
* Log into BitWarden: https://bitwarden.example.com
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




