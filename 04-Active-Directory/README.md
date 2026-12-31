# 04 — Active Directory

I already have a domain set up. My next goal is to organize Active Directory for the fictional clinic. I have not assigned clinic-specific roles or tested their access yet.

I want the secretary, clinical aides, therapists and IT staff to have access to the things they need for their jobs, and nothing more. This is the principle of least privilege.

## What I need to document

- [Organizational units (OUs)](organizational-units.template.md): how I organize accounts and computers.
- [Security groups](security-groups.template.md): how I group users for access.
- [Group policies](group-policies.template.md): how I manage settings on accounts and computers.
- [Proposed role access](role-access-matrix.template.md): what each job should be allowed to do.
- [Least privilege test](least-privilege-test.template.md): prove access is allowed or denied as intended.

## Commands to check my existing setup on DC01

Run in authorized PowerShell with the AD and Group Policy modules:

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name,DistinguishedName
Get-ADGroup -Filter * | Select-Object Name,GroupScope,GroupCategory,DistinguishedName
Get-GPO -All | Select-Object DisplayName,Id,GpoStatus,ModificationTime
```

These list OUs, groups and policies without modifying them. I want to record my starting point before I move accounts or change access. Save cleaned-up outputs as `organizational-units.txt`, `security-groups.txt` and `group-policies.txt`. Keep private usernames, domain details and IDs out of public copies. Plan how to undo changes before making them.
