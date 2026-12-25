# Active Directory & Windows Server Home Lab

## Project Overview

Built and configured a virtualised Windows Server
Active Directory environment for a fictional company,
BR Technologies.

The project demonstrates practical experience in
Windows Server administration, Active Directory,
DNS configuration, user account management and
network troubleshooting.

## Technologies Used

- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- Windows Client Operating Systems
- Virtualisation

## Project Implementation

- Deployed and configured a domain controller (BRT-DC01).
- Installed and configured AD DS and DNS.
- Created four domain user accounts (STAFF-01 to STAFF-04).
- Joined four Windows client PCs to the domain.
- Implemented a structured naming convention for
  users, computers and servers.

## Project Screenshots

### 1. Domain Controller Configuration

![Domain Controller](screenshots/domain-controller.png)

### 2. Active Directory User Accounts

![Active Directory Users](screenshots/domain-users.png)

### 3. Domain-Joined Computers

![Domain Computers](screenshots/domain-computers.png)

### 4. DNS Troubleshooting

![DNS Configuration](screenshots/dns-config.png)

## Troubleshooting Case Study: DNS Configuration

### Problem

While attempting to join Windows client computers
to the Active Directory domain, the computers
could not locate the domain controller.

### Investigation

I investigated the connectivity issue and
identified that the client computers were not
configured to use the Active Directory DNS server.

### Solution

I corrected the DNS settings on the affected
client computers to point to the domain
controller's IP address.

### Result

The Windows client computers successfully located
the domain controller and joined the domain.

### Key Learning

This issue reinforced the importance of DNS
in Active Directory environments, particularly
for domain controller discovery and authentication.

## Skills Demonstrated

- Active Directory Administration
- Windows Server Administration
- DNS Configuration
- Network Troubleshooting
- User Account Management
- Domain Configuration
- Technical Problem-Solving

## Future Improvements

- Organisational Units (OUs)
- Security Groups
- Group Policy Objects (GPOs)
- Shared Folders
- NTFS Permissions

## Project Environment

This project was completed independently in
a virtualised home-lab environment for
practical learning and professional development.
