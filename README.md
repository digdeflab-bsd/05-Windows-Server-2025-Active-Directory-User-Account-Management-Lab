# Common administrative tasks performed by help desk and system administration teams in an Active Directory environment
<div>
    <img src="https://img.shields.io/badge/-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" />
</div>

https://youtu.be/ierl8akdXp4

## Short Summary
![Active Directory](https://img.shields.io/badge/Active_Directory-5E5E5E?style=for-the-badge&logo=microsoft&logoColor=white)

In this lab, I demonstrated two common administrative tasks performed by help desk and system administration teams in an Active Directory environment. The tasks included resetting a user's password and managing a user account by disabling it and moving it to a designated Organizational Unit (OU) for disabled accounts.

## Goal

To demonstrate how user account issues can be handled within Active Directory, including password recovery and account management procedures that may be required when users forget passwords, become locked out, or leave the organization.

## What I Did

### 1. Reset a User Password in Active Directory

* Opened Active Directory Users and Computers (ADUC).
* Located the target user account.
* Accessed the password reset option for the user account.
* Assigned a new password through the password reset dialog.
* Applied the password change.
* Tested the change by signing in to the user account with the new credentials.

### 2. Disable a User Account

* Located the user account in Active Directory Users and Computers.
* Disabled the account to prevent further logins.
* Demonstrated a common administrative process used when an account is no longer required or should no longer be active.

### 3. Move the Account to a Disabled Users OU

* Moved the disabled account into a designated Organizational Unit created for disabled user accounts.
* Demonstrated how organizations may separate inactive accounts from active users for administrative and management purposes.

## Technical Decisions and Administrative Considerations

* Password resets are a common help desk task when users forget passwords or become locked out of their accounts.
* User account actions are often initiated through support requests such as ticketing systems, phone calls, or other internal support channels.
* Disabling accounts provides a way to prevent access while retaining the account and its associated information.
* Moving disabled accounts into a dedicated OU helps organize inactive accounts and can support company-specific administrative processes.
* Account handling procedures vary between organizations and are typically governed by internal policies.

## Tools and Technologies

* Windows Server 2025 Lab Environment
* Active Directory Users and Computers (ADUC)
* Active Directory Organizational Units (OUs)

## Outcome

This lab demonstrated the process of resetting a user's password, validating access with the updated credentials, disabling a user account, and moving the account into a designated Organizational Unit for disabled users. These are common account administration tasks frequently performed by help desk and system administration teams.

## Skills Demonstrated

* Active Directory administration
* User account management
* Password reset procedures
* Account disablement
* Organizational Unit management
* Identity and access administration
* Administrative troubleshooting and support workflows
