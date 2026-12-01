# active-directory-home-lab
Active Directory home lab demonstrating Windows Server administration, networking, security, and IT troubleshooting.

Project Overview: This project simulates an enterprise IT environment using Windows Server 2025 and Windows 11 Pro virtual machines. The purpose of this lab is to develop hands-on experience in system administration, network configuration, Active Directory, security, and technical troubleshooting.

Technologies Used: Oracle VirtualBox, Windows Server 2025, Windows 11 Pro, IPv4 and TCP/IP, Windows Defender Firewall, Command Prompt, ICMP

Network Architecture
Devices : DC01, PC01, PC02 

Operating Systems : Windows Server 2025, Windows 11 Pro

IP Addresses : DNS - 192.168.56.10, Private - 192.168.56.21 & 192.168.56.22
Network: 192.168.56.0/24
Subnet Mask: 255.255.255.0
Internal Network: AD-LAB

Network Type: Isolated Virtual LAN

Phase 1: Virtual Machine Deployment

-Created three virtual machines using Oracle VirtualBox.

-Installed Windows Server 2025.

-Installed Windows 11 Pro on two client workstations.

-Configured virtual hardware and operating system settings.

Phase 2: Network Configuration

-Established an isolated internal network.

-Assigned static IPv4 addresses.

-Configured preferred DNS addresses.

-Verified network settings using ipconfig /all.

-Configured Windows Firewall inbound ICMPv4 rules.

-Successfully tested connectivity between all three virtual machines.

Troubleshooting Experience

APIPA Addressing Issue

-The server initially displayed a 169.254.x.x address. I resolved the issue by correcting the static IPv4 configuration and verifying the assigned address using Command Prompt.

ICMP Connectivity Issue

-Initial ping tests resulted in request timeouts. I identified Windows Firewall as the cause and enabled the appropriate inbound ICMPv4 rules without disabling the firewall. Subsequent connectivity tests were successful.
