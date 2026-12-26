# Active Directory Lab on AWS: Gramercy Dental Care

I built a small office network in AWS: a Windows Server domain controller, a front desk PC joined to the domain, team-based folder permissions and four help desk tickets.

*Attention: Gramercy Dental Care is a fictional business, and all employee accounts are made up lab accounts.*

## Network

![Network diagram](/garmecy-lab/ad-aws-network.png)

**Tools:** AWS EC2 and security groups, Windows Server 2025, Active Directory, DNS, PowerShell, Remote Desktop

## 1. Server setup

I launched a `t3.small` Windows Server 2025 instance and limited Remote Desktop to my own IP address.

![Name and image](/garmecy-lab/01.png)
![Type and key pair](/garmecy-lab/02.png)
![Network settings](/garmecy-lab/03.png)
![Instance running](/garmecy-lab/04.png)

## 2. Domain controller

I installed Active Directory Domain Services and created the `gramercydental.internal` domain.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "gramercydental.internal" -DomainNetbiosName "GRAMERCY" -InstallDns
```

![Domain controller desktop](/garmecy-lab/07.png)
![Role installed](/garmecy-lab/08.png)
![Promotion](/garmecy-lab/09.png)
![Domain details](/garmecy-lab/10.png)

## 3. Users and groups

A PowerShell script read a CSV file, created 13 employee accounts and added each to a team group.

| Group | Members |
|---|---|
| Dentists | 2 |
| Hygienists | 5 |
| Dental Assistants | 2 |
| Front Desk | 2 |
| Billing | 2 |

![Users created](/garmecy-lab/11.png)
![User list](/garmecy-lab/12.png)
![Group members](/garmecy-lab/13.png)

## 4. Joining the front desk PC

I allowed traffic to the domain controller from the PC's security group, pointed the PC's DNS at the domain controller and joined the domain.

![Client image](/garmecy-lab/14.png)
![Client type and key](/garmecy-lab/15.png)
![Client network](/garmecy-lab/16.png)
![Both instances](/garmecy-lab/17.png)
![Inbound rules](/garmecy-lab/18.png)
![Front desk PC](/garmecy-lab/19.png)
![DNS and domain join](/garmecy-lab/20.png)
![Front Desk allowed to use RDP](/garmecy-lab/22.png)
![Password change setting](/garmecy-lab/21.png)
![Employee login](/garmecy-lab/23.png)

## 5. Folder permissions

Each team can open only its own shared folder. Adriana (Front Desk) could save to `FrontDesk` but was denied access to `Billing`.

![Creating shares](/garmecy-lab/24.png)
![Share permissions](/garmecy-lab/25.png)
![Access denied](/garmecy-lab/26.png)

## 6. Help desk tickets

These were practice scenarios that I created. Identity checks and manager approval were assumed.

### Ticket 1: Account locked out

- **Problem:** Jude couldn't sign in after too many wrong passwords.
- **Fix:** Confirmed the lockout in Active Directory and unlocked the account.

![Lockout policy](/garmecy-lab/27-helpdesk-ticket01.png)
![Locked message](/garmecy-lab/28-helpdesk-ticket-01.png)
![Unlocked](/garmecy-lab/29-helpdesk-ticket-01.png)

### Ticket 2: Forgotten password

- **Problem:** Jude forgot his password.
- **Fix:** Reset it and confirmed he could sign in. My first attempt was rejected by the domain password rules.

![Password reset](/garmecy-lab/30-helpdesk-ticket-02.png)
![Successful login](/garmecy-lab/31-helpdesk-ticket02.png)

### Ticket 3: Temporary folder access

- **Request:** Adriana needed to help with billing.
- **Fix:** Added her to the Billing group, tested access, then removed it.

![Access added](/garmecy-lab/32-helpdesk-ticket-03.png)
![Billing access works](/garmecy-lab/33-helpdesk-ticket-03.png)
![Access removed](/garmecy-lab/34-helpdesk-ticket-03.png)

### Ticket 4: Offboarding

- **Request:** Jude is leaving the company.
- **Fix:** Disabled the account, removed team access, moved it to a Disabled Users OU and confirmed he couldn't sign in. I disabled it instead of deleting it to keep its history.

![Offboarding](/garmecy-lab/34-helpdesk-ticket-04.png)
![Login refused](/garmecy-lab/35-helpdesk-ticket-04.png)

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| Remote Desktop couldn't connect | The security group allowed my IPv6 address, but I was connecting over IPv4 | Allowed my IPv4 `/32` address instead |
| `Set-ADUser` was not recognized | I ran it on the front desk PC, which doesn't have the AD tools | Ran it on the domain controller |
| PC signed in with the local Administrator | Windows had saved those credentials | Deleted them and signed in with the domain account |

### Remote Desktop troubleshooting

![Connection error](/garmecy-lab/05-troubleshooting-rdp-error.png)
![Fixing the rule](/garmecy-lab/06-troubleshooting-rdp-error.png)

## Lab shortcuts I would change in a real company

- File shares would live on a separate file server, not the domain controller.
- The domain controller would accept only the ports Active Directory needs, not all traffic from the PC.
- I turned off "change password at next logon" for a test user so Remote Desktop would work.
- The domain controller would have a descriptive computer name.

## What I learned

- How to launch Windows servers in AWS, limit who can reach them with security groups and keep an eye on costs.
- How to turn a Windows server into a domain controller with PowerShell.
- Why DNS matters: the PC had to use the domain controller for DNS to find and join the domain.
- How to create many users from a CSV file and organize them with groups and OUs.
- How groups control which shared folders a person can open.
- How to handle common help desk tasks: unlocking accounts, resetting passwords, changing access and offboarding.
- How to troubleshoot step by step, such as fixing a firewall rule that allowed the wrong type of IP address.
