# Windows Server RDS Learning Path 18 — Create the First RDS Session Collection

**Level:** Beginner · **Module:** 18/70

## Goal
Create a session collection that publishes a full desktop to an approved RDS users group.

## Prerequisites
- Healthy RDS deployment
- `GG-RDS-Users`
- Profile-storage decision

## Setup
1. In Server Manager open RDS > Collections > Create Session Collection.
2. Name it `RDS-Lab-Desktop`.
3. Select RDS01 as the Session Host.
4. Remove broad default access and assign `CORP\GG-RDS-Users`.
5. Configure session limits and profile settings for the lab.
6. Validate collection, host and user-group properties.

```powershell
Import-Module RemoteDesktop
New-RDSessionCollection -CollectionName 'RDS-Lab-Desktop' `
  -SessionHost 'RDS01.corp.lab' -ConnectionBroker 'RDS01.corp.lab'
Set-RDSessionCollectionConfiguration -CollectionName 'RDS-Lab-Desktop' `
  -UserGroup 'CORP\GG-RDS-Users' -ConnectionBroker 'RDS01.corp.lab'
Get-RDSessionCollection
Get-RDSessionCollectionConfiguration -CollectionName 'RDS-Lab-Desktop' `
  -ConnectionBroker 'RDS01.corp.lab'
```

## Evidence
Capture collection properties, Session Host membership, assigned group, session/profile settings and Server Manager screenshots under `evidence/`.

## Troubleshooting
If creation fails, verify Broker health, RDS01 deployment membership and DNS. If users cannot connect, check group membership, token refresh and user-right assignments.

## Security
Do not leave `Domain Users` assigned by default. Grant access only through dedicated RDS groups.

## Rollback
Remove the collection only after confirming no RemoteApps, sessions or profile data depend on it.

## Next
`Windows-Server-RDS-Learning-Path-19-Create-an-RDS-Users-Security-Group`
