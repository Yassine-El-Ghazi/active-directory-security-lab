# Active Directory Security Lab

I built a Windows Active Directory domain in VMware for a university security lab. I verified that two Windows workstations could join the domain and access a shared folder, then reviewed privileged accounts, SMB signing, and endpoint detection.

**Author:** Yassine El Ghazi

## Lab topology

```mermaid
flowchart TB
    subgraph Lab["VMware lab network"]
        DC["Windows Server 2022<br/>Domain controller, DNS, and SMB share"]
        JOKER["JOKER<br/>Windows 10 domain member"]
        BATMAN["BATMAN<br/>Windows 10 domain member"]
        AUDIT["Kali Linux<br/>Assessment workstation"]
        JOKER -->|"Domain DNS, authentication, and SMB"| DC
        BATMAN -->|"Domain DNS, authentication, and SMB"| DC
        AUDIT -.->|"Assessment"| DC
    end
```

## What I built and verified

- Configured organizational units, domain users, and group memberships. Verified DNS, AD DS, and SYSVOL on the domain controller.
- Joined both workstations to the domain and verified their secure channels and authenticated access to the SMB share. Configured DNS without replacing DHCP on the clients.
- Recovered domain sign-in on a workstation after the domain controller's lab IP changed. Corrected the workstation's DNS setting and verified that it could discover and authenticate to the domain again.
- Reviewed privileged membership with BloodHound and ran a PingCastle AD health assessment. Compared SMB signing requirements and reviewed Microsoft Defender detection records.

## Findings

| Area | What I observed | Recommended control |
| --- | --- | --- |
| SMB signing | The domain controller required message signing. A workstation supported signing but did not require it at the time of the check. | Require SMB signing where supported. Verify the effective settings on member systems and check compatibility before rollout. |
| Privileged accounts | A lab service account belonged to Domain Admins. PingCastle reported six matched rules in its Privileged Accounts category. | Remove unnecessary privileged memberships and give service identities only the permissions they need. |
| Endpoint telemetry | Defender recorded detection and remediation activity involving suspicious PowerShell execution on a workstation. | Keep endpoint protection enabled and review the detection timeline together with Windows event logs. |

The findings describe what I observed during the lab. The recommended controls are follow-up measures.

## Selected evidence

| Domain controller | Workstation |
| --- | --- |
| ![Message signing enabled and required](docs/evidence/dc-smb-signing.png) | ![Message signing enabled but not required](docs/evidence/workstation-smb-signing.png) |

![PingCastle indicator excerpt showing six matched rules in the Privileged Accounts category](docs/evidence/pingcastle-indicators.png)

The screenshots are cropped from my lab evidence to show only the results discussed here.
