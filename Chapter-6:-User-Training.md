# Summary of Chapter
This chapter demonstrates how to use BitWarden from the application side of things. It's a big part in training end-users with new services and this documentation will cover said training. 

This chapter is broken down into these sections:
* [About BitWarden](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#about-bitwarden)
* * [What is BitWarden?](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#what-is-bitwarden)
* * [What are Collections?](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#what-are-collections)
* * [Who can see my passwords?](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#who-can-see-my-passwords)

* [Access Management Tutorials](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#access-management-tutorials)
* * [How-To Access BitWarden](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-access-bitwarden)
* * [How-To Setup Emergency Access](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-setup-emergency-access)

* [Password Management Tutorials](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#password-management-tutorials)
* * [How-To Save a Password](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-save-a-password)
* * [How-To Access a Password](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-access-a-password)
* * [How-To Update a Password](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-update-a-password)
* * [How-To Move a Password to Collection](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-move-a-password-to-collection)
* * [How-To Share a Password or File](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-share-a-password-or-file)

* [Advanced Password Management Tutorials](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#advanced-password-management-tutorials)
* * [How-To Fix BitWarden Providing the Wrong Account](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-fix-bitwarden-providing-the-wrong-account)
* * [How-To Enable Autofill on Page Load](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-enable-autofill-on-page-load)
* * [How-To Utilize Custom Fields](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-6:-User-Training#how-to-utilize-custom-fields)

# About BitWarden

## What is BitWarden?
BitWarden is an application that allows you to store sensitive information, such as credit cards, passwords, or other information. Typically, people use the same passwords across multiple sites, which is a huge security risk as data breaches are super common. Once an attacker has a password, they can use said password across all of the popular sites. This is where BitWarden comes in! You can create passwords for every website you have an account for, and it will do all of the remembering for you!

## What are Collections?
Once your setup in BitWarden, you'll notice a section called 'Collections'. Collections are Organization-Wide items. Each person will be assigned to their appropriate collection, and you are able to share said items others that are also assigned to the same collection. It's kind of like a File Server as each department has their own section to share files. It's the same concept but with secure information!

## Who can see my passwords?
This answer is dependent on 'where' the password is saved. Upon saving a password, you are given an option if you would like to save the password into your personal vault or into a collection. If the password is saved in your personal vault, NOBODY can see it, not even IT. If you save the password in a collection, everyone who has access to that collection can see said password.

# Access Management Tutorials
## How-To Access BitWarden
BitWarden is very versatile and can be accessed from anywhere as long as you're connected via VPN, or on-site. You will still have access to your passwords if you're not connected via VPN or on-site. However, in order to sync your changes, you'll need to connect via VPN or go on-site eventually. 

You can access BitWarden from the following methods:
* BitWarden's Web Vault (Web Browser): https://bitwarden.example.com/ (replace example.com with your domain)
* BitWarden's Browser Extension: (If you do not have access to the Browser Extension, see IT for assistance)
* BitWarden's Phone App: (If you would like access to BitWarden on your company phone and do not have the App installed, see IT for assistance)
* BitWarden's Desktop App: (If you prefer using the Desktop Application and you do not have it installed, see IT for assistance).

## How-To Setup Emergency Access
Emergency access is for if you were to forget your master password, we'll be able to help you access your saved password or other important information. 

* Log into BitWarden: https://bitwarden.example.com (replace example.com with your domain)
* Click the User Profile icon in the top-right and select Account Settings:

![image](https://user-images.githubusercontent.com/107972707/209693799-37159fa2-e881-427b-b2db-a33ea6370ed2.png)

* Click Emergency Access on the left-hand side:

![image](https://user-images.githubusercontent.com/107972707/209693845-823f992a-8a22-4767-8d3e-94064fcfc34a.png)

* Click Add emergency contact:

![image](https://user-images.githubusercontent.com/107972707/209693888-2b42c9d2-ccfb-4e46-9dd2-28b7945a7e5e.png)

* Input your supervisor's email address, select Takeover, and have the wait time be 7 days:

![image](https://user-images.githubusercontent.com/107972707/209694058-f7172b23-d37d-46a2-bcfc-11cc341d0e1c.png)

# Password Management Tutorials
## How-To Save a Password
### Example 1. Saving a Password with the Browser Extension
* Let's say you need to create a new login for a website (e.g., Amazon.com).
* Click the Browser Extension and then then pop-out window (this is to make sure the Password Manager doesn't accidently close on you):

![image](https://user-images.githubusercontent.com/107972707/209718942-1266cb5b-19bb-46d1-ace0-f1c240d187e7.png)

* Click Add a Login:

![image](https://user-images.githubusercontent.com/107972707/209718997-43757600-194a-4e98-8466-b5e0126c2d6a.png)

* * Type: Select Login
* * Name: Give this login a name (e.g., Amazon.com)
* * Username: If this login requires an email address, input your Email Address for said website (e.g., My Amazon username is zack@zackshomelab.com, which means my username would be said email address)
* * Password: If you cannot think of a Password (I never can), select the Generate button like so:

![image](https://user-images.githubusercontent.com/107972707/209719168-fa086b8e-be8b-432b-accd-00d36e272032.png)

* * * I like to create long passwords but legible. So, passphrases are my goto! Under Options, select Passphrase:

![image](https://user-images.githubusercontent.com/107972707/209719234-6bfb29aa-18e1-4ece-b56b-2e1cc079ba8a.png)

* * * Number of words: 3
* * * Word Separator: -
* * * Capitalize: CHECK
* * * Include number: CHECK
* * * Scroll up to see your new password and click Select:

![image](https://user-images.githubusercontent.com/107972707/209719361-262df163-183f-4662-9c60-419c66dae523.png)

* * URI 1: Input the URL of your website. In my example, I'm creating an Amazon account so the URL would be: https://www.amazon.com:

![image](https://user-images.githubusercontent.com/107972707/209719550-435f721a-abaa-4147-9248-454b254bb5e1.png)

* * Folder: If you use folders, this would be a good time to place this login in your predefined folder. If you do not have one, that's fine! You may skip if so.
* * Notes: I tend to give a description as to what this login is used for, such as: "This account is the IT Department's Amazon Account"

![image](https://user-images.githubusercontent.com/107972707/209719649-81e63aa6-b308-41b9-9cde-97ff041b5076.png)

* * Custom Fields: For now, you may skip this. I cover how to use Custom Fields in this document if you're curious!
* * Ownership: Who may see this password?
* * * Is this a personal account? If so, leave the 'who owns this item?' as your email address
* * * Is this an account used by more than one person (e.g., your department)? If so, select Your company in the drop-down like so:

![image](https://user-images.githubusercontent.com/107972707/209719853-9e8bb000-ff46-4814-9dac-6c94984bff3a.png)

* * * Select what collection the account belongs to, like so (in my example, I want IT to have access to the account, so I'll select my IT collection):

* * Click Save

![image](https://user-images.githubusercontent.com/107972707/209719925-1661602b-66ea-4c51-b625-2a0c79fa8096.png)

* Once saved, it's one less thing you have to remember!

### Example 2. Saving a Password with the Web Vault
* Let's say you need to create a new login for a website (e.g., Amazon.com).
* Browse to our Web Vault: https://bitwarden.example.com (replace example.com with your domain)
* Sign-in with your BitWarden Username & Master Password:

![image](https://user-images.githubusercontent.com/107972707/209720421-f49617bc-368c-4aad-b629-7cd53e811d11.png)

* You may need to input your two-factor code if prompted: 

![image](https://user-images.githubusercontent.com/107972707/209720530-fdaa6822-963f-41c2-86c7-238546cbc078.png)

* Once signed-in, click Add item in the top-right:

![image](https://user-images.githubusercontent.com/107972707/209721862-2c976bab-8469-48ab-a347-cc76f6a99020.png)

* * What type of item is this: Select Login
* * Name: Give this login a name (e.g., Amazon.com)
* * Folder: If you use folders, this would be a good time to place this login in your predefined folder. If you do not have one, that's fine! You may skip if so.
* * Username: If this login requires an email address, input your Email Address for said website (e.g., My Amazon username is zack@zackshomelab.com, which means my username would be said email address)
* * Password: If you cannot think of a Password (I never can), select the Generate button like so (you cannot customize the type of generated passwords in the Web Vault like you can with the Browser Extension):

![image](https://user-images.githubusercontent.com/107972707/209720888-0f7d1dbf-52ea-4ad8-a6f7-ef84c9793c66.png)

* * Authenticator key (TOTP): This is an advanced feature. We are capable of using BitWarden as our two-factor source for passwords (i.e., it creates the 6-digit code for you, like the text messages you get for signing into your email). Skip this for now. 
* * URI 1: Input the URL of your website. In my example, I'm creating an Amazon account so the URL would be: https://www.amazon.com:
* * Match detection: This is advanced feature which I demonstrate how to use in the Advanced Password Manage Tutorials. Skip for now. 

![image](https://user-images.githubusercontent.com/107972707/209721220-181b41c7-70a7-4a97-9efc-0a770c60a67f.png)

* * Notes: I tend to give a description as to what this login is used for, such as: "This account is the IT Department's Amazon Account"
* * Custom Fields: For now, you may skip this. This is an advanced feature that I cover in the Advanced Password Manage Tutorials. You can read those if you're curious on how to use this!
* * Ownership: Who may see this password?
* * * Is this a personal account? If so, leave the 'who owns this item?' as your email address
* * * Is this an account used by more than one person (e.g., your department)? If so, select Your company in the drop-down like so:

![image](https://user-images.githubusercontent.com/107972707/209721583-0278f3cb-78f8-465a-8250-53982f8a51b8.png)

* * * Select what collection the account belongs to, like so (in my example, I want IT to have access to the account, so I'll select my IT collection):

* * Click Save

![image](https://user-images.githubusercontent.com/107972707/209721549-1baa9dd9-d4b7-4d9d-bb59-89e5421a3425.png)

* Once saved, it's one less thing you have to remember!

## How-To Access a Password

### Example 1. How-To Access a Password via Browser Extension
* Let's say someone has asked you to log into the Department's Amazon account to purchase an item.
* Click the Browser Extension and then search for 'Amazon', like so:

![image](https://user-images.githubusercontent.com/107972707/209722413-eb6f7a05-2530-4f50-b8cc-520ff28e8804.png)

* If the login has the URI configured correctly, you can browse to Amazon.com from the BitWarden extension like so!:

![image](https://user-images.githubusercontent.com/107972707/209722293-a7eb4510-a597-4b7f-ad9c-b74d6bfb9df0.png)

* As you can see, it took me to Amazon.com:

![image](https://user-images.githubusercontent.com/107972707/209722326-9786f7e6-cf0f-421f-abeb-9e3a0e6be7bf.png)

* Click Login on Amazon's web page:

![image](https://user-images.githubusercontent.com/107972707/209722362-ce0c50b8-3fd5-475d-b18f-8988c6e287b0.png)

* Again, if the Amazon URL was attached to the Login via URI, you should be able to see the Amazon credentials appear in your extension, like so:

![image](https://user-images.githubusercontent.com/107972707/209722498-8f246fec-45e1-4760-a922-1cb3bc35fb16.png)

* Left-click the account in BitWarden's extension to populate the Email in Amazon's website, like sO:

![image](https://user-images.githubusercontent.com/107972707/209722568-0dcd2951-c6e2-4ddc-b916-b96eb85f3f8d.png)

* Click Continue:

![image](https://user-images.githubusercontent.com/107972707/209722610-bbb22f99-2ec5-4417-842d-329e431613d7.png)

* The extension should then populate the password for you. If the extension does NOT populate the extension, you can copy the password by clicking the Browser Extension and selecting the 'Copy Password' icon, like so:

![image](https://user-images.githubusercontent.com/107972707/209722673-08cf2e01-3017-43fd-bcdb-6b0e2ea51f50.png)

* Once you've entered the password, Sign in!

![image](https://user-images.githubusercontent.com/107972707/209722727-795d9267-c78e-4ec9-9922-1fab621f1ba4.png)

### Example 2. How-To Access a Password via Web Vault
* Let's say someone has asked you to log into the Department's Amazon account to purchase an item.
* Browse to our Web Vault: https://bitwarden.example.com (replace example.com with your domain)
* Sign-in with your BitWarden Username & Master Password:

![image](https://user-images.githubusercontent.com/107972707/209720421-f49617bc-368c-4aad-b629-7cd53e811d11.png)

* You may need to input your two-factor code if prompted: 

![image](https://user-images.githubusercontent.com/107972707/209720530-fdaa6822-963f-41c2-86c7-238546cbc078.png)

* Once signed-in, search for 'Amazon' on the left-hand side:

![image](https://user-images.githubusercontent.com/107972707/209722921-da262f00-57e7-4d1a-a074-9333227d346d.png)

* If the login has the URI configured correctly, you can browse to Amazon.com from the Web Vault like so!:

![image](https://user-images.githubusercontent.com/107972707/209722954-271dc946-961a-4fa9-a7b2-b6b7bb6166e3.png)

* As you can see, it took me to Amazon.com:

![image](https://user-images.githubusercontent.com/107972707/209722326-9786f7e6-cf0f-421f-abeb-9e3a0e6be7bf.png)

* Click Login on Amazon's web page:

![image](https://user-images.githubusercontent.com/107972707/209722362-ce0c50b8-3fd5-475d-b18f-8988c6e287b0.png)

* Browse back to the Web Vault and select Copy Username:

![image](https://user-images.githubusercontent.com/107972707/209723022-4b07e666-81b6-4787-872e-21153bc86ed3.png)

* Click Continue on Amazon's website

![image](https://user-images.githubusercontent.com/107972707/209722610-bbb22f99-2ec5-4417-842d-329e431613d7.png)

* Browse back to the Web Vault and select Copy Password:

![image](https://user-images.githubusercontent.com/107972707/209723103-b39ca17f-8c5b-41fc-b6a7-4af33c852bb7.png)

* Paste the Password on Amazon's website and click Sign-in!:

![image](https://user-images.githubusercontent.com/107972707/209722727-795d9267-c78e-4ec9-9922-1fab621f1ba4.png)

## How-To Update a Password
### Example 1: How-To Update a Password via Browser Extension
* Let's say you need to update a login within the BitWarden Browser Extension. I'll be using my Amazon Account for this example.
* This assumes I've selected 'Reset Password' via Amazon's website and I'm going through the process of generating a new password for my account.
* Open the Browser Extension and search for the login you'd like to update (in my example, I'll be searching for my Amazon login):

![image](https://user-images.githubusercontent.com/107972707/209724336-78ea12a5-47cd-493c-bfa9-1dfc4ae61306.png)

* Click the Login to open it. Once opened, click Edit in the top-right:

![image](https://user-images.githubusercontent.com/107972707/209724371-168664a0-b8d6-4376-ad8a-65cb4daba5b4.png)

* Now, you may update the username, password, notes, or whatever is required to be updated. In my example, I want to update the password. So, I'll click the generate password button like so:

![image](https://user-images.githubusercontent.com/107972707/209724444-f100d0c8-aad7-4780-9399-51c2cf286e74.png)

* It will ask me if I want to overwrite the password, and yes I do!:

![image](https://user-images.githubusercontent.com/107972707/209724493-0194bc21-1025-4322-8892-634b911dc38e.png)

* Upon open, the password will be automatically generated. I'll click Select to update the password:

![image](https://user-images.githubusercontent.com/107972707/209724592-64a731e7-fa2d-462f-b86e-9c030c44ff2e.png)

* Click Save in the top-right to save your changes:

![image](https://user-images.githubusercontent.com/107972707/209724623-664cc8ab-3a60-4598-98f4-dd749e028ae0.png)

* NOTE: if someone wants to access the password immediately after you updated the login, the person will need to resync their BitWarden application. Which can be done by performing these steps:
* * Open the BitWarden Browser Extension and click Settings in the bottom-right:

![image](https://user-images.githubusercontent.com/107972707/209724736-0523e134-5bf3-4071-9600-03631fc7802a.png)

* * Click Sync:

![image](https://user-images.githubusercontent.com/107972707/209724764-dc349174-f0e9-4920-af11-8869139d6de1.png)

* * Click Sync vault now:

![image](https://user-images.githubusercontent.com/107972707/209724782-76ba8d63-448d-4540-9aae-8b0116e8bd19.png)

### Example 2: How-To Update a Password via Web Vault
* Let's say you need to update a login within the BitWarden Web Vault. I'll be using my Amazon Account for this example.
* This assumes I've selected 'Reset Password' via Amazon's website and I'm going through the process of generating a new password for my account.
* Browse to our Web Vault: https://bitwarden.example.com (replace example.com with your domain)
* Sign-in with your BitWarden Username & Master Password:

![image](https://user-images.githubusercontent.com/107972707/209720421-f49617bc-368c-4aad-b629-7cd53e811d11.png)

* You may need to input your two-factor code if prompted: 

![image](https://user-images.githubusercontent.com/107972707/209720530-fdaa6822-963f-41c2-86c7-238546cbc078.png)

* Once signed-in, search for the login you'd like to update on the left-hand side (in my example, I want to update my Amazon account):

![image](https://user-images.githubusercontent.com/107972707/209724971-bb36b48e-5393-4410-95af-42d16e1ae666.png)

* Click the Login to Edit it:

![image](https://user-images.githubusercontent.com/107972707/209725038-afbd3aba-06a0-42bd-8a75-2b8e2cdcaae5.png)

* Now, you may update the username, password, notes, or whatever is required to be updated. In my example, I want to update the password. So, I'll click the generate password button like so:

![image](https://user-images.githubusercontent.com/107972707/209725082-2892939b-abf9-423f-ac56-bc0cadf7aa89.png)

* It will ask me if I want to overwrite the password, and yes I do!:

![image](https://user-images.githubusercontent.com/107972707/209725103-33b39e83-a24f-40ad-9546-bfe27cf621d2.png)

* Again, these instructions assume I have clicked 'Reset Password' on Amazon's website. So, I'll need to copy this password from BitWarden's Web Vault and input it on Amazon's Reset Password website. I copy the password by pressing the Copy Password button, like so:

![image](https://user-images.githubusercontent.com/107972707/209725234-f691098b-7a1d-480a-9cbf-cfdc596d998e.png)

* Once I've updated my Password on Amazon's website, I can confidently click 'Save' on BitWarden's Web Vault:

![image](https://user-images.githubusercontent.com/107972707/209725286-d1081de3-b0f8-4958-b0e6-043b3c51c072.png)

* NOTE: if someone wants to access the password immediately after you updated the login, the person will need to resync their BitWarden application. Which can be done by performing these steps:
* * Open the BitWarden Browser Extension and click Settings in the bottom-right:

![image](https://user-images.githubusercontent.com/107972707/209724736-0523e134-5bf3-4071-9600-03631fc7802a.png)

* * Click Sync:

![image](https://user-images.githubusercontent.com/107972707/209724764-dc349174-f0e9-4920-af11-8869139d6de1.png)

* * Click Sync vault now:

![image](https://user-images.githubusercontent.com/107972707/209724782-76ba8d63-448d-4540-9aae-8b0116e8bd19.png)

## How-To Move a Password to Collection
### Example 1. How-To Move a Password to Collection via Browser Extension
* Let's say you accidently saved a password to your personal vault, but you meant to save it into your department's collection. How do you fix that?
* Open your BitWarden Browser Extension and search for the login that requires moving (I'm using my Amazon Account as an example): 

![image](https://user-images.githubusercontent.com/107972707/209725756-be0f9deb-1a58-4458-a607-2b39ad07dd2b.png)

* Click the Login to open it
* Once opened, scroll and select 'Move to organization':

![image](https://user-images.githubusercontent.com/107972707/209725828-83d3663c-3130-46ff-b1e2-537227bc13d3.png)

* Select the Collection this login will be affiliated with (In my example, I want to share this login with IT):

![image](https://user-images.githubusercontent.com/107972707/209725869-5ec33a35-c876-440b-bf6f-22ed1a0da7bd.png)

* Click Move:

![image](https://user-images.githubusercontent.com/107972707/209725901-aa5245a5-df16-4856-b147-805ade53380a.png)

* NOTE: if someone wants to access the login immediately after you moved the login, the person will need to resync their BitWarden application. Which can be done by performing these steps:
* * Open the BitWarden Browser Extension and click Settings in the bottom-right:

![image](https://user-images.githubusercontent.com/107972707/209724736-0523e134-5bf3-4071-9600-03631fc7802a.png)

* * Click Sync:

![image](https://user-images.githubusercontent.com/107972707/209724764-dc349174-f0e9-4920-af11-8869139d6de1.png)

* * Click Sync vault now:

![image](https://user-images.githubusercontent.com/107972707/209724782-76ba8d63-448d-4540-9aae-8b0116e8bd19.png)

### Example 2. How-To Move a Password to Collection via Web Vault
* Let's say you accidently saved a password to your personal vault, but you meant to save it into your department's collection. How do you fix that?
* Browse to our Web Vault: https://bitwarden.example.com (replace example.com with your domain)
* Sign-in with your BitWarden Username & Master Password:

![image](https://user-images.githubusercontent.com/107972707/209720421-f49617bc-368c-4aad-b629-7cd53e811d11.png)

* You may need to input your two-factor code if prompted: 

![image](https://user-images.githubusercontent.com/107972707/209720530-fdaa6822-963f-41c2-86c7-238546cbc078.png)

* Once signed-in, search for the login you'd like to move to collection on the left-hand side (in my example, I want to move my Amazon account):

![image](https://user-images.githubusercontent.com/107972707/209724971-bb36b48e-5393-4410-95af-42d16e1ae666.png)

* Once you've found your login, on the right-hand side of said login, select Move to Organization, like so:

![image](https://user-images.githubusercontent.com/107972707/209726348-19cf7448-d6d1-4779-8f35-7e1da0e298ff.png)

* Select the Collection this login will be affiliated with (In my example, I want to share this login with IT), and click Save:

![image](https://user-images.githubusercontent.com/107972707/209726417-27d0a1fe-374e-4689-8a9e-567d09e78d24.png)

* NOTE: if someone wants to access the login immediately after you moved the login, the person will need to resync their BitWarden application. Which can be done by performing these steps:
* * Open the BitWarden Browser Extension and click Settings in the bottom-right:

![image](https://user-images.githubusercontent.com/107972707/209724736-0523e134-5bf3-4071-9600-03631fc7802a.png)

* * Click Sync:

![image](https://user-images.githubusercontent.com/107972707/209724764-dc349174-f0e9-4920-af11-8869139d6de1.png)

* * Click Sync vault now:

![image](https://user-images.githubusercontent.com/107972707/209724782-76ba8d63-448d-4540-9aae-8b0116e8bd19.png)

## How-To Share a Password or File
* Let's say you need to share a login with someone, but they don't have access to the login via BitWarden (e.g., the login resides in your personal vault). 
* BitWarden comes with a 'Send' feature which allows you to securely share credentials or files between other individuals in your organization, regardless if they have a BitWarden account or not. 
* Open the BitWarden Browser Extension and select Send at the bottom:

![image](https://user-images.githubusercontent.com/107972707/209727641-db6db336-53f2-4ac6-ae95-3b588eea1282.png)

* Click the + in the top-right to start a new Send:

![image](https://user-images.githubusercontent.com/107972707/209727774-1c4b4e1d-8d00-47a8-9ad5-a3e7425fea2d.png)

* * Give the Send a Name (In my example, I'll be sharing my fake Amazon credentials, so I'll name it Amazon)
* * What type of Send is this? Select Text
* * Text: Since this is login credentials, I'll input the username & password for my fake Amazon account, like so:

![image](https://user-images.githubusercontent.com/107972707/209728016-28248d9c-1917-4476-9be4-4926291b4797.png)

* * Hide this Send's text by default: CHECK
* * Copy this Send's link to clipboard upon save: CHECK

![image](https://user-images.githubusercontent.com/107972707/209728058-bd637385-a343-4d76-b138-6cc71dc84022.png)

* * Click Options
* * Expiration Date: If you're sharing a password, try to select the lowest possible expiration time (e.g., 1 hour)
* * Maximum Access Count: 1
* Click Save

![image](https://user-images.githubusercontent.com/107972707/209728229-308cbdb9-c743-4e5e-a555-bf492762229f.png)

* Upon Save, if you Checked 'Copy this Send's link to clipboard upon save', you should be pass on the URL to the person who requires access to said Send (e.g., pasting the URL to an individual in Microsoft Teams, Email, etc.)

* Example of me opening the Link and clicking Toggle Visibility to view the shared login:

![image](https://user-images.githubusercontent.com/107972707/209728786-df680d50-b767-40ea-b675-c7985c38eec3.png)

# Advanced Password Management Tutorials
## How-To Fix BitWarden Providing the Wrong Account
* When it comes to working for a company, it's common to have logins for multiple services, like so:
* * https://bitwarden.example.com
* * https://www.example.com
* * https://vpn.example.com
* By default, BitWarden will treat all of the above websites as the same website. If you have a different login for each of the above website, BitWarden will more than likely auto-fill the wrong username & password. How do you fix BitWarden to distinguish between each of the above websites?
* In my example, I will have a login account for the following websites:
* * https://bitwarden.zackshomelab.com
* * https://www.zackshomelab.com
* * https://vpn.zackshomelab.com
* As you can see, BitWarden thinks all three of my logins are for https://bitwarden.zackshomelab.com, which is wrong!:

![image](https://user-images.githubusercontent.com/107972707/209743337-4f62bc24-930d-4c58-870f-1bef7548193b.png)

* I only want login bitwarden.zackshomelab.com to appear. In order to do this, I'll need to perform the following steps on all three logins:
* Search for the login (e.g., bitwarden.zackshomelab.com), and click it:

![image](https://user-images.githubusercontent.com/107972707/209743412-ae2d714f-febf-4320-a509-0f7c3c215bc3.png)

* Click Edit in the top-right:

![image](https://user-images.githubusercontent.com/107972707/209743456-4bf8932b-a14f-4911-8ca3-c97b14468487.png)

* Within URI, click the gear icon to update its settings, like so:

![image](https://user-images.githubusercontent.com/107972707/209743495-9610c411-8262-4eb1-9765-115fd292f98b.png)

* Change the 'Default match detection' to 'Host' and click Save:

![image](https://user-images.githubusercontent.com/107972707/209743539-57f381fb-ac01-4599-99fe-c694433d0e1f.png)

* I'll repeat this process for the other 2 logins:
* * vpn.zackshomelab.com
* * www.zackshomelab.com
* Once i've updated the above logins, I now only have 1 login for bitwarden.zackshomelab.com!:

![image](https://user-images.githubusercontent.com/107972707/209745385-9d14cd3a-5a5e-48b2-b758-8942db21edd4.png)

## How-To Enable Autofill on Page Load
* If you would like BitWarden to automatically load your username/passwords upon loading a page, follow these steps!
* Open the Browser Extension and click Settings:

![image](https://user-images.githubusercontent.com/107972707/209734791-8659334d-c1b4-4473-8f4d-6ec67e9244f8.png)

* Scroll and click Options under Other:

![image](https://user-images.githubusercontent.com/107972707/209734828-55132f2b-f65e-46af-ae24-07a047181d56.png)

* Scroll and Check Auto-fill on page load:

![image](https://user-images.githubusercontent.com/107972707/209734870-b73d551e-7b98-4018-a340-cb799a90186a.png)

* Verify Default autofill setting for login items is set to Auto-fill on page load:

![image](https://user-images.githubusercontent.com/107972707/209734894-e75344d5-dfd6-4b84-b251-bd1d588faaec.png)

* Settings are saved automatically!

## How-To Utilize Custom Fields
* Custom Fields allow you to do pretty advanced things, such as checking the 'remember me' button, so you don't have to. 
* In this example, I'll demonstrate how to check 'Remember Me' on one of my logins automatically.

### Step 1. Open Login in Edit Mode
* First, I'll need to open the BitWarden Extension and select Popout:

![image](https://user-images.githubusercontent.com/107972707/209746952-d5970a3f-917d-4d95-83c4-6659fda5ddf6.png)

* I will search and open my 'Private Emai' Login within BitWarden:

![image](https://user-images.githubusercontent.com/107972707/209747057-1bd5c5af-b5ff-4f48-801d-78df11b1d941.png)

* Click Edit:

![image](https://user-images.githubusercontent.com/107972707/209747079-975cf4cf-9374-4fc1-bc81-a19b21136118.png)

* Proceed to Step 2

### Step 2. Retrieve Checkbox ID
* With my login in Edit mode, I can now move to the login page of the website I want to automate. 
* I want BitWarden to check the 'Keep me signed in' button for this login:

![image](https://user-images.githubusercontent.com/107972707/209747186-8feb4cd9-14cc-4f45-ae7a-4d2347ddaf91.png)

* To do so, I'll need to grab the Checkbox's ID. Which can be done by right clicking the checkbox and selecting 'Inspect':

![image](https://user-images.githubusercontent.com/107972707/209747445-e7a021af-5b34-488a-841b-ed5c1ad1071b.png)

* Upon inspection, a window like so is opened up:

![image](https://user-images.githubusercontent.com/107972707/209747681-dbaa6d06-b9c3-4f7a-8d04-98a371cabb49.png)

* Where my mouse is located, you'll see an id="keepMeSignedIn". I'll need to copy the 'keepMeSignedIn' and input this within BitWarden.

### Step 3. Input CheckBox ID in BitWarden
* Browse to the edited Login within BitWarden from Step 1.
* Scroll and under Custom Fields, select Boolean:

![image](https://user-images.githubusercontent.com/107972707/209747839-a2787f79-e4c5-4906-beb7-14493e79cf0c.png)

* Click New Custom field:

![image](https://user-images.githubusercontent.com/107972707/209747898-3a0638ff-1f3a-4657-986d-7298b5eec136.png)

* I'll need to input the ID from Step 2, which was **KeepMeSignedIn** and check the box next to it, like so:

![image](https://user-images.githubusercontent.com/107972707/209747975-38d0c1e2-925e-49be-86c7-8331ea9be0a8.png)

* Click Save:

### Step 4. Test Automation
* Now that I have the 'Keep me signed in' button added to my login, I'll search for my login within the BitWarden Extension and launch the website, like so:

![image](https://user-images.githubusercontent.com/107972707/209748095-328e10bf-c60f-4d47-9d2b-c5f06157e446.png)

* BitWarden populated everything!:

![image](https://user-images.githubusercontent.com/107972707/209748128-aef1fd7c-64f2-419f-92d2-a812930e204b.png)
