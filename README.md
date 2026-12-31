# Active Directory Home Lab

A hands-on lab where I build and manage an Active Directory environment for a fictional agency. This is a personal learning project, and all users and names in it are made up.

## Projects

| Project | What I did |
|---|---|
| **[1. Build the domain](project-1-build-the-domain/README.md)** | Built a Windows Server 2025 domain controller, designed the OUs, and joined a Windows 11 PC to the domain |
| **[2. Manage the user lifecycle](project-2-user-lifecycle/README.md)** | Hired, transferred and terminated users, controlled folder access with groups, and created a user with PowerShell |

Each project includes screenshots, the problems I ran into, and how I fixed them.

## The lab

![Lab diagram showing PC01 and DC01 on LabNet inside VirtualBox](project-1-build-the-domain/00-lab-diagram.png)

- **DC01:** Windows Server 2025, domain controller and DNS server
- **PC01:** Windows 11, joined to the `corp.lab` domain
- **Virtualization:** Oracle VirtualBox

## What's next

- Add a second domain controller, so sign-ins don't depend on a single server
- Secure the domain with Group Policy
