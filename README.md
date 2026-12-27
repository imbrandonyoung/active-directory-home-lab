[README.md](https://github.com/user-attachments/files/36893525/README.md)
# active-directory-home-lab# Active Directory Home Lab

A hands-on lab where I build and manage an Active Directory environment for a fictional agency. This is a personal learning project, and all users and names in it are made up.

## Project 1: Build the domain

**Goal:** Build a Windows Server domain from scratch, join a Windows 11 PC to it, and confirm that a domain user can sign in.

**Result:** The test user `CORP\sshock` signed in to PC01, authenticated by the domain controller DC01.

### Lab diagram

![Lab diagram showing PC01 and DC01 on LabNet inside VirtualBox](00-lab-diagram.png)

### Environment

| Machine | Role | Operating system | IP address |
|---|---|---|---|
| DC01 | Domain controller and DNS server | Windows Server 2025 Evaluation | 10.0.10.10 (fixed) |
| PC01 | Employee computer | Windows 11 | 10.0.10.4 (automatic) |

- **Virtualization:** Oracle VirtualBox
- **Network:** LabNet, a NAT Network using 10.0.10.0/24
- **Domain:** corp.lab

## Build steps

### 1. Created the domain

I created a server in VirtualBox with 4 GB of RAM, 60 GB of space and 2 CPUs, then made it the domain controller for my new domain, `corp.lab`. A domain controller authenticates users, checks their groups and permissions, and enforces the policies admins put in place.

![Active Directory Users and Computers showing corp.lab](01-domain-created.png)

### 2. Gave DC01 a fixed IP address

I set DC01 to `10.0.10.10`. Other computers and servers need to reliably find it for authentication and DNS.

![ipconfig output on DC01 showing the fixed IP address](02-dc01-fixed-ip.png)

### 3. Created the OUs

I created an Agency OU, then separate OUs inside it for Admins, Groups, Servers, Users and Workstations. Admins are kept separate because they can make major changes that could break Active Directory, so their accounts shouldn't be mixed with regular user accounts.

![The five OUs inside Agency](03-ous-created.png)

### 4. Created a test user

I created Static Shock (`sshock`) in Agency > Users. I needed a regular user to confirm that the domain controller could be reached and authenticates properly.

![Static Shock in the Agency Users OU](04-user-created.png)

### 5. Tested the connection from PC01

I created PC01 to simulate how employees sign in to their computers. I put it on the same network as DC01, then pinged DC01 to make sure it was reachable.

![PC01 successfully pinging DC01](05-pc01-ping-dc01.png)

### 6. Joined PC01 to the domain

I first pointed PC01's DNS to DC01, because DC01 is the DNS server that knows where `corp.lab` is. Without that, PC01 could ping DC01 by IP address but couldn't find the domain by name. Then I joined PC01 to `corp.lab`.

![System Properties showing PC01 joined to corp.lab](06-pc01-joined-domain.png)

### 7. Signed in as a domain user

I reset Static Shock's password on DC01, signed in as him on PC01, and changed the password. Running `whoami` confirmed I was using the domain account.

![whoami output showing corp\sshock](07-user-signed-in.png)

### 8. Moved PC01 into the Workstations OU

A GPO linked to the Workstations OU applies to the computers inside it. A GPO can't be linked directly to the built-in Computers folder.

![PC01 in the Agency Workstations OU](08-pc01-in-workstations.png)

## Problems I fixed

### Disk partition error

- **Problem:** Windows Server setup gave an error when I tried to install it.
- **Cause:** The virtual disk still had an old partition on it.
- **Fix:** I deleted the partition so the space was unallocated, and the installation continued.

![Windows Server setup showing an existing partition](problem-01-disk-partition.png)

### Installed Server Core by mistake

- **Problem:** The server started with a text menu instead of a desktop.
- **Cause:** I had installed Server Core, which is mostly managed from the command line.
- **Fix:** I removed the VM and reinstalled with Desktop Experience, which includes the GUI.

![Server Core text menu](problem-02-server-core.png)

### Wrong IP address

- **Problem:** `ipconfig` showed DC01 using `10.0.2.15` instead of `10.0.10.10`.
- **Cause:** DC01 was on VirtualBox's default NAT network instead of LabNet, so PC01 wouldn't have been able to reach it.
- **Fix:** I moved DC01 to LabNet and gave it the fixed IP `10.0.10.10`.

## What I learned

- A successful ping only proves that two computers can reach each other. Joining a domain also depends on DNS.
- A domain controller needs a fixed IP address so other computers can always find it.
- OU design matters early, because it decides where Group Policy can be applied later.

## What's next

- Manage the user lifecycle: hire, transfer and terminate users
- Add a second domain controller, so sign-ins don't depend on a single server
- Secure the domain with Group Policy
