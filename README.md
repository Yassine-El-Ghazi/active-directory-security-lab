# Active Directory Security Lab

**Yassine El Ghazi** · Cybersecurity Engineering · EIDIA, Université Euromed de Fès

[**Read the assessment report (PDF, 29 pages)**](docs/Active-Directory-Security-Lab-Report.pdf) · [Lab configuration](docs/lab-settings.md) · [Verification plan](docs/verification.md)

I built a four-VM Active Directory lab to study how a workstation compromise could affect the domain. A process on JOKER already had local SYSTEM rights when a domain administrator signed in. A separate check against the domain controller later confirmed that a new test account belonged to Domain Admins.

**Assessment complete.** DNS recovery was verified on BATMAN. Privilege cleanup and a full retest remain unverified.

## Scope and environment

The assessment covered authentication, administrative rights, stored credentials and endpoint monitoring. The VMware host and other networks were outside scope.

```mermaid
flowchart TB
    subgraph NET["VMware Workstation · NAT network"]
        subgraph DOMAIN["ECYBER.local"]
            DC["ECYBER-DC · Windows Server 2022"]
            J["JOKER · Windows 10"]
            B["BATMAN · Windows 10"]
            J -->|"DNS, sign-in, SMB"| DC
            B -->|"DNS, sign-in, SMB"| DC
        end
        K["Kali Linux"]
        K -.->|"Directory inventory"| DC
    end
```

ECYBER-DC hosted Active Directory Domain Services, DNS and the MyShare folder. JOKER and BATMAN were domain members. Kali Linux served as the assessment workstation.

## Findings and priorities

| Finding | What the records establish | Recommended action |
| --- | --- | --- |
| Privileged sign-in | Windows confirmed the group change. A separate tool reported a replication permission that still needs an independent check. | Review both changes and keep domain administration off everyday workstations. |
| Service account | SQLService belonged to Domain Admins and its directory description exposed its password. | Rotate the credential, clear the field and reduce permissions after checking dependencies. |
| SMB signing | The controller required signing. Both workstations allowed unsigned connections during the initial check. | Verify the effective policies in both directions and test new connections. |

### Selected evidence

| Domain controller | Workstation |
| --- | --- |
| ![Message signing enabled and required](docs/evidence/dc-smb-signing.png) | ![Message signing enabled but not required](docs/evidence/workstation-smb-signing.png) |

PingCastle reported a **risk score of 73/100**. Lower scores indicate less risk under its model. Anomalies set the overall score, so resolving privileged account findings alone could leave it unchanged. The [retest plan](docs/verification.md) tracks individual findings.

![PingCastle dashboard showing a domain risk score of 73 and all four indicators](docs/evidence/pingcastle-dashboard.png)

## What I learned

BATMAN lost domain discovery even though the controller was online. Its DNS settings still pointed to the controller's old address. Correcting that entry restored discovery and the secure channel check passed without rejoining the domain. I now record the original failure and the specific check that proves a fix worked.

## Academic context

I completed this project at EIDIA, Université Euromed de Fès (UEMF), under the supervision of Prof. Taha AIT TCHAKOUCHT. The course supplied exercises on domain setup, authentication, directory assessment and credential exposure. I built the environment, conducted the tests and documented the findings.
