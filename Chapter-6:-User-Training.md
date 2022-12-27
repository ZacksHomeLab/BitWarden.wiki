# Summary of Chapter
This chapter demonstrates how to use BitWarden from the application side of things. It's a big part in training end-users with new services and this documentation will cover said training. 

This chapter is broken down into these sections:
* About BitWarden
* * What is BitWarden?
* * What are Collections?
* * Who can see my passwords?

* Access Management Tutorials
* * How-To Access BitWarden
* * How-To Setup Emergency Access

* Password Management Tutorials
* * How-To Save a Password
* * How-To Access a Password
* * How-To Update a Password
* * How-To Share a Password

* Advanced Password Management Tutorials
* * How-To Prioritize Logins
* * How-To Enable Autofill on Page Load
* * How-To Utilize Custom Fields

# About BitWarden

## What is BitWarden?
BitWarden is an application that allows you to store sensitive information, such as credit cards, passwords, or other information. Typically, people use the same passwords across multiple sites, which is a huge security risk as data breaches are super common. Once an attacker has a password, they can use said password across all of the popular sites. This is where BitWarden comes in! You can create passwords for every website you have an account for, and it will do all of the remembering for you!

## What are Collections?
Once your setup in BitWarden, you'll notice a section called 'Collections'. Collections are Organization-Wide items. Each person will be assigned to their appropriate collection, and you are able to share said items others that are also assigned to the same collection. It's kind of like a File Server as each department has their own section to share files. It's the same concept but with secure information!

## Who can see my passwords?
This answer is dependent on 'where' the password is saved. Upon saving a password, you are given an option if you would like to save the password into your personal vault or into a collection. If the password is saved in your password vault, NOBODY can see it, not even IT. If you save the password in a collection, everyone who has access to that collection can see said password.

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
## How-To Share a Password