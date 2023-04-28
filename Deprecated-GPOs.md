# Deprecated GPOs
Here is a list of the old GPO configurations for this project. I am not promising that these are accurate, but each of them has a single line of logic that pertains to why it would be used. Although I will be discontinuing this part of the documentation, I don't want to take it down because I believe it still has value

## General
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
minimum password length | 14 | short/weak passwords are an easy target for attackers
password must meet complexity requirements | enabled | ensure the above setting is enforced
store passwords using reversible encryption | disabled | if enabled, this setting would allow total domination of a compromised system
audit logon events | success and failure | keeping a log of when legitimate users log onto a system allows administrators to filter for unauthorized access
audit account logon events | success and failure | keeping a log of when legitimate users log onto a system allows administrators to filter for unauthorized access
audit account management | success and failure | logging changes to accounts could reveal indications of compromise
debug programs | null | no users require this privelage and it can lead to common attacks such as mimikatz
force shutdown from a remote system | builtin\administrators | only administrators should be able to shutdown the system remotely
guest account status | disabled | the guest account is a common security risk that should be disabled
prevent users from installing print drivers | enabled | this setting will help prevent print nightmare (CVE-2021-34527)
Domain member: digitally encrypt or sign secure channel data (always) | enabled | there is no reason for ad communication from a domain member to be unencrypted
domain member: digitally encrypt secure channel data (when possible) | enabled | there is no reason for ad communication from a domain member to be unencrypted
do not display last user name | enabled | displaying this information could be dangerous to potential attackers lurking on the network
number of previous logons to cache | 0 | cached logons can be ripped from memory and brute forced as an attempt at privelage escalation
microsoft network client: digitally sign communication (always) | enabled | this setting will prevent attacks that abuse unenforced smb signing requirements
microsoft network client: digitally sign communications (if server agrees) | enabled | this setting will prevent attacks that abuse unenforced smb signing requirements
microsoft network client: send unencrypted passwords to third-party smb servers | disabled | passwords should always be encrypted when sent across a network
microsoft network server: digitally sign communications (always) | enabled | there is no reason for ad communication from a domain server to be unencrypted
microsoft network server: digitally sign communications (if client agrees) | enabled | there is no reason for ad communication from a domain server to be unencrypted
allow anonymous sid/name translation | disabled | this setting releases sensitive information that should only be available to authorized users
do not allow anonymous enumeration of sam accounts | enabled | anonymous users should not be able to decipher sam account or shares
do not allow storage of passwords and credentials for network authentication | enabled | storing credentials is poor security posture because it allows an attacker an easy privelage escalation method within an environment
do not store lan manager hash value on next password change | enabled | the lan manager hash uses a weak encryption algorithm and can be cracked by several tools
ldap client signing requirements | negotiate signing | although I would like to require signing, I will do further testing to see if that breaks the ad environment
allow automatic administrative logon | disabled | automatic admin logon should never be enabled
allow system to be shutdown without having to log on | disabled | shutting down a system is often required for attackers to ingrain methods of persistence deep into the os
behavior of the elevation prompt for standard users | automatically deny elevation requests | standard users should not have access to elevated command line sessions
restrict clients allowed to make remote calls to sam | administrators only | sensative information in sam accounts should only be accessed by administrators
allow localsystem null session fallback | disabled | this setting will allow unauthorized access on failure
domain firewall profile | block inbound, block outbound | to ensure that regular operations are allowed upon the first running of this program, outbound traffic is still allowed
private firewall profile | block inbound, block outbound | to ensure that regular operations are allowed upon the first running of this program, outbound traffic is still allowed
public firewall profile | block inbound, block outbound | to ensure that regular operations are allowed upon the first running of this program, outbound traffic is still allowed
core networking firewall rules | enabled | this allows each host in the domain to fully rely on GPO for firewall rules while only allowing necessary interhost communication
execution policy | users cannot launch cmd, powershell, or powershell_ise | corporate users should not have access to the command line interface to restrict unnecessary access to command line interfaces
turn off multi-homed name resolution | enabled | this setting prevents llmnr poisoning
turn off smart protocol reordering | enabled | this setting prevents llmnr poisoning
protect all network connections | enabled | ensures that the firewall is running
set group policy refresh interval for computers | enabled: 30 mins: 5 mins | ensures that all computers in the domain will automatically update GPO settings within a half hour of the update
no name release on demand | 1 | this setting prevents a DOS attack and protects the NetBIOS name from easy discovery
smb1 | 0 | smb1 is associated with MS17-010 (eternal blue) - it is a widely known vulnerability and should not be enabled on any windows computer
use logon credential | 0 | wdigest stores plaintext passwords in lsass
run as ppl | 1 | enables lsa protection on restart
lan manager authentication level | send ntlmv2 response only/refuse ntlm & lm | ntlm and lm authentication methods are insecure; it is best practice to use ntlmv2
audit process tracking | successes | this audit policy presents a more detailed view of what a user does on a system. this will benefit the detail of incident response reports

<!--EndFragment-->
</body>
</html>

## ADDS
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
default ADDS server firewall rules | enabled | these rules will be enabled at the domain level so that a domain controller's firewall rules cannot be tampered with locally

<!--EndFragment-->
</body>
</html>

## HTTP (IIS)
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
default HTTP server firewall rules | enabled | these rules will be enabled at the domain level so that a web server's firewall rules cannot be tampered with locally

<!--EndFragment-->
</body>
</html>

## HTTPS (IIS)
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
default HTTPS server firewall rules | enabled | these rules will be enabled at the domain level so that a web server's firewall rules cannot be tampered with locally

<!--EndFragment-->
</body>
</html>

## RDP
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
default RDP server firewall rules | enabled | these rules will be enabled at the domain level so that an RDP server's firewall rules cannot be tampered with locally
do not allow clipboard redirection | disabled | the clipboard can be a useful tool for administrators and can become cumbersome if disabled
always prompt for password upon connection | enabled | a user should always authenticate before a session is created
set client connection encryption level | high level | a high level of encryption ensures that attackers cannot sniff sensitive information traveling across a network

<!--EndFragment-->
</body>
</html>

## SMB
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
subset of default SMB server firewall rules | enabled | these rules will be enabled at the domain level so that a SMB server's firewall rules cannot be tampered with locally

<!--EndFragment-->
</body>
</html>

## WinRM (http)
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
default WinRM server firewall rules | enabled | these rules will be enabled at the domain level so that a WinRM server's firewall rules cannot be tampered with locally
allow basic authentication | enabled | this setting will allow users to authenticate with a password
allow credssp authentication | disabled | credssp authentication is depricated and can lead to exposed credentials
allow remote server management through winrm | enabled | if this gpo is applied to a winrm server, then winrm should be enabled
allow unencrypted traffic | enabled | if the winrm server does not offer encryption, the unencrypted traffic must be allowed
disallow winrm from storing runas credentials | enabled | storing credentials can lead to an unnecessary risk of exposing sensitive passwords
allow remote shell access | enabled | this setting is required in order for winrm to function properly

<!--EndFragment-->
</body>
</html>

## Tools
System administration tools are desirable to have on both corporate servers and employee workstations. The Tools GPO distributes the tools.zip file to all domain controllers and clients. You can compile any tools you want into a tools.zip file in the SharingIsCaring folder and it will be pulled down by every client in the domain. In addition to a tools.zip file, the Tools GPO will also attempt to install sysmon on all domain clients. Although Sysmon is not included in this project, it can be added to the SharingIsCaring folder. Here are some examples of programs that could be distributed in the tools.zip file via the Tools GPO:

[Sysinternals Suite](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite)
[Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)
[Strings](https://learn.microsoft.com/en-us/sysinternals/downloads/strings)
[Procexp](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer)
[Psexec](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec)
[Sdelete](https://learn.microsoft.com/en-us/sysinternals/downloads/sdelete)
[Tcpview](https://learn.microsoft.com/en-us/sysinternals/downloads/tcpview)
[Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
[Process Hacker](https://processhacker.sourceforge.io/)
[Hallows Hunter](https://github.com/hasherezade/hollows_hunter)
[Bluespawn](https://github.com/ION28/BLUESPAWN)

## Events
The Events GPO schedules tasks on domain clients. The Events GPO is responsible for installing [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) on each member of the domain.

## PowerShellLogging
The PowerShellLogging GPO enables PowerShell script block logging and PowerShell transcription. The following are settings that are enforced in the PowerShellLogging GPO:
<html>
<body>
<!--StartFragment-->

Setting | Value | Why
-- | -- | --
turn on powershell script block logging | enabled | powershell script block logging is a great tool for incident response in finding indications of compromise on a system
turn on powershell transcription | enabled | powershell transcription is a great tool for incident response in finding indications of compromise on a system

<!--EndFragment-->
</body>
</html>
