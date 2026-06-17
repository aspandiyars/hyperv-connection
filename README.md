# Task List
- Enable and Configure Hyper-V Role
- Research & Analyze Hyper-V Architecture
- Configure Hyper-V Virtual Switch for Network Routing
- Manage Virtual Machines via Hyper-V Console / PowerShell

# Implementation Details
1. Hyper-V Role Deployment
The Hyper-V feature was successfully enabled and managed within a Windows 11 environment.
 Management Tool: Handled using both the graphical Hyper-V Manager console and automated PowerShell commands.
2. Virtual Network Configuration - screenshot/hypervterm1.png
To handle advanced network routing, an internal virtual switch with NAT (Network Address Translation) capability was provisioned. This isolates the lab environment while still allowing controlled external connectivity.
 Switch Name: ⁠Internal-NAT-Switch⁠
 Switch Type: ⁠Internal⁠
 Configured Subnet: ⁠192.168.100.0/24⁠
 Status: ⁠Active⁠
# Verification Command: Get-VMSwitch -Name "Internal-NAT-Switch"
3. Virtual Machine Provisioning & Management - screenshot/hypervterm2.png
A dedicated virtual machine was successfully staged and configured via the CLI, ensuring proper resource allocation for infrastructure testing.
 VM Name: ⁠Lab-Server-VM⁠
 Assigned Memory: ⁠2 GB⁠
 CPU Usage: ⁠0%⁠ (Idle / Provisioned)
 Current State: ⁠Off⁠ (Ready for deployment)
# Verification Command: Get-VM -Name "Lab-Server-VM"

# Environment Showcase
- Step 1: Fetching Windows 11 ARM64 - screenshots/fetch.png
- Step 2: Virtualization via UTM - screenshots/utm.png
- Step 3: Hyper-V Manager - screenshots/hypervm.png