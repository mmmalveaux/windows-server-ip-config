# Windows Server Static IPv4 Configuration

This project demonstrates how I configured a static IPv4 address on a Windows Server virtual machine using Server Manager and the Network and Sharing Center. I verified the configuration using the `ipconfig /all` command and documented each stage of the process with screenshots.

## What I Did
- Opened Server Manager and navigated to **Local Server** network settings.
- Modified the network adapter properties (Intel PRO/1000 MT Desktop Adapter).
- Configured IPv4 manually:
  - IP Address: 192.168.16.3  
  - Subnet Mask: 255.255.255.0  
  - Default Gateway: 192.168.16.1  
  - DNS Server: 8.8.8.8  
- Confirmed correct settings using `ipconfig /all`.
- Captured screenshots to show each step.

## Skills Demonstrated
- Windows Server network configuration  
- Static IP addressing  
- IPv4 networking fundamentals  
- Verifying network settings via command line  
- Virtual machine networking (Oracle VirtualBox)  

## Screenshots
All screenshots used for the lab are uploaded in this repository for verification.
