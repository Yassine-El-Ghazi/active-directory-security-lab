# Findings and verification plan

[Project overview](../README.md) · [Lab configuration](lab-settings.md) · [Assessment report](Active-Directory-Security-Lab-Report.pdf)

## Evidence and outstanding checks

The assessment records document the original conditions. A proposed fix stays open until a separate check confirms its effect.

| Area | Recorded result | Status and next check |
| --- | --- | --- |
| Domain membership | Both clients passed secure channel and file access checks during setup. | **Verified at build time.** Repeat after controller or DNS changes. |
| DNS on BATMAN | Updating the preferred DNS address restored discovery and the secure channel. | **Correction verified on BATMAN.** Stabilize the controller address and check both clients after restart. |
| Domain privileges | A Windows query confirmed the test account in Domain Admins. A tool separately reported replication rights for another account. | **Cleanup unverified.** Compare memberships and permissions to the approved baseline. Check each change independently. |
| Service identity | SQLService had excess privileges and a readable password in its description. | **Remediation proposed.** Confirm rotation, removal of the description value and reduced rights. Test any dependent services. |
| Workstation access | Both clients used a shared local administrator password. BATMAN had a saved privileged drive credential. | **Remediation proposed.** Verify separate local credentials and ordinary user access to MyShare after a fresh sign-in. |
| SMB signing | Initial workstation checks allowed unsigned connections. A later GPO showed mandatory server signing. | **Enforcement unverified.** Check effective client and server settings and fresh signed sessions. |
| LDAP protection | LDP established an encrypted connection. | **Channel binding unverified.** Review controller settings, audit events and application compatibility. |
| Endpoint monitoring | Defender recorded actions during an earlier run on JOKER. | **Current state unverified.** Confirm protection on both clients and delivery of a benign test event to the collector. |

## Baseline for comparison

The original PingCastle report recorded an overall score of **73/100**. No follow-up score is available.

| Category | Initial score | Matched rules |
| --- | ---: | ---: |
| Anomalies | 73 | 18 |
| Privileged Accounts | 70 | 6 |
| Stale Objects | 46 | 12 |
| Trusts | 0 | 0 |

For each retest, record the host, date, effective setting, expected behavior and observed result. Compare individual rules with this baseline and document any regression in sign-in, file access or service availability.

## Limits

BloodHound counted nine users and PlumHound listed ten. An account-by-account reconciliation remains open. The LDAP export and PlumHound agreed on three direct members of Domain Admins at collection time. Membership changed in a later exercise.
