# Overview
The first domain controller will be create in Hyper-V. Ensure the network is setup and working properly; follow [these](HyperV Networking) instructions

## Prep software

* Download a Windows Server 2019 from [my visual studio](https://my.visualstudio.com/Downloads?q=Windows%20Server%202019%20(updated%20Nov%202022)&pgroup=)
* Copy Windows Server 2019 Datacenter, and versions 1903, 1909, 2004, and 20H2 - Retail Key to test file

## Prep Hyper-V network

1. Open Hyper-V Manager
1. In right pane, click Virtual Switch Manager...
1. In Virtual Switch Manager window:

1. > > Select New virtual network switch
1. > > Select External, the click create Virtual switch
1. > > Give the virtual switch a name....such as external network
1. > > select the wireless external network
1. > > Click Apply. (this may interrupt internet connectivity for a short bit)

Create Hyper-V Virtual Machine using these settings.

Expand Hyper-V Manager
Right click computer name --> New \ Virtual Machine
Give it a name that reflectsyour lab name (eg. LAB-DC1)
Generation: 2
Assign Memory: 4096mb with Dynamic Memory off
Network: Connect to External network. (the one you created earlier)
Virtual Hard Disk: 120 GB
Installation an Operating system from bootable CD/ROM

Select Image. Browse to the Server 2019 ISO downloaded earlier
Right click new machine and click Settings
Navigate to Processor

Change to 2 processors
Navigate to Checkpoints

Uncheck Enable Checkpoints
Click OK
Right click new machine and click Connect
When window opens click the power button or Start
If prompted to boot from CD click any key. This can be difficult to catch. try pressing Action-->Reset. Then once prompted click Reset, then immediately click within the black window with mouse and then hit any key to start booting from ISO
When boot to install screen

Click Next
Click Install Now
Type in Serial Key
Select Windows Server 2019 Datacenter (Desktop Experience)
Accept EULA
Click Custom: Install Windows Only
Highlight the Unallocated space, click next
The installation can take some time. 
When complete it will ask for local admin password; type in a password
Done

Setting up Domain controller

Let me know when the above is complete and working before I continue. 