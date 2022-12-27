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

## How-To Access a Password
## How-To Update a Password
## How-To Share a Password