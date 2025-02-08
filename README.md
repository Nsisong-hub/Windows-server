Windows Server Assignment Answers
This report is the  documentation of  my step-by-step process of installing and configuring Windows Server, managing users and groups, implementing security policies, setting up network services, and monitoring server performance.

Part 1: Installation and Initial Configuration
I went to the Microsoft Evaluation Center.
Provided some registration details and sign in.



I Chose Windows Server 2022
Selected ISO format and download it







Step 2: Create a Virtual Machine (VM) in VirtualBox

 I went on to set up my  Virtual Machine to install Windows Server
Opened VirtualBox and clicked New (blue icon)








I gave it the name Windows Server
Choosed Type as Microsoft Windows
Selected Windows 2022 (64-bit) version
Then scrolled down and clicked on finish to  launch my VM










And my VM was successfully created
Next, I navigated and clicked on the settings












I allocated resources
On the General section, the Name, Type and Versions have already been configured, so i left it at that
On the System section, I adjusted the slider to 4GB (4096MB) 
On the Display section, i Kept the slider at 128MB









Now, on the Storage section, i chose Create a virtual hard disk now
Selected VDI (VirtualBox Disk Image) Hard Disk Type
Set Virtual size to 50GB and Actual size to 10.44GB
Then, Choose Dynamically allocated for storage on physical disk









Step 3: Attach the Windows Server ISO
Now, this the part i attached the Windows Server ISO to boot from it
Still in the storage section, i clicked on Empty (under Controller: IDE)
Then, On the right, I clicked the CD/DVD icon  and selected Choose a disk file.
On the network section, Instead or the default NAT setting, I chose Bridge Adapter, so that I can equally manage the windows server from your host machine either through Remote Desktop, SSH, or shared folders.





After selecting the Choose a disk file, i was redirected to My Local machine
I clicked on the tha Download folder  
Selected the Windows Server ISO i downloaded
Navigated down and the clicked on open












The  Windows Server ISO opened in my VM
And i navigated down and clicked Ok










Step 4: Install Windows Server
I clicked Start (green arrow) to boot the VM
Meanwhile, this can also be done by clicking directly on your VM
Waited for Windows Setup to load.










I set the Language  to English
Time and Currency  to English
And Keyboard to US
Navigated down and click next





Then I clicked install now
 






I Selected Windows Server 2022 Standard (Desktop Experience)
And then click Next







I accepted the License Terms 
Clicked Next







Choose Custom: Install Windows Only
I Selected the 50GB disk 
And then clicked Next








I waited for the Windows server to install (this actually took a few minutes). 
After the installation, the VM restarted 




Step 5: Set Up Windows Server
After restarting, I set a password for the Administrator account
And clicked finish






To be able to access my Window server,
I clicked on input inside the VM
Then, selected the keyboard option
Scrolled down and clicked  Insert Ctrl + Alt + Delete inside the VM





I clicked Administrator and enter my password








Yeah, I am happy! 
My  Windows Server is now installed!







Step 6: Set a Static IP Address
To open Network Settings,
I clicked Start, typed Control Panel and opened it
Clicked Network and Sharing Center
And on the left side, I clicked Change adapter settings.
I saw Ethernet (the network connection)
Then, I Right-clicked Ethernet and clicked Properties
I scrolled down, selected Internet Protocol Version 4 (TCP/IPv4)
Then, Double-clicked it
Then, changed the automatic IP setting to
Use the following IP address 
And then configured a static IP address
Afterward, i clicked Ok and Close










 My server now has a fixed IP address!









Step 7: Change the Server Hostname
To open System Settings
I clicked Start and type This PC, Right-clicked it 
Selected Properties
I clicked Advanced system settings (left side).
And in the System Properties window, clicked Change
I located In the Computer Name field and  type: WIN-SERVER-01





