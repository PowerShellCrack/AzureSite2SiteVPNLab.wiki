# Overview
The first domain controller will be create in Hyper-V. Ensure the network is setup and working properly; follow [these](HyperV Networking) instructions

## Prep software

* Download a Windows Server 2019 from [my visual studio](https://my.visualstudio.com/Downloads?q=Windows%20Server%202019%20(updated%20Nov%202022)&pgroup=)
* Copy _Windows Server 2019 Datacenter, and versions 1903, 1909, 2004, and 20H2 - Retail_ Key to test file

## Prep Hyper-V network

1. Open Hyper-V Manager
1. In right pane, click Virtual Switch Manager...
1. In Virtual Switch Manager window:

   1. Select New virtual network switch
   1. Select External, the click create Virtual switch
   1. Give the virtual switch a name....such as external network
   1. select the wireless external network
   1. Click Apply. (this may interrupt internet connectivity for a short bit)

## Create Hyper-V Virtual Machine using these settings.

1. Expand Hyper-V Manager
1. Right click computer name --> New \ Virtual Machine
   1. Give it a name that reflectsyour lab name (eg. LAB-DC1)
   1. Generation: 2
   1. Assign Memory: 4096mb with Dynamic Memory off
   1. Network: Connect to External network. (the one you created earlier)
   1. Virtual Hard Disk: 120 GB
   1. Installation an Operating system from bootable CD/ROM

   1. Select Image. Browse to the Server 2019 ISO downloaded earlier
1. Right click new machine and click Settings
   1. Navigate to Processor

   1. Change to 2 processors
   1. Navigate to Checkpoints

   1. Uncheck Enable Checkpoints
1. Click OK
1. Right click new machine and click Connect
1. When window opens click the power button or Start
1. If prompted to boot from CD click any key. This can be difficult to catch. try pressing Action-->Reset. Then once prompted click Reset, then immediately click within the black window with mouse and then hit any key to start booting from ISO
1. When boot to install screen

   1. Click Next
   1. Click Install Now
   1. Type in Serial Key
   1. Select Windows Server 2019 Datacenter (Desktop Experience)
   1. Accept EULA
   1. Click Custom: Install Windows Only
   1. Highlight the Unallocated space, click next
   1. The installation can take some time. 
   1. When complete it will ask for local admin password; type in a password
1. Done

## Installing Domain controller Role
1. Log into new server
1. Server manager will launch
1. Click Local server on Left
   1. Click on Computer Name 
   1. On popup click Change. 
   1. Set the name to same as Virtual Machine Name (eg. LAB-DC1)
   1. Click ok then Reboot Now
1. Log back into server
1. When server manager launches, Click Manage-->Add Roles and Features
   1. Under server Roles, check Active Directory Domain Services
   1. Click Add Features on popup
1. Click Next through each window
1. Click Install. 
1. Click Close when complete
1. Open Command prompt
   1. Run command: **ipconfig**
   1. Keep command window open
   1. Run command: ncpa.cpl
1. Right click the Network Interface-->properties
   1. Highlight Internet protocol Version 4 (TCP/IPv4)
   1. Click Properties
   1. Select _Use the following IP addresses_
   1. Set each entry to what is displayed in command window
   1. Set Preferred DNS server to Server's IPv4

## Setting up First Domain Controller
1. In Server Manager, you will see a Flag with a Warning symbol next to it. Click it and select _Promote this server to a domain controller_
1. At the Promote DC screen, Select add a new forest
1. Provide a root domain name (Eg. mylab.com)
> Must be as full qualified domain (eg. <second level domain>.<top level domain>)
1. Make all functional levels are at Windows Server 2016
1. Check Domain Name System (DNS) Server
1. Check Global Catalog (GC)
1. Provide recovery password
1. Click all the way through.
> During Prerequisites check, there may be warnings. make sure there are not errors though!