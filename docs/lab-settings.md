# Lab configuration

[Project overview](../README.md) · [Assessment report](Active-Directory-Security-Lab-Report.pdf) · [Verification plan](verification.md)

## Environment

The four VMware guests shared the NAT subnet `192.168.62.0/24`. The Windows machines belonged to `ECYBER.local`. The addresses below describe the initial build. The controller later received a different DHCP lease.

| Guest | Operating system | Initial IPv4 | Role |
| --- | --- | --- | --- |
| ECYBER-DC | Windows Server 2022 | 192.168.62.155 | AD DS, DNS, certificate services and MyShare |
| JOKER | Windows 10 | 192.168.62.153 | Workstation sign-ins and endpoint monitoring |
| BATMAN | Windows 10 | 192.168.62.154 | Workstation sign-ins, file access and a user-specific drive mapping |
| Kali | Kali Linux | 192.168.62.156 | Directory inventory and assessment reporting |

Both clients kept DHCP for addressing and used the domain controller for DNS. During setup, both computer objects appeared in Active Directory. Both workstations passed secure channel checks and opened MyShare with a domain identity.

## Deliberate training conditions

The exercises used predictable passwords, a shared local administrator password and overlapping administrative rights. A service identity received broad privileges and a password in its description. These choices limit how far the results can be generalized.

Endpoint protection varied between runs. Microsoft Defender recorded detections on JOKER despite a policy intended to disable protection. The records do not isolate the cause of every failed test.

## Course password examples

The Session 1 handouts specify these five values for disposable training accounts. Treat them as public examples and keep them separate from any real account or remote access credential.

| Example | Value from the exercise |
| --- | --- |
| 1 | `password123!` |
| 2 | `MYpassword123#` |
| 3 | `Password1` |
| 4 | `Password2` |
| 5 | `Password1!` |

## DNS recovery on BATMAN

The controller's address changed from `192.168.62.155` to `192.168.62.130`. BATMAN continued to use the former address for DNS.

| Check | Before correction | After correction |
| --- | --- | --- |
| Preferred DNS | Former controller address | Current controller address |
| Domain discovery | Timeout and Windows error 1355 | ECYBER-DC located |
| Secure channel | Inconclusive while discovery failed | `NERR_Success` |

The correction preserved BATMAN's domain membership and DHCP configuration. A stable address for the controller and checks on both clients after restart remain pending. The December results cover BATMAN only.
