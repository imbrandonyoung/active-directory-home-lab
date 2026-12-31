# Project 2: Manage the user lifecycle

[Back to all projects](../README.md)

**Goal:** Hire, transfer and terminate users in Active Directory, and control what they can open through group membership.

**Result:** Each user could open only their own department's folder. When a user changed departments, their access changed with them. A terminated user could no longer sign in.

This is a home lab. All users are made up.

## Setup

| User | Logon name | Department | Group |
|---|---|---|---|
| Static Shock | `sshock` | Operations, then Finance | `GG_Operations`, then `GG_Finance` |
| Black Lightning | `blightning` | HR | `GG_HR` |
| Blue Beetle | `bbeetle` | Finance | `GG_Finance` |
| Green Lantern | `glantern` | IT, then terminated | `GG_IT`, then removed |
| Batman | `bman` | HR (new hire) | `GG_HR` |
| Martian Manhunter | `mmanhunter` | IT (new hire) | `GG_IT` |

I gave access to groups instead of individual people. When someone changes jobs, I only have to change their group.

![The four department groups](p2-01-groups-created.png)

![The first four users](p2-02-users-created.png)

## 1. Controlled folder access with groups

I shared a `Departments` folder with a subfolder for each department. Everyone can open the main folder, but only the matching group can open each folder inside it. In a real company, these would be on a separate file server instead of the domain controller.

![GG_Operations with Modify permission on the Operations folder](p2-04-operations-permissions.png)

As a member of `GG_Operations`, Static Shock could create and edit files in Operations.

![Static Shock editing a file in Operations](p2-05-sshock-operations-allowed.png)

He could not open Finance.

![Finance access denied](p2-06-sshock-finance-denied.png)

## 2. Hired a new employee

I created Batman's account, set his department to HR, and added him to `GG_HR`. He had to change his temporary password the first time he signed in, so only he knows it.

![Batman inside the HR folder](p2-07-new-hire-hr-access.png)

## 3. Transferred an employee

Static Shock moved from Operations to Finance. I removed `GG_Operations` and added `GG_Finance`. Only adding the new group would have left him with access he no longer needed. That is called access creep, and it goes against least privilege.

**Before:**

![Static Shock in GG_Operations](p2-03-sshock-before.png)

**After:**

![Static Shock in GG_Finance](p2-08-sshock-after.png)

After he signed out and back in, Finance opened and Operations was denied.

![Static Shock inside Finance](p2-09-sshock-finance-allowed.png)

![Operations access denied](p2-10-sshock-operations-denied.png)

## 4. Terminated an employee

I offboarded Green Lantern in this order:

1. Recorded his group membership
2. Disabled the account
3. Reset the password
4. Removed him from `GG_IT`
5. Added a note with the date and his old group
6. Moved him to the Disabled Users OU

![Green Lantern's groups before termination](p2-11-glantern-before.png)

![Green Lantern in the Disabled Users OU](p2-12-glantern-disabled.png)

I disabled the account instead of deleting it. That keeps a record of it, and it can be restored if he comes back.

![Sign-in blocked because the account is disabled](p2-13-glantern-signin-blocked.png)

## 5. Hired an employee with PowerShell

I created Green Lantern's replacement, Martian Manhunter, with PowerShell instead of clicking through the menus. For many new hires, a script is faster and does the same steps every time.

```powershell
$pw = Read-Host -AsSecureString
New-ADUser "Martian Manhunter" -SamAccountName mmanhunter -AccountPassword $pw -Enabled $true
Set-ADUser mmanhunter -Department IT -GivenName Martian -Surname Manhunter
Set-ADUser mmanhunter -UserPrincipalName "mmanhunter@corp.lab" -ChangePasswordAtLogon $true
Add-ADGroupMember GG_IT mmanhunter
Get-ADUser mmanhunter | Move-ADObject -TargetPath "OU=Users,OU=Agency,DC=corp,DC=lab"
```

![PowerShell output confirming the account, department and groups](p2-14-powershell-hire.png)

## Problems I fixed

### The wrong group had access to Operations

- **Problem:** `GG_Finance` had access to the Operations folder, and `GG_Operations` did not.
- **Cause:** I had set the permission on the main Departments folder, and the folders inside inherited it.
- **Fix:** I removed it from the main folder and gave each department folder its own group.

![GG_Finance inherited on the Operations folder](p2-problem-01-wrong-group.png)

### Everyone could open every folder

- **Problem:** Static Shock could open all four department folders.
- **Cause:** Authenticated Users, which includes everyone who signs in to the domain, had access to the department folders as well as the main one.
- **Fix:** I limited Authenticated Users to the main folder only, so each department folder allows just its own group.

### PowerShell rejected the password

- **Problem:** `New-ADUser` said the password did not meet the domain's requirements.
- **Cause:** The `$pw` variable was empty because I had not set it in that PowerShell window.
- **Fix:** I set `$pw` in the same window, reset the account's password and enabled the account.

![PowerShell password error](p2-problem-02-powershell-password.png)

## What I learned

- Access should follow the job. Removing old access matters as much as adding new access.
- Permissions can be inherited from a parent folder, so I need to check where each one comes from.
- Group changes take effect the next time the user signs in.
