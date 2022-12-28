# System Requirements
* Operating System: Ubuntu LTS 22.04.1
* HDD: 50GB
* RAM: 4GB
* CPU Cores: 2 (1 after performing all the needed updates/configurations)

# Step 1. Create Virtual Machine
* This step assumes you have your network switch adapter already configured.
* Right-click your Hyper-V Manager and select New - Virtual Machine

![image](https://user-images.githubusercontent.com/107972707/209592526-d2270d8e-19e7-4b42-b565-9b919f01e79e.png)

* Specify Name and Location
* * Give your Virtual Machine a name. Your organization may have its own standards of naming. Mine will be named 'ZHLBITWARDEN01'
* * Store the Virtual Machine in the appropriate location unless the default suffices
* * Click Next

![image](https://user-images.githubusercontent.com/107972707/209592966-31e79095-5e1a-4d9a-920a-da67c7a0d1ef.png)


* Specify Generation
* * Select Generation 1 and click Next

![image](https://user-images.githubusercontent.com/107972707/209593132-c96bb72c-d9c8-4a21-8402-27488c85f53d.png)

* Assign Memory
* * Startup Memory: 2048MB
* * Check Use Dynamic Memory for this Virtual Machine

![image](https://user-images.githubusercontent.com/107972707/209593321-d031d6a5-73aa-464d-b490-e0eded428560.png)

* Configure Networking
* * This will vary per person/organization. My network connection is named External Switch
* * Click Next

![image](https://user-images.githubusercontent.com/107972707/209594115-2a37fb85-af33-4656-8051-3c966b96fd14.png)

* Connect Virtual Machine
* * Select Create a virtual hard disk
* * Set the size to 50GB
* * Click Next

![image](https://user-images.githubusercontent.com/107972707/209594392-9861ad4b-3e54-4213-826d-e8a74a141b4d.png)

* Installation Options
* * Select Install an operating system from a bootable CD/DVD-ROM
* * Select your Ubuntu 22.04.1 LTS ISO
* * Click Next

![image](https://user-images.githubusercontent.com/107972707/209594533-9294cae9-a1fa-4314-b21a-9e7758092471.png)

* Summary
* * Click Next

# Step 2. Update VM Core Count
* By default, a new virtual machine is set to 1 core. We need to adjust this to 2. 
* Right-click your newly created VM and click Settings

![image](https://user-images.githubusercontent.com/107972707/209594775-1977b209-1427-4f98-88ef-4091f7873307.png)

* Click Processor on the left-hand side
* Update the Number of virtual processors to 2
* Click Apply and Ok

![image](https://user-images.githubusercontent.com/107972707/209594895-dbe2e2a0-82ab-4295-a18e-d52ceed41482.png)

# [Proceed to Chapter 2](https://github.com/ZacksHomeLab/BitWarden/wiki/Chapter-2:-Operating-System-Setup)
