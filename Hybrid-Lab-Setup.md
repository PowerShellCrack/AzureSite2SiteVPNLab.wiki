# Overview
This lab guide is designed to help anyone that that does not know how to set up a Site-2-Site VPN or a full domain environment with MEM Hybrid Infrastructure (MECM and Intune with CMG). This lab guide will set up a production-like Endpoint Management environment using Azure Compute services with a Azure subscription account, (referred to the Resource Tenant), along with a demo licensed Tenant and your VSE subscription, (referred as the Services Tenant). Then connecting them to a Hyper-V virtual environment, as the on-premises simulation, using a Site-to-Site VPN for a hybrid setup.

## Paths
There are a few paths this guide will take you through, however, you can skip to any areas by using the Table of Contents or Navigation Pane.

* Azure IaaS only lab
* Hybrid Lab (Using S2S VPN)
* Autopilot with Hybrid join capabilities.
* Co-Management over Intranet and Internet
* Azure Virtual Desktop
* Automation and DSC configurations
* Certificate Based Authentication with Onprem Certificate Authority

## Learning Paths
Besides Microsoft documentation and LinkedIn Learning, there are tons of content out there that focuses on Endpoint Management. Here is a collection of content that is very helpful:

* [Microsoft Endpoint Manager Blog - Microsoft Tech Community](https://techcommunity.microsoft.com/t5/microsoft-endpoint-manager-blog/bg-p/MicrosoftEndpointManagerBlog) 
* [Blog | System Center Dudes](https://systemcenterdudes.com/blog) 
* [Blog - Prajwal Desai](https://www.prajwaldesai.com/blog/) 
* [Infrastructure Management Blog (tamilkovan.com)](https://tamilkovan.com/) 
* [A Square Dozen-A Square Dozen | A. Gross Blog](https://www.asquaredozen.com/) 
* [The Deployment Bunny -- OS Deployment, Virtualization, Microsoft based Infrastructure...](https://deploymentbunny.com/) 
* [Deployment Research - Johan Arwidmark](https://www.deploymentresearch.com/) 
* [Steves Ramblings -- A blog about Tech (hosking.com.au)](http://steven.hosking.com.au/) 
* [Intune Training Podcast](https://www.youtube.com/channel/UCfmMlhX5TW8cicxHw6ExYVA) 

## Design
The below shows a visual of what your lab could look like.
![](https://github.com/PowerShellCrack/AzureSite2SiteVPNLab/blob/master/.images/concept.png)

## Pages
* [Overview](Overview)
* [Networking](Networking)
* [Infrastructure](Infrastructure)
* [LabSetup](LabSetup)
* [AzureVirtualMachine](AzureVirtualMachine)
* [AzureAutomation](AzureAutomation)
* [EndpointManager](EndpointManager)
* [Autopilot](Autopilot)
* [IntuneApps](IntuneApps)
* [LogAnalytics](LogAnalytics)
* [MEMConfigurations](MEMConfigurations)
* [MFAAuthentication](MFAAuthentication)
* [Windows365](Windows365)
* [TenantMigration](TenantMigration)
* [Troubleshooting](Troubleshooting)