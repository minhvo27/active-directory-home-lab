# Active Directory Home Lab

I built this lab to practice the kind of work an IT help desk does every day: setting up user accounts, resetting passwords, unlocking accounts, and fixing computers that can't connect to the network. Everything runs on my own PC in VirtualBox, so I could break things and fix them without affecting anything real.

## Status

| Phase | What I did | Status |
| --- | --- | --- |
| 1 | Set up the domain controller (DC01) with Windows Server 2022, Active Directory, and DNS | Complete |
| 1 | Created departments, users, and a group with PowerShell | Complete |
| 2 | Set up the Windows 11 computer (PC01) and joined it to the domain | Complete |
| 2 | Reset a user's password and signed in with it on PC01 | Complete |
| 2 | Lock out an account and unlock it | Complete |
| 2 | Share a folder that only the Sales group can open | Complete |
| 2 | Disable and re-enable an account | Planned |
| 2 | Try out a Group Policy | Planned |
| 2 | Break the client's DNS on purpose and fix it | Planned |

## What I used

| Machine | Job | Operating system | Resources | Address |
| --- | --- | --- | --- | --- |
| DC01 | Domain controller (Active Directory and DNS) | Windows Server 2022 Standard Evaluation | 2 CPUs, 4 GB RAM, 50 GB disk | 192.168.50.10 |
| PC01 | Client computer that joins the domain | Windows 11 Enterprise Evaluation | 2 CPUs, 5 GB RAM, 80 GB disk | 192.168.50.20 |

- I ran both machines in **VirtualBox 7.2.22** on my Windows PC.
- In VirtualBox I labeled the client PC01-W11, but its computer name inside Windows is PC01.
- The two machines talk over a private virtual network I named LabNet. It isn't connected to my home network.
- Both operating systems are free trial versions from Microsoft (180 days for Server, 90 days for Windows 11), so I didn't need a product key.

## Setting up the server (DC01)

A domain controller is the server that keeps the list of every user and computer and checks passwords when someone signs in. Here is how I built mine:

1. I made a new virtual machine in VirtualBox using the Windows Server 2022 trial file. I turned off VirtualBox's automatic install so I could pick the edition and set the Administrator password myself.
2. I put its network card on the private LabNet network. VirtualBox only shows this choice in Expert mode.
3. I installed Windows Server with the Desktop Experience option, which gives you the normal Windows screen instead of only a command line.
4. I saved a snapshot called "Fresh Install" so I could go back if I messed something up.
5. I gave the server a fixed IP address (192.168.50.10) and pointed its DNS setting at itself.
6. I turned it into a domain controller with two PowerShell commands:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -InstallDns
```

7. After it restarted, I signed in as LAB\Administrator and ran `Get-ADDomain` to check. It showed `lab.local`, so it worked.
8. I saved another snapshot called "AD installed".

## Departments, users, and groups

I made three folders inside the domain, called OUs (organizational units), for Sales, IT, and HR. An OU lets you manage one department without touching the others, for example by giving a policy to Sales only.

| Item | Name | Where it lives | Notes |
| --- | --- | --- | --- |
| OU | Sales | lab.local | Holds the sales users and their group |
| OU | IT | lab.local | Holds my own account, which I use as the help desk technician |
| OU | HR | lab.local | Holds the HR test user |
| User | jhilston (Jane Hilston) | Sales | Belongs to Sales-Staff and signs in on PC01 |
| User | jpham (Jonny Pham) | Sales | Belongs to Sales-Staff |
| User | hrtest (HR Test) | HR | Not in Sales-Staff, used to test that the shared folder blocks outsiders |
| Group | Sales-Staff | Sales | Holds the two Sales users |
| Computer | DC01 and PC01 | lab.local | The server and the client |

```powershell
New-ADOrganizationalUnit -Name "Sales" -Path "DC=lab,DC=local"
New-ADGroup -Name "Sales-Staff" -GroupScope Global -Path "OU=Sales,DC=lab,DC=local"
Add-ADGroupMember -Identity "Sales-Staff" -Members jhilston,jpham
```

In `OU=Sales,DC=lab,DC=local`, the DC means "domain component," which is just one piece of the domain name. Read it right to left: the Sales folder inside lab.local.

## Setting up the client (PC01)

1. I made a second virtual machine from the Windows 11 Enterprise trial file, with automatic install turned off.
2. Windows 11 needs at least 64 GB of disk space, so I made the disk bigger (50 GB to 80 GB) before installing.
3. I installed Windows 11 and made a local account using the "Domain join instead" option on the sign-in screen.
4. I moved it onto the LabNet network and gave it a fixed address with the server as its DNS:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.50.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.50.10
```

5. Before joining, I checked that PC01 could find the server. `Test-NetConnection` said `True` and `nslookup lab.local` gave back 192.168.50.10.
6. I joined the domain and renamed the computer in one command:

```powershell
Add-Computer -DomainName lab.local -NewName PC01 -Credential LAB\Administrator -Restart
```

7. To prove it worked, I ran `Get-ADComputer -Filter * | Select-Object Name` on DC01 and it listed DC01 and PC01. On PC01, `whoami` showed `lab\jhilston` and `hostname` showed `PC01`.

## Help desk scenarios

### 1. Password reset

I pretended a user forgot their password. From DC01 I reset it in PowerShell, then signed in as LAB\jhilston on PC01 with the new password to make sure it worked.

```powershell
Set-ADAccountPassword -Identity jhilston -Reset -NewPassword (Read-Host -AsSecureString "New password")
```

It took a few tries, because of a typo and a password rule I didn't know about. Both are in the mistakes table below.

### 2. Account lockout

I set the domain to lock an account after 3 wrong passwords for 30 minutes:

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity lab.local -LockoutThreshold 3 -LockoutDuration 00:30:00 -LockoutObservationWindow 00:30:00
```

The first lockout actually happened by accident. While testing the shared folder, I mistyped the hidden password for my HR test user, and the account locked. Windows then answered every sign-in with error 1909, "The referenced account is currently locked out." I treated it like a real ticket:

1. Confirmed the lockout on DC01. `LockedOut` showed `True` and `BadLogonCount` showed 3.
2. Found out where it came from by reading the Security log (event 4740). The caller was PC01, so it came from my own attempts and not from something else on the network.
3. Unlocked it and checked again:

```powershell
Get-ADUser hrtest -Properties LockedOut, BadLogonCount | Select-Object Name, LockedOut, BadLogonCount
Unlock-ADAccount -Identity hrtest
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 5 | Select-Object TimeCreated, @{n='Account';e={$_.Properties[0].Value}}, @{n='Caller';e={$_.Properties[1].Value}}
```

4. After the unlock, `LockedOut` showed `False` and the sign-in worked again.

### 3. Shared folder only the Sales group can open

I made a folder on DC01 and shared it, so only the Sales-Staff group (and administrators) can get in:

```powershell
New-Item -Path C:\SalesShare -ItemType Directory
New-SmbShare -Name SalesShare -Path C:\SalesShare -FullAccess "LAB\Sales-Staff","BUILTIN\Administrators"
icacls C:\SalesShare /inheritance:r /grant "BUILTIN\Administrators:(OI)(CI)F" "LAB\Sales-Staff:(OI)(CI)M"
```

Then I tested it from PC01 with two different users:

- **jhilston (in Sales-Staff):** could open `\\DC01\SalesShare` and create a file in it.
- **hrtest (not in Sales-Staff):** could connect but got "Access is denied" when I tried to list the folder.

At first jhilston was also denied. She hadn't been added to the group yet, and after I added her, her open session still had the old group list. Signing out and back in fixed it.

### Still to do

- [ ] Disable and re-enable an account
- [ ] Link a Group Policy to the Sales OU and confirm it applied with `gpupdate /force` and `gpresult /r`
- [ ] Break the client's DNS on purpose and fix it with `ipconfig /all` and `nslookup`

## Mistakes I ran into

| What went wrong | Why it happened | How I fixed it |
| --- | --- | --- |
| Only NAT and Bridged showed up for the network | VirtualBox hides the private network option in Basic mode | Switched to Expert mode, where the option appeared |
| VirtualBox asked for a domain name and password during setup | It turns on automatic install by itself once you pick an installer file | Unticked it and installed by hand |
| Ctrl+Alt+Del opened my real PC's menu | My PC grabbed the key combination before the VM could | Used Input > Keyboard > Insert Ctrl-Alt-Del in the VirtualBox menu |
| `hostname DC01` said "hostname -s is not supported" | That command only shows the name, it can't change it | Used `Rename-Computer -NewName DC01 -Restart` |
| Commands like `Install-WindowFeature` and `Set-DnsClientSeverAddress` weren't recognized | I mistyped the command names | Typed them correctly, then started copying and pasting commands |
| `-Identify`, `-SameAccountName`, and `BadLogonOut` were rejected | I mistyped the names (they are `-Identity`, `-SamAccountName`, and `BadLogonCount`) | Fixed the spelling and checked the result |
| Black screen after I promoted the server, and Server Manager showed no roles at first | The first startup after promotion is slow | Waited, signed in, and `Get-ADDomain` confirmed it was fine |
| PowerShell froze and I lost my history | Clicking inside the window pauses it, and restarting cleared my session | Restarted PowerShell and used `Get-ADUser` and similar commands to see what was already saved |
| The Windows 11 VM stayed black for hours and froze my PC | The automatic install never started, and the VBoxSVGA graphics controller showed a blank screen | Made the VM again with automatic install off, attached the real installer file, and switched to the VMSVGA controller |
| Windows 11 setup said it couldn't install on the drive | The disk was 50 GB and it needs at least 64 GB | Turned the VM off and made the disk 80 GB with `VBoxManage modifymedium disk --resize 81920` |
| `New-NetIPAddress` said "Access is denied" | I hadn't opened PowerShell as Administrator | Reopened it with Run as administrator |
| The password reset was rejected for not meeting the requirements | Active Directory doesn't allow a password that contains the user's account name | Picked a password without any part of the name |
| `New-SmbShare` said "No mapping between account names and security IDs was done" | I misspelled `BUILTIN\Administrators` | Corrected the spelling |
| `New-SmbShare` said "The system cannot find the file specified" | The folder didn't exist yet | Created it first with `New-Item` |
| The HR test user was created disabled and in the wrong folder | I left the password and the OU path out of the command | Set a password, enabled the account, and moved it into the HR OU |
| `New-ADUser` said "The server is unwilling to process the request" | I wrote the path backwards as `DC=local,DC=lab` | Wrote it as `OU=HR,DC=lab,DC=local` |
| jhilston got "Access is denied" on the shared folder | She wasn't in Sales-Staff, and after I added her, her open session kept the old group list | Signed out and back in so the new membership applied |
| hrtest was locked out (error 1909) | The hidden password prompt took mistyped entries, and 3 bad attempts locks an account | Checked `LockedOut`, traced the source to PC01 in the Security log, and unlocked it with `Unlock-ADAccount` |
| `Get-ADUser jpha` said it couldn't find the user | I had the wrong username. The account is `jpham` | Listed the users in the Sales OU to find the real name and added `jpham` to Sales-Staff |

## Screenshots
### Proof the client joined the domain
In this images show on DC01 listed both of the machines 
<img width="1024" height="847" alt="image" src="https://github.com/user-attachments/assets/0bd57900-bf09-4771-9471-7a47a5e195b3" />
On PC01, `whoami` shows the domain account and `hostname`
<img width="1288" height="932" alt="image" src="https://github.com/user-attachments/assets/b4eba433-1ae7-4738-ae6c-d34ec4e80a2f" />
This is both authorized VM officially VM own by Minh Vo
<img width="453" height="398" alt="image" src="https://github.com/user-attachments/assets/7f314e0f-757c-4120-9d04-596a707bfd75" />
Some struggle i been through 
<img width="975" height="407" alt="image" src="https://github.com/user-attachments/assets/aac4b239-9312-47af-a9e2-c92a25ffe9c6" />
How i configured and fixed by attempt to put 10 attempt to try for log in account, reset the password and down the wait to 0 and unlock the locked for the "HR Test" 
<img width="1004" height="442" alt="image" src="https://github.com/user-attachments/assets/f72f0c00-4aa8-48ce-9235-da73082829bd" />
<img width="1010" height="453" alt="image" src="https://github.com/user-attachments/assets/f2f921df-d683-4ccf-a559-bc8d5be22e04" />
After tested and verify worked i added actual user account 
<img width="1031" height="509" alt="image" src="https://github.com/user-attachments/assets/88aa6a21-7b1d-431a-a611-a1df76deeb7b" />



<!--
![VirtualBox network set to LabNet](screenshots/01-dc01-network-labnet.png)
![Get-ADDomain output showing lab.local](screenshots/02-ad-domain-lab-local.png)
![OU structure in Active Directory Users and Computers](screenshots/03-ou-structure.png)
![Get-ADComputer listing DC01 and PC01](screenshots/04-get-adcomputer.png)
![whoami and hostname on PC01](screenshots/05-pc01-whoami-hostname.png)
-->
